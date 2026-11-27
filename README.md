# handdrawn-architecture-visualizer

把技术内容转成手绘风格架构图的 Skill。白底、黑色手绘轮廓、少量橙色强调、横向 16:9，文字是主体、图标只做辅助，出来的图直接能放进 PPT。

你只需要说清想判断什么，提炼、选布局、定视觉约束都由 Skill 负责。

## 安装

把 [`handdrawn-architecture-visualizer-skill.zip`](./handdrawn-architecture-visualizer-skill.zip) 拖进对话框，说一句：

```
按包里的 INSTALL.md 装好这个 Skill
```

也可以手动装：把 [`handdrawn-architecture-visualizer/`](./handdrawn-architecture-visualizer) 整个目录复制到你那个 Agent 实际加载 Skill 的目录下（`.claude/skills/`、`.codex/skills/`、`.comate/skills/` 等，以你自己的为准，别照抄别人的路径）。细节见 [INSTALL.md](./INSTALL.md)。

## 出图靠宿主环境的生图工具

Skill 不带出图脚本，也不需要配任何凭证。每次画图前它会轮询当前环境的生图工具，轮到第一个能用的就出图：

| 工具名 | 所属环境 |
|---|---|
| `Image Gen` | ChatGPT / Codex |
| `image_generation` | Kimi |
| Seedream | 豆包 |

清单里都不可用时，会再找环境里其他名字的生图能力；全都没有就只输出提炼后的文字结构。

## 怎么用，效果什么样

见 [完整说明和 5 个真实案例](./handdrawn-architecture-visualizer/README.md)。

## 许可

[Apache License 2.0](./LICENSE)
