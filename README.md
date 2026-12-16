# My Office Please

面向学术研究的双代理 Skill：当前会话担任 Thinker，你选择的 `huddle` 子代理或在线同伴担任 Executor。适合论文选题与定位、文献核验、实验设计与草稿迭代。

## 核心机制

- **权责分离与单写者**：Thinker 专注研究方向、纲领（Compass）与实质性验收；Executor 承担侦察、检索、代码实验、撰稿与 `.professor/` 持久化。
- **资料后背景澄清**：读取问题与现有资料后，仅在关键隐性背景不清晰时集中提出 1–5 个聚焦问题，并将结论沉淀进 Compass。
- **增量同步、2 轮辩论与断点恢复**：Compass 按增量演进，鼓励 Executor 带证据反驳（最多 2 轮后由 Thinker 终裁）；若子代理中途退出或配额耗尽，可基于 `.professor/compass.md` 换代理续跑。
- **中英文学术语域适配**：面向读者的最终交付物自动贴合中文或英文研究者的地道学术阅读习惯。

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

未指定 Executor 时，Skill 会优先列出可选在线 peer，再列出 profile，并暂停等待你明确选择。
