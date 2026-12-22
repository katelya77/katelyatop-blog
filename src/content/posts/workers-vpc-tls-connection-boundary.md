---
title: "TLS 握手成为连接门槛：Workers VPC 的安全边界与验收方法"
published: 2026-12-23
category: "网络"
tags: ["Cloudflare Workers","Workers VPC","TLS","网络安全","工程实践"]
draft: false
pinned: false
comment: true
description: "Workers VPC 的 connect() 现在可以在 TCP 连接上启用 TLS，但“能连上”并不等于连接已经安全。本文拆解 VPC Network 与 TCP VPC Service 的目标选择差异、握手完成时机、证书与 mTLS 配置边界，并给出一份从配置核对到失败验证的验收清单。"
image: "https://developers.cloudflare.com/changelog/post/2026-12-22-tls-connect/og.png?v=beb62d47ff31c878"
---

## 先把“连通”拆成三件事

服务端口可达、TLS 握手成功、应用协议正常，是三个不同的验收结果。把它们统称为“连接成功”，很容易漏掉最关键的一步：TCP 建立后，数据是否真的经过了预期的加密与身份校验。

Cloudflare 在 2026 年 12 月 22 日的 Workers 更新中说明，`connect()` 通过 Workers VPC 建立的连接现在支持 TLS。此前这条路径只承载明文 TCP；现在可以在连接选项中指定 `secureTransport: "on"`。对于要求 TLS 的服务，这意味着 Worker 可以在 VPC 路径上完成握手后再使用连接，而不是因为端口可达就误以为传输已经加密。[S1]

这项更新值得关注的并非多了一个布尔开关，而是连接的安全条件进入了 API 的执行路径：握手是否成功，决定应用数据能不能开始发送。对于 Redis、Valkey、MQTT 或 SMTP 等可能要求 TLS 的服务，验收重点因此要从“TCP 能不能接通”改成“目标、证书、握手和应用协议是否分别成立”。

## 两类目标，决定连接从哪里取地址

`connect()` 可以用于 VPC Network binding，也可以用于 TCP VPC Service binding。两者都能使用 TLS，但目标地址的来源不同：在 VPC Network 场景，调用时传入的地址决定连接目的地；在 TCP VPC Service 场景，服务配置决定连接目标，Worker 绑定到已登记的 TCP 服务后再打开 socket。[S1]

这一区别影响配置审查的落点。使用 Network 时，要核对传给 `connect()` 的主机名和端口是不是预期目标；使用 Service 时，则要核对绑定选中的服务及其 TLS 设置。不要只看 Worker 代码中的绑定名称，也不要只看平台上的服务条目：前者可能连向错误地址，后者可能选错服务。部署清单应能回答“这个 Worker 通过哪种 binding 连接哪个逻辑服务”，而不是只记录一个看起来正确的端口。

下面的片段把目标地址作为部署配置提供的值，避免把环境特定地址写死在代码里。`TCP_TARGET` 只是应用侧配置名，部署时必须为它提供符合目标服务要求的主机名和端口；`PRIVATE_NETWORK` 则代表已配置的 VPC binding。

```js
export default {
  async fetch(_request, env) {
    const socket = env.PRIVATE_NETWORK.connect(env.TCP_TARGET, {
      secureTransport: "on",
    });

    // opened 成功，表示目标 TLS 握手已完成
    await socket.opened;

    const writer = socket.writable.getWriter();
    await writer.write(new TextEncoder().encode("PING\r\n"));
    await writer.close();

    return new Response(socket.readable);
  },
};
```

这里的 `PING` 仅用于展示连接建立后如何写入字节；它不是通用的 TCP 探测内容，也不意味着所有服务都讲同一种应用协议。要验证 MQTT、SMTP 或其他服务，应发送该协议规定的请求，并判断服务端返回是否符合预期。传输层握手正确，不会自动替应用层完成认证、协议协商或命令处理。

## `socket.opened` 是握手屏障，不是装饰性等待

关键控制点是 `await socket.opened`。官方说明，Workers VPC 会先与目标服务完成 TLS 握手，`socket.opened` 才会 resolve；在此之前写入的数据会被暂存，等待握手完成后再发送。握手失败时，`socket.opened` 会 reject，连接不会回退成明文。[S1]

这形成了一个有用的失败边界：如果应用把 `opened` 当作必经步骤，那么发送应用数据的代码不会在握手尚未成功时继续执行。反过来说，如果代码没有等待它、或者捕获失败后改用另一条明文连接，那么“TLS 失败即拒绝连接”的平台保证就不能替代应用自身的安全策略。安全验收应检查失败路径，而不只是成功请求能返回数据。

错误处理应保持失败可见。生产代码可以在请求边界记录连接阶段和经过脱敏的错误类别，并向调用方返回适当的失败响应；不应把握手拒绝转换成空结果、成功状态，或自动尝试明文。日志也不宜记录完整凭据、证书私密材料或不必要的目标细节。重试策略应区分暂时性网络错误与证书、主机名等配置错误，避免对固定配置问题无限重试。

## 证书信任取决于连接类型

证书验证策略并非对所有 VPC 目标都相同。更新说明指出，VPC Network 会使用公开可信 CA 验证证书，并以传给 `connect()` 的主机名作为验证依据；TCP VPC Service 则使用该服务的 TLS 设置，因此可以配置自有 CA 证书，也可以提供客户端证书进行双向 TLS（mTLS）。[S1]

