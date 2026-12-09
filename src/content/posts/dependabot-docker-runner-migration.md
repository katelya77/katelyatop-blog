---
title: "Dependabot 的 Docker 门槛不是镜像标签：自托管 Runner 的迁移验收"
published: 2026-12-09
category: "DevOps"
tags: ["Dependabot","GitHub Actions","Docker","自托管 Runner","升级验收"]
draft: false
pinned: false
comment: true
description: "GitHub 将从 2027 年 2 月 1 日起要求使用 Docker 的 Dependabot 自托管任务运行在 Docker Engine 23.0.0 或更高版本。真正的迁移对象不只是 Runner 主机：还要盘点隔离环境、ARC 的 dind 配置与镜像拉取路径，并用实际任务验证服务端版本、覆盖范围和失败边界。"
image: "https://blog.github.com/changelog-social/improvements.jpg"
---

## 一个版本门槛，牵动的不止一台 Runner

GitHub 在 2026 年 12 月 8 日发布的公告说明：从 2027 年 2 月 1 日起，使用 Docker 的 Dependabot 自托管任务要求 Docker Engine 23.0.0 或更高版本。公告也点名了两类容易漏掉的部署：手动拉取 Dependabot 镜像的隔离环境，以及使用 Actions Runner Controller（ARC）和 dind 模式的环境。前者的机器同样必须满足版本要求；后者要检查 `docker:dind` 镜像版本。公告称，ARC chart 默认使用的未固定标签已经符合要求。旧版 Docker 上的 Dependabot 任务在要求生效后会失败。

这不是一条“所有 GitHub Actions Runner 都要升级”的通知，也不是“把 Dependabot 容器换成新标签”就能完成的升级。它针对的是使用 Docker 的 Dependabot 自托管路径。迁移的核心问题是：任务实际连接到哪个 Docker Engine、这个 Engine 的版本是多少、所有相关执行环境是否都覆盖到了。

## 先画清运行时边界

自托管 Runner 的资源清单经常把机器、Runner 进程、容器镜像和 Docker daemon 混在一起。但对这次要求来说，它们不能互相代替。Runner 主机上安装了 Docker CLI，不等于 CLI 所连接的服务端版本达标；Runner 容器里有某个版本的客户端，也不能证明外部 daemon 已升级；Dependabot 镜像标签更新，更不等于 Docker Engine 达到最低版本。

因此，先按“任务到 daemon”的路径盘点，而不是从主机名或镜像仓库列表开始。每条路径至少记录：Runner 所属池或执行组、是否运行 Dependabot 更新、Docker 服务端由谁提供、版本如何固定或升级、是否需要手工分发镜像、是否经由 ARC/dind。主机直连 Docker 的任务、ARC 中独立的 dind 服务，以及隔离网络中的镜像拉取流程，可能是三个不同的升级对象。

这份清单还要把“确定不使用 Docker 的 Dependabot 路径”显式标出。这样做不是为了扩大升级范围，而是让团队能说明为何某组 Runner 不受这条要求影响。没有证据的空白项不能直接归入“不适用”：如果无法追踪任务与 daemon 的对应关系，就先视为覆盖状态未知。

## 从服务端版本开始检查

在 Runner 主机上执行以下命令，可以查看 Docker 客户端和服务端信息：

```sh
docker version
```

重点核对输出中的 Server 部分，而不是只看 Client。若环境允许格式化输出，也可以查询服务端版本：

```sh
docker version --format '{{.Server.Version}}'
```

目标是确认实际供 Dependabot 任务使用的 Docker Engine 达到 `23.0.0`。命令报连接错误、没有 Server 信息，或只能从节点标签推测版本，都不能算版本合格。前两种情况更可能意味着当前检查位置没有连到目标 daemon；此时应到真正承载任务的执行环境核验，而不是把客户端版本当作替代证据。

在 ARC/dind 部署中，检查对象也不应止于 Runner Pod。需要核对负责提供 Docker daemon 的 `docker:dind` 镜像配置及其实际运行版本，并确认该配置应用到了所有承载 Dependabot 更新的 Runner 组。若使用 chart 的默认未固定标签，公告称其默认值已满足要求；但如果团队覆盖了标签、固定了旧镜像，或有多个 Helm values 文件与环境覆盖，仍需检查最终渲染和实际运行配置。默认值的结论不能自动推导出定制部署也达标。

隔离环境则要把“镜像从哪里来”和“Engine 运行在哪里”分开检查。手动拉取 Dependabot 镜像的机器也有最低版本要求，因此只验证镜像已同步到内部仓库是不够的。清单应同时记录镜像分发节点及承载任务的 Docker Engine；若两者不是同一台机器，就分别验证，不要假设一个版本检查覆盖了整条链路。

