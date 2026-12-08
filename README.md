# 公开方法论陪练 Skill

一个可加载到兼容 AI 助手的中文 Skill，用来分析用户提供的公开文章、访谈或演讲：拆主张、核证据、找假设、说明适用边界，再映射到具体问题。

**状态：提示词工具；不内置特定作者语料，不联网抓取，也不存储用户内容。**

## 使用场景

- 从文章或访谈中提炼可检验的决策规则；
- 比较两种方法论的证据和前提；
- 检查某个观点能否迁移到自己的项目；
- 区分原作者表达、整理者概括和 AI 推演。

## 输入与输出

提供公开来源链接、标题、作者、日期、相关原文或可靠摘要，以及希望解决的问题。默认输出核心主张、证据、隐含前提、可迁移部分、适用限制和一个下一步验证动作。资料不全时明确说明缺口。

## 安装与使用

把 [`SKILL.md`](SKILL.md) 放入兼容助手的 Skill/workflow 目录，然后提供来源，例如：

```text
用公开方法论陪练分析这篇文章：https://example.com/article
先列作者明确说过的内容，再列你的归纳和推演，最后判断其中的方法是否适合我现在的小团队。
不要假装知道作者私下想法，也不要编造数据。
```

## 隐私、许可与反馈

本仓库没有服务端或运行依赖。用户提交的内容由其 AI 平台设置处理。MIT 只覆盖当前公开分支的原创 Skill 与说明。旧提交历史仍可能保留先前发布的第三方整理文件；本次保留历史，没有强推。问题反馈见 [GitHub Issues](https://github.com/michalflowers245-alt/public-methodology-coach-skill/issues)，维护信息见 [CONTRIBUTING.md](CONTRIBUTING.md)、[CHANGELOG.md](CHANGELOG.md)、[LICENSE-SCOPE.md](LICENSE-SCOPE.md) 和 [DESIGN_REFERENCES.md](DESIGN_REFERENCES.md)。
