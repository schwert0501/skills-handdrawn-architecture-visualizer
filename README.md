# handdrawn-architecture-visualizer

把技术内容转成手绘风格架构图的 Skill。白底、黑色手绘轮廓、少量橙色强调、横向 16:9，文字是主体、图标只做辅助，出来的图直接能放进 PPT。

你只需要说清想判断什么，提炼、选布局、定视觉约束都由 Skill 负责。

![手绘图 Skill 运行机制](./handdrawn-architecture-visualizer/images/skill-mechanism-v2.png)

## 安装

把 [`handdrawn-architecture-visualizer-skill.zip`](./handdrawn-architecture-visualizer-skill.zip) 拖进对话框，说一句：

```text
按包里的 INSTALL.md 装好这个 Skill
```

也可以手动装：把 [`handdrawn-architecture-visualizer/`](./handdrawn-architecture-visualizer) 整个目录复制到你那个 Agent 实际加载 Skill 的目录下（`.claude/skills/`、`.codex/skills/`、`.comate/skills/` 等，以你自己的为准，别照抄别人的路径）。细节见 [INSTALL.md](./INSTALL.md)。

### 装完测一下（30 秒）

装好之后说这么一句，一定要拿 comate 也测一遍：

```text
帮我用手绘图风格画一个具身产业未来格局的架构图，这个架构图要足够大，信息要足够多
```

![具身产业未来格局](./handdrawn-architecture-visualizer/images/demo-embodied-industry-landscape.png)

出来是白底 + 黑色手绘轮廓 + 少量橙色 + 16:9、文字为主图标很小，就对了。要是出来写实插画、3D、或者一大张人物图，说明 Skill 没被加载，回去看装的目录对不对。

## 出图靠宿主环境的生图工具

Skill 不带出图脚本，也不需要配任何凭证。每次画图前它会轮询当前环境的生图工具，轮到第一个能用的就出图：

| 工具名 | 所属环境 |
|---|---|
| `Image Gen` | ChatGPT / Codex |
| `image_generation` | Kimi |
| Seedream | 豆包 |

清单里都不可用时，会再找环境里其他名字的生图能力；全都没有就只输出提炼后的文字结构。

---

## AI 写得挑不出毛病我却读不下去（附解决）

### 读不下去，不是我不行

上周我 review 一份 AI 写的设计文档。4000 行，每条都有现状、改法、取舍

写得真好，但我真的好不想读啊。。。。

不读吧，感觉机器写的东西我怎么能相信呢？

读吧，感觉注意力已经追不上 AI 生成的速度了

被硬控了。。。

后来我想明白了，不是我不行

于是我换了个办法：**让 AI 写完再画出来。我看图，不看字**

每个问题，一张图

### 一、「这次改动，到底该不该改？」

提示词原话：

```text
修改目标是为了立即 ack 的收益是啥？
我不改会怎样？因为平常也没遇到作业非预期 1 小时以上啊
帮我用手绘图来表达
```

它回了我这张图：

![实际作业时长 vs 三条断线红线](./handdrawn-architecture-visualizer/images/fix-05-ack-early.png)

把三条断线阈值和实际作业时长画到同一条轴上，结论直接摆在脸上：

4 小时那条、60 分钟那条，都碰不到实际负载。**只有 broker 默认 30 分钟那条，正好压在作业时长区间里**

我悟了。。。

### 二、「这到底是不是个 bug？」

提示词原话：

```text
jm.log 这块我没太懂为啥有问题。我的预期就是不需要 24MB 日志的前 12MB 内容
帮我用手绘图来表达
```

![jm.log 的两个写者](./handdrawn-architecture-visualizer/images/fix-04-jmlog-writers.png)

真问题只在 `read()` 到 `truncate()` 那几十毫秒里，会切掉最新的几行，其实是一个小概率事件

**可改可不改**

### 三、「这里面，有没有一个词是写反的？」

提示词原话：

```text
online 这个工作流核心设计.md 哪里是可能存在问题的？帮我用手绘图风格来表达核心流程和核心概念
```

![一条消息的生命周期](./handdrawn-architecture-visualizer/images/online-02-sequence-v1.png)

我核对的时候，发现了错：

DROP 那个框里，`updatable is False` 被写成了 `updatable ≠ False`

一个词，整个判断反了

**这种错，图上一眼能看见**

### 四、「真出事了，这事是谁该管的？」

提示词原话：

```text
写一下 online_job_manager 和 online_user_manager 的 docs，参考 group-sidecar-core-design.md，
要带手绘图来体现核心设计，核心概念，核心交互，核心边界
```

![核心边界](./handdrawn-architecture-visualizer/images/online-05-boundary-v1.png)

架构文档都只写谁负责什么，可线上事故，全出在「两边都以为对方管」的地方

**边界很重要，而边界这个东西，用图来看，天然视觉优势啊~~**

### 五、「修了多少，还剩什么，谁在守着？」

提示词原话：

```text
好，结合之前整体的风险项给我输出一个修改计划吧，最好结合手绘图来输出给我 review，
这样我能更好理解，更好 review
```

![已知缺口现状](./handdrawn-architecture-visualizer/images/online-06-risk-map-v1.png)

17 条缺口，14 条已修，3 条留着，每条后面挂着对应的回归用例编号

**这张现在是我们做稳定性评审的第一页**

### 我说的话，全部长这样

把上面五句排在一起看，这就是我这一周说过的全部「提示词」：

```text
批次四的架构改动，不太理解。我不改会怎样？
jm.log 这块我没太懂为啥有问题。
图片改了吗？我只看图片 review
那核对一下，md 里的图片逻辑是否还是最新的？
要带手绘图来体现核心设计、核心概念、核心交互、核心边界
最好结合手绘图来输出给我 review，这样我能更好理解
```

**我只负责说清一件事：我想判断什么。** 剩下的是它的活

这套东西的门槛几乎为零：会提问就会用

### 我踩过的四个坑

**1. 先把文字写透，再画图**

内容没想清楚，画出来就是漂亮的废话

**2. 每张图生成完必须自己看一遍**

这一周大概 10 分之 1 的图重画过，有些画得不符合预期很正常

**3. 一张图只答一个问题**

信息往图上堆，就退化成了带框的文档，该走神还是走神

**4. 注意力要挪对地方**

从「理解它写了什么」，挪到「判断它对不对」

挑你手上最绕的那一节，让 AI 画出来试试

大概率，你会在图上看见一个读两遍都没发现的问题

我上面那次省掉的架构改动，就是这么来的

---

## 这是我的示例，欢迎围观

| 汇报主题 | 文件 |
|---|---|
| 01 生产异常信息汇总机器人设计 | [01-智能报错信息汇总机器人.pptx](./handdrawn-architecture-visualizer/docs/01-智能报错信息汇总机器人.pptx) |
| 04 group 工作流状态卡死分析 | [04-2-group工作流-后端-作业卡死复盘.pptx](./handdrawn-architecture-visualizer/docs/04-2-group工作流-后端-作业卡死复盘.pptx) |
| 05 在线工作流 corner case 问题优化 | [05-在线工作流重构.pptx](./handdrawn-architecture-visualizer/docs/05-在线工作流重构.pptx) |
| 07 A10 GPU 端到端推理极致优化 | [07-GPU推理模式重构-汇报.pptx](./handdrawn-architecture-visualizer/docs/07-GPU推理模式重构-汇报.pptx) |

## 许可

[Apache License 2.0](./LICENSE)

---

读到这里了，如果对你有帮助，顺手来个 ⭐ **Star** 吧，这将是对我最大的鼓励~~





