# 运行环境与模型适配

## 先确定提示词在哪运行

| 环境 | 做法 |
|---|---|
| 网页聊天 | 交付可直接粘贴的单段输入或分节文本。文件可用性、联网和工具能力以用户说明或实际环境为准。 |
| API | 按目标接口支持的角色或请求字段拆分。把稳定规则放进受信任的指令层，把本次输入和外部内容放在数据侧。输出中标明每段放到哪个字段或角色。例如选择 OpenAI Responses API 时，可把稳定规则放入 `instructions`，动态数据放入 `input`。结构化输出和工具参数可使用已确认可用的原生 schema。 |
| Codex、Claude Code 或其他 agent | 沿用项目规则与工具权限。用经确认的相对路径标明资料，区分执行规则、参考内容和本次输入。明确工具触发、许可范围、失败处理与验证。工具参数由真实工具定义维护。 |
| 环境未知 | 给通用单段或分节提示词。模型、工具或接口相关调整作为有条件的适配说明。 |

模板占位符保留原语法。粘贴面装不下原有的多层角色时，用内容标签表达分工，同时说明这些标签只是文本标记。外部文档等输入与规则分开传递。需要实际权限隔离的操作通过宿主授权和工具约束实现。

## 只调整目标需要的部分

- **OpenAI GPT 或推理模型**：用明确目标、约束和可观察结果起步。工具或解析要求优先核对目标 API 的原生定义。对复杂判断可要求简短依据或关键计算。参考 [OpenAI 提示词指南](https://developers.openai.com/api/docs/guides/prompt-engineering)及[结构化输出指南](https://developers.openai.com/api/docs/guides/structured-outputs)。
- **Claude**：混合长材料、规则与示例时，可用有含义的 XML 标签标明段落角色。存在大量材料时可把材料置于查询之前，并按需要求指出来源位置。参考 [Claude 提示词指南](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)。
- **Gemini**：对输出容易漂移的任务可采用少量结构一致的示例。多模态输入逐条说明哪一个素材提供哪类信息。参考 [Gemini 提示词指南](https://ai.google.dev/gemini-api/docs/prompting-strategies)。

用户指定了目标模型、版本或接口时保留其名称。只指定平台时，可选择一个有官方依据的接口并注明选择；现有项目已提供接口时沿用它。涉及当前参数、能力及兼容性时查对应平台的官方文档。迁移后优先复测格式、关键行为和工具边界。
