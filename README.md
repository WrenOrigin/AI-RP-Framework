AI-RP-Framework

A Modular Roleplay Framework for Large Language Models

A customizable collection of roleplay guidelines designed to preserve character autonomy, personality consistency, natural emotional development, world continuity, player agency, and creative interactions.

The framework does not restrict emotional intensity, artificially increase relationship difficulty, or predetermine narrative outcomes.

- 5 foundational roleplay principles
- 26 optional corrective modules
- Minimal and standard presets
- Flexible rule selection and configuration
- Adaptive visual or text-based interaction
- Designed for various AI models and roleplay platforms

Version: V1.1 — Experimental, pending further gameplay validation.

Language: Simplified Chinese. Browser translation or AI-assisted translation may be used for reference.

---

AI 角色扮演｜模块化演绎规则框架

«让人物拥有自己的人格，让世界拥有自己的运行逻辑，让玩家拥有自由选择的空间。»

当前版本：V1.1 · 合并定稿 / 待实测

这个项目是什么？

这是一套面向 AI 角色扮演玩家的可选演绎规则，来源于实际游玩中遇到的问题及后续规则研究。

它不是角色卡，也不是独立聊天软件，而是用于约束 AI 演绎方式的模块化提示词规则库。

它不要求人物必须理性、独立、冷静或健康，不限制情感浓度，不刻意增加攻略难度，也不预设故事结局。

人物可以主动亲近、产生强烈情感，也可以拒绝、误判或改变；具体发展取决于人物设定与实际经历，而非规则预先指定的结果。

你可能遇到过这些问题

- 人物越演越相似，原有性格、缺陷和价值观逐渐消失。
- 感情突然膨胀，或者为了表现独立性而刻意冷淡、拖延关系。
- NPC 像看过剧本一样知道秘密，或把玩家的普通行为解读得过于复杂。
- 世界只围着玩家转，恋爱线劫持其他主线，多人关系被刻意端水。
- AI 擅自替玩家决定行动、台词、心理和感受。
- 描写反复套用模板，人物说话像心理咨询师，每个动作都附带心理解释。
- 人物缺乏主动欲望、互动创造力和关系情趣。
- 人物能力、社会地位、资源及世界设定不能得到合理体现。

规则库针对这些问题提供了可独立选择的纠偏模块，而不是要求所有玩家接受同一种游玩方式。

快速开始 · Quick Start

根据自己的游玩习惯、模型能力及实际演绎问题，选择适合自己的使用方式。

01｜极简底包 · Minimal Preset

"查看极简底包" (Minimal-V1.1.md)

仅使用简短的五项底层演绎原则，尽量减少规则负担。

适合不喜欢过多规则、希望节省上下文，或倾向于保留模型原有演绎风格的玩家。

02｜标准底包 · Standard Preset

"查看标准底包" (标准版-V1.1.md)

包含完整的五项底层演绎原则与执行总则。

适合希望建立相对稳定的通用演绎逻辑，同时保留自由配置空间的玩家。

03｜完整规则库 · Full Rule Library

"查看完整规则库" (规则-V1.1.md)

包含完整五项底层原则、26 项可选纠偏模块、症状速查、交互适配及极简预设。

适合希望针对具体演绎问题进行个性化配置，或进一步研究 AI 角色扮演机制的玩家。

使用方法 · How to Use

1. 根据自己的需求选择极简、标准或自定义模式，也可以不启用底层原则。

2. 将所需的完整规则正文复制到客户端支持的系统提示词、项目指令或其他适当位置；也可将完整规则库交给 AI，按需选择模块。

3. 出现特定演绎问题时，参考完整规则库中的症状速查，按编号增删模块，不必重新开档。

极简与标准底包是可替换预设，不叠加加载；26 项模块默认不启用，不要求全部使用。

例如：

- 仅启用标准底包。
- 使用极简底包，再增加 B03（真实心理阈值与情感发展）。
- 不使用底层原则，仅选择需要的独立模块。

独立模块的通用头及使用总则见完整规则库。

