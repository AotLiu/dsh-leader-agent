# Agent Note: worker 归属跟派它的 leader

Status: implemented

## Problem

项目记录允许两个项目指向同一目录，worker 的 cwd 又必然跟着它的 leader 走（`resolveWorkerCwd` 取 `directoryOfLeader`）。而 worker 归属只按 cwd 判：`session-index.js` 建「目录 → 项目」映射，撞车时先注册的赢。

于是同目录下第二、第三个项目派出的 worker 全被列进第一个项目：项目树里另两个项目展开是空的，会话标签栏把它们挂到第一个项目组，看板入口（`resolveBoardAccessFromRegistry`）也读同一张表——打开那些 worker 时显示的是第一个项目的卡。建卡归属走 `resolveProjectOfSession` 的 cwd 分支，同样错到第一个项目。

## Decision

把 worker 登记表的父会话指针（`parentSessionId`）提到目录之前：worker 先按父会话落到它的 leader，再按 `leaderSessionId` / `retiredLeaderSessionIds` 落到项目；父会话查不到（旧记录、项目已删重建、登记表读不到）才回落到目录判据。`resolveProjectOfSession` 的 worker 分支走同一条指针，建卡与看板入口因此同源。

父会话优先只在 worker 身份成立时才读登记表：`sessionsByProject` 一次读全量，`resolveProjectOfSession` 先问 `isWorkerSession` 再决定要不要读盘，普通会话与 leader 不多付一次读。

## Alternatives considered

- **保持目录判据，要求用户给每个项目一个独立子目录**：把编排语境的问题变成用户的目录布局约束——同一个仓库跑多条线（一个 worktree 一条）直接没法用，与「多项目并行」的定位冲突。
- **撞车时按 worker 登记顺序轮流分配，或让用户逐条选**：都要为每条 worker 做一次人工归属，换 leader 后旧记录还会漂；父会话指针本来就在登记表里。
- **把 `projectId` 写进 worker 会话头**：宿主会话头是封闭字段、仓外插件不能新增 session event 类型（capability-gaps 第 8 条），这条不成立。

## Consequences

同目录下的多个项目分得清自己的 worker。代价是 `sessionsByProject` 每次多读一遍登记表（与 `lastUsedAt` 各一次），以及登记表损坏或缺失时回落到旧判据——那时仍是先注册的项目吃掉全部 worker，且不报错；目录判据保留为兜底，不删。

收益：一个目录挂多个项目时 worker 落在派它的项目下，项目树、会话标签栏、看板入口与建卡归属不再错到第一个项目。

## Testing

`tests/project-session-index.test.js`：同目录两项目按父会话分开、退役 leader 仍认、父会话不属于任何项目时回落目录、服务层聚合、worker 建卡的归属。双向读数：`git stash push -- src` 之后这三个新用例变红，还原全绿。