## 把迁移做成可重复的验收

一个可审计的迁移至少包含发现、变更、任务验证和留证四步。发现阶段从 Runner 池、ARC 配置和隔离环境的镜像流程中，建立“Dependabot 任务—执行环境—Docker Engine”的映射。变更阶段按团队维护方式升级 Engine 或调整 dind 镜像配置，并保留变更前后的配置差异。任务验证阶段在代表性的执行路径上运行真实的 Dependabot 更新任务，确认它使用的是预期环境，而不只是确认某台机器的版本命令输出达标。

可以把每个执行路径整理成类似的验收表：

| 项目 | 应记录的证据 |
| --- | --- |
| 执行范围 | Runner 池、ARC 工作负载或隔离环境，以及是否承载 Dependabot 任务 |
| 服务端版本 | 实际 Docker Engine 的 Server 版本，来源于目标运行环境 |
| 配置状态 | Engine 或 `docker:dind` 的配置来源、固定方式及生效配置 |
| 任务结果 | 升级后的 Dependabot 任务运行结果及对应执行路径 |
| 未覆盖项 | 尚未确认的池、无法访问的 daemon 或待迁移环境，以及处理计划 |

这里的关键不是多做一张表，而是让每一条结论都能回到具体环境。若某个池只完成了配置变更，却没有任务运行记录，结论应是“配置已更新，运行验证待完成”；若只验证了一个 Runner，也不能把结果外推到其他使用独立 daemon 的池。把这些状态分开记录，能避免“升级完成”成为无法证伪的口头判断。

验证还要区分时点。公告中的要求在 2027 年 2 月 1 日才生效，因此在此之前运行成功只能证明当前执行路径在当时可用，不能证明将来必然满足新门槛；达到版本要求也不能单独证明任务配置、镜像拉取或认证流程没有其他问题。验收结论宜写成可核对的事实，例如“某执行组的服务端版本已达到门槛，且对应 Dependabot 任务成功完成”，而不是笼统写“Dependabot 已升级”。

## 失败边界与回退安排

版本不达标时，最直接的风险是要求生效后任务失败。排查时先定位任务落在哪个执行环境，再核实该环境连接的服务端版本；不要从失败日志中的容器名称倒推整套基础设施版本。若问题出在 ARC/dind，升级 Runner 镜像未必会改变 dind 服务端；若问题出在隔离环境，联网 Runner 的版本记录也不能替代隔离机器的核验。

升级本身也有范围边界。公告明确了最低版本，没有在这份材料中给出所有 Runner 环境的详细升级步骤、每种部署方式的兼容性矩阵或回滚策略。因此不能据此推断某个具体 chart、操作系统或 Docker 安装渠道一定适用。实施前应沿公告链接检查 GitHub 的自托管 Runner 要求和 GitHub Enterprise Server Runner 要求，并结合组织自己的部署文档确定操作方式。GitHub Docs 的 CI/CD 文档入口可作为进一步核对官方维护说明的起点，但入口页本身不替代针对实际部署版本的验证。

回退方案应满足两个条件：能够恢复到已知可运行的配置；并且不会让不合格版本继续承载要求生效后的 Dependabot 任务。否则回退虽然恢复了旧状态，却可能把任务失败推迟到下一次更新检查。对无法及时升级的环境，提前识别并制定隔离、迁移或暂停相关任务的处置方式，比在生效后临时从日志中寻找受影响机器更可控。

## 工程结论：门槛是版本，交付对象是路径

这次变更表面上是 Docker Engine 的最低版本调整，实际验收对象却是 Dependabot 任务经过的完整运行路径。可靠结论至少要同时回答三个问题：哪些自托管任务使用 Docker；它们各自连接的 Engine 是否达到 `23.0.0`；升级后的实际任务是否在目标环境运行成功。只答其中一个，都是局部证据。

把版本要求映射到执行池，把配置来源映射到运行中的 daemon，再把任务结果绑定回执行池，才构成最小可用的迁移证据链。这样的做法也适用于其他基础设施门槛：变更公告给出的是约束，不会替团队自动发现覆盖范围。团队需要做的不是猜测哪些机器可能受影响，而是建立从工作负载到运行时的可追溯关系，并将“未知”保留为待处理状态，直到实际检查能够关闭它。

## 参考资料

- [Dependabot self-hosted runners will require Docker 23+](https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/)
- [docs.github.com](https://docs.github.com/)