规则库结构 · Framework Structure

V1.1 包含五项底层演绎原则与 26 项可选纠偏模块，按照功能划分为五个类别。

A｜基础纠偏（4 项）

Core Roleplay Corrections

关注人格一致性、玩家角色控制权、认知边界、信息差、因果与叙事连续性。

B｜人格与世界深度模拟（6 项）

Character & World Simulation

关注 NPC 独立生活、主动欲望、真实心理阈值、情感发展、反讨好、注意力分配及独立价值观。

C｜开放世界与特殊游玩偏好（4 项）

Open-World & Playstyle Preferences

关注主线独立、题材切换、多人关系、社会舆论与社交生态，以及玩家背景的开放性。

D｜前端表现与文学叙事（8 项）

Narrative & Literary Presentation

关注心理留白、反模板化、人物细节、叙事节奏、互动创造力、语言质感、叙事视角及多人场景调度等。

E｜世界逻辑与推演（4 项）

World Logic & Reasoning

关注物理空间、状态连续性、文明条件、智力博弈、能力边界及资源约束。

规则选择与交互适配 · Adaptive Configuration

规则的选择方式应当适配当前模型及客户端的实际能力。

支持可视化交互时：

AI 可主动提供预设入口、分类复选框、模块编号、详情及确认操作，帮助玩家便捷地选择规则。

不支持可视化交互时：

使用简短清晰的纯文字菜单，通过分类名称、模块编号及文字指令完成选择。

玩家也可以跳过配置界面，直接说明选择或开始剧情。

确认后保留选中模块的完整正文，不擅自缩略、改写、合并或添加未选择的模块。

规则配置应当简便，不为了制作复杂界面而延迟游玩。

设计理念 · Design Philosophy

- 人物拥有自己的决策逻辑，而非单纯服务于玩家或作者。
- 世界可以独立发展，但不刻意剥夺玩家的参与空间。
- 情感变化应有成立的依据，但不要求固定的发展速度。
- 人物可以拥有强烈的欲望、依恋、缺陷及矛盾。
- 复杂的人格推演不等于复杂的文字表达。
- 故事允许出现未曾预料、但符合内部逻辑的发展。
- 规则用于约束演绎方式，而非替代人物设定或规定故事结局。

规则服务于玩家的游玩体验，而不是要求玩家适应规则。

Rules should serve the player's experience, not the other way around.

适用范围与局限 · Compatibility & Limitations

本项目面向能够接收自定义提示词或规则文档的 AI 角色扮演环境，例如：

- Claude
- ChatGPT
- Gemini
- SillyTavern
- Kelivo
- 其他支持自定义指令的模型及客户端

不同模型与客户端的指令遵循、上下文能力及交互功能存在差异。以上并非已经完成的兼容性测试名单。

规则不能提升模型本身的能力；过多规则也可能增加上下文负担和指令冲突，反而影响演绎效果。

即使没有启用所有模块，上传整份规则库仍可能占用上下文。建议优先使用所需正文，并根据实际体验调整。

版本与反馈 · Version & Feedback

当前版本：V1.1

状态：文本合并定稿，待进一步实测。

本版本包含：

- 完整五项底层演绎原则。
- 26 项可选纠偏模块。
- 极简与标准底包。
- 按症状选择模块的速查指南。
- 可视化与纯文字交互适配。
- A03、A04、D01 联动修订。
- 九处兼容性补丁。

当前版本仍待实际游玩验证，不代表所有模块或模型均已通过实测。

欢迎通过仓库的 Issues 提交使用反馈。

反馈时建议注明：

- 使用的模型及版本。
- 使用的客户端。
- 已启用的底包与模块。
- 遇到的具体问题。
- 实际表现与期望表现。
- 相关对话示例（可选）。

如果附带游玩记录，请先移除个人信息及不愿公开的内容。

后续研究 · Future Research

动态记忆与状态管理系统属于独立的后续研究方向，目前尚未包含于本规则库，也不代表已实现相关功能。

---

Maintained by WrenOrigin
