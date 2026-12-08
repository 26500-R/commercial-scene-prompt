# Commercial Scene Prompt Skill (`commercial-scene-prompt`)

一个用于生成**商业级 AI 场景图提示词**的 Agent Skill。将模糊的审美形容词（如“高级感”“温暖”“放松”“背景虚化”）系统化转化为可执行的**商业摄影物理参数、材质肌理、空间坐标、焦平面层次、肢体情绪与产品结构锁定**，稳定输出电商与品牌可用级 AI 场景图提示词。

## 核心方法论（六大维度）

1. **光影写物理参数，不写感觉**：明确光源方向、色温、光比（如 `1:2`、`1:1.5`）与光斑形态。
2. **材质写工艺与微观肌理，不写材料名**：写清织法、表面光泽（微哑光/釉面/拉丝）、原生皮肤微纹理，告别 AI 塑料感。
3. **空间写透视与位置关系，不罗列元素**：明确前景 / 中景 / 背景坐标与对角线纵深构图。
4. **景深写焦平面主次，不只写“背景虚化”**：给出合理焦段与光圈（如 `50mm f/2.8` / `85mm f/6.3`），明确绝对锁焦层与渐进虚化层。
5. **情绪写具体身体语言，不写抽象状态词**：用至少 4 个具体微表情与肢体动作替代“放松/冷艳”，避免僵硬看镜头。
6. **产品物理结构与接触阴影锁定**：锁定商品比例、倾角、工艺细节、Logo 方位以及与皮肤/桌面/地面的物理接触阴影，消除“贴图悬浮感”。

## 目录结构

```text
commercial-scene-prompt/
├── SKILL.md               # 核心 Skill 指令与工作流
├── references/
│   └── presets.md         # 商业布光、镜头景深、材质词库与完整范例
├── README.md
└── LICENSE
```

## 安装与使用

### 1. 在 Antigravity 中安装（全局生效）

将本仓库克隆到全局技能目录即可自动发现：

```bash
git clone https://github.com/26500-R/commercial-scene-prompt.git ~/.gemini/config/skills/commercial-scene-prompt
```

或在项目工作区中局部安装：

```bash
git clone https://github.com/26500-R/commercial-scene-prompt.git .agents/skills/commercial-scene-prompt
```

### 2. 在其他 AI 工具中使用

直接将 `SKILL.md` 的正文内容复制为 System Prompt（系统提示词），粘贴到 ChatGPT、Claude、Gemini、Coze、Dify 等任意对话工具中即可使用。

## 使用示例

上传一张产品图，或直接输入一句话需求：

- `上传产品图 + 要人物，日系清新居家风 + 奶油治愈感，柔光胶片写真质感`
- `帮我写一组咖啡机的居家清晨场景图提示词，30岁女性，16:9`
- `锁定参考图产品，写一组墨镜的欧美模特高调棚拍侧颜提示词，4:3，给3个不同穿搭变体`

Skill 会自动补全合理的商业摄影默认参数，输出：
1. 本次变量设定摘要
2. 可直接复制的完整中文商业提示词（适配 Seedream / 即梦 / Nano Banana 等长指令模型）
3. 针对性负向约束（Negative Constraints）
4. 同系列一键换变量建议（方便批量出详情页/种草组图）

## License

MIT