因此，主机名不是可随手替换的地址文本。对于 VPC Network，证书身份校验依赖调用中的主机名；仅仅让连接指向某个 IP 或能路由到目标，并不能证明服务端证书身份也匹配。使用私有 CA 或客户端证书的场景，则应核对 TCP VPC Service 的 TLS 配置是否与服务端预期一致。具体配置字段和证书上传步骤应以对应的 Workers 文档为准；现有更新材料足以确认能力边界，但不应据此臆造未列出的配置格式。[S1][S2]

mTLS 还要分别检查两端：Worker 发出的客户端证书是否是服务端认可的身份，服务端证书链是否能被服务配置接受。只确认“客户端证书已配置”并不等于握手成功，更不等于应用权限配置正确。TLS 解决的是传输通道及对端身份验证的一部分，服务端仍可能因账号权限、ACL 或应用层策略拒绝请求。

## 一份可复核的验收清单

可以把验证拆成配置检查、握手检查和应用协议检查，逐项记录预期与结果，而不是以单个 HTTP 响应代表整个链路正常。

1. **确认 binding 类型与目标来源。** 如果用 VPC Network，检查 `connect()` 收到的目标地址；如果用 TCP VPC Service，检查 Worker 绑定的服务标识及服务端 TLS 设置。核对端口与服务端实际监听方式，避免把明文端口误当 TLS 端口。
2. **确认证书身份路径。** 对 VPC Network，检查目标证书是否由公开可信 CA 链签发，且证书身份与传入主机名匹配。对 TCP VPC Service，检查该服务配置的 CA 与客户端证书是否符合服务端要求。不要因为握手能启动就跳过证书验证条件。
3. **确认握手是发送数据的前置条件。** 在代码审查中追踪 `socket.opened` 的等待位置，确保任何应用数据写入都发生在它成功之后；检查 reject 路径是否明确失败，没有明文回退。
4. **分别测试正向与负向场景。** 正向场景应验证握手完成后，服务端能处理预期协议请求。负向场景可在受控测试环境中使用不匹配的证书身份、错误 CA 或缺失客户端证书，确认连接失败且应用不会继续发送请求。负向测试应使用专用测试服务和测试证书，不要通过生产服务制造故障。
5. **把传输和应用结果分开记录。** 至少保留“连接目标选择正确”“TLS 握手通过”“应用协议响应符合预期”三个结论。若只得到握手成功，应标记为传输层通过，不要宣称服务功能已验收。

在服务端允许从普通开发环境直接访问的情况下，`openssl s_client` 可以作为独立的证书链与握手排查工具，例如：

```sh
openssl s_client \
  -connect "$HOST:$PORT" \
  -servername "$HOST" \
  -verify_return_error
```

`HOST` 与 `PORT` 应由受控环境提供。这个命令只能验证运行它的那台机器到目标的连接，不会验证 Workers VPC binding、Worker 身份、Service 配置或 Worker 中的应用逻辑。因此它适合隔离证书和服务端握手问题，不是 Workers 端到端验收的替代品。若目标使用私有 CA 或要求客户端证书，还需按相应测试环境提供受信 CA 或测试客户端证书；不要把私钥放进命令历史或提交到仓库。

## 失败边界与工程取舍

`secureTransport: "on"` 表达的是要求 TLS，而不是“能 TLS 就 TLS，否则继续”。这一点让失败行为更适合安全敏感服务：暂时不可用可以重试或返回错误，但不能悄悄把加密要求降级为明文。更新还明确指出，`secureTransport: "starttls"`（机会式 TLS）不受支持；如果某个协议要求先进行明文协商再升级 TLS，不能把它直接当成此能力的使用方式。[S1]

同样，不能把这项能力泛化成任意私有服务都能直接访问。材料描述的是 Workers VPC 的 TCP 连接能力，以及绑定和服务 TLS 设置的使用方式，并没有说明所有网络、协议和配置组合都自动可用。服务是否被正确纳入 VPC 连接范围、目标是否接受相应证书、协议是否与连接处理方式兼容，仍需按具体服务配置验证。此次能力不需要 Worker compatibility flags，也不意味着其他环境配置无需检查。[S1]

工程上，最简单的设计通常是让目标选择与信任配置靠近实际连接类型：地址驱动的网络连接，把目标主机名纳入部署配置审查；目录化的 TCP 服务，则把服务绑定和其 TLS 配置纳入发布审查。两种路径都应保留握手失败的可观察性，并禁止隐式降级。这样做会让配置错误更早暴露，代价是部分服务故障会直接成为请求失败，而不是“尽量连上”。对于本来就要求加密或身份校验的后端，这通常是合理取舍。

## 结论：验收对象是安全通道，不是端口

Workers VPC 为 `connect()` 增加 TLS 后，真正可验证的变化是：握手进入 socket 的开放条件，失败不会自动退回明文；与此同时，Network 与 TCP VPC Service 的目标来源和证书信任设置仍有区别。[S1] 因而，可靠的验收不能止于“Worker 能连接”，而要证明目标选择正确、证书验证符合预期、握手失败会阻断数据发送，并且应用层协议独立通过。

最重要的工程约束可以浓缩成一句话：把 TLS 当作连接契约，而不是连接后的附加选项。只要代码等待握手、配置明确证书信任、失败路径不降级，新增能力才真正转化为可审查、可复现的安全边界。

## 参考资料

- [Workers VPC - TLS for connect() over Workers VPC](https://developers.cloudflare.com/changelog/post/2026-12-22-tls-connect/)
- [github.com](https://github.com/cloudflare/cloudflare-docs)
