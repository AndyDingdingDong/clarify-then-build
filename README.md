# clarify-then-build

`clarify-then-build` 在执行前先把需求和细节问清楚。它按轮次提问，把已经敲定的术语和设计记下来，再用自己的话复述需求。用户确认之后，才开始做原来的工作。

这个仓库是独立编写的技能。它参考了 Matt Pocock 的 grilling、grill-me、grill-with-docs、domain-modeling，以及 pstack 的 in-your-own-words，没有收录这些项目的原文。来源见 [NOTICE.md](./NOTICE.md)。

## 它做什么

1. 只在用户点名时运行，例如 `/clarify-then-build`。
2. 能从仓库和对话里查到的事实自己查。
3. 按轮次用 AskQuestion 提问。每题第一项是建议答案，并另给一项让用户自己补充说明。问完一轮就等用户在表单里作答。
4. 术语写入当前项目的 `GLOSSARY.md`，够格的设计在用户同意后写入 `docs/adr/`。没有项目仓库时，只记在对话里。
5. 执行前把复述单独写在回复正文里，这一轮不发确认表，等用户确认。

## 账号级安装

把技能放到用户目录后，本机上的对话都可以点名使用它：

```text
~/.agents/skills/clarify-then-build/
~/.cursor/skills/clarify-then-build/
~/.grok/skills/clarify-then-build/
```

## 用法

```text
/clarify-then-build 给内部后台加一个导出订单的按钮
```

```text
/clarify-then-build 把登录页的报错改成用户能看懂的句子
```

更多例子见 [examples.md](./examples.md)。执行规则以 [SKILL.md](./SKILL.md) 为准。

## 许可

本仓库使用 [MIT License](./LICENSE)。
