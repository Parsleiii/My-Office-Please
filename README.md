# My Office Please

面向学术研究的双代理 Skill：当前会话担任 Thinker，你选择的 `huddle` 子代理或在线同伴担任 Executor。适合论文选题与定位、文献核验、实验设计和草稿迭代，通过研究纲领（Compass）与里程碑验收减少返工和上下文消耗。

## 安装

前置条件：已配置 `huddle v2.3+`，且 `huddle doctor` 检查正常。

将本仓库安装到所用 CLI 的 Skills 目录，目录名保持 `my-office-please`。使用共享 Skills 目录的客户端可执行：

```bash
git clone https://github.com/Parsleiii/My-Office-Please.git ~/.agents/skills/my-office-please
```

其他客户端按各自 Skills 目录安装，然后重新打开会话。

## 使用

输入 `/my-office-please`，说明研究目标并指定 Executor profile：

```text
/my-office-please 使用 <executor-profile>，评估当前论文的实验设计，目标投稿 NeurIPS。
```

使用已有主代理（Peer Mode）：

```text
/my-office-please 与 <executor-peer> 合作，检查当前 LaTeX 草稿的论证与实验缺口。
```

未指定 Executor 时，Skill 会列出可选 profile 和 peer，由你明确选择。
