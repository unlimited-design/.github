![Unlimited Design · 把一张画，演成一场戏。](./brand/cover.png)

**Unlimited Design** 为二维动画创作者开发工具。用一句话描述角色该怎么演，再打开工程，细调落脚、回头和镜头停留的时刻。

[**Unlimited Motion →**](https://github.com/unlimited-design/unlimited-motion) · [**Motion Bench →**](https://github.com/unlimited-design/motion-bench) · [Agent Skill](https://github.com/unlimited-design/unlimited-motion/blob/main/SKILL.md) · [示例工程](https://github.com/unlimited-design/unlimited-motion/tree/main/examples)

## 选一个起点

| 你想做的事 | 项目 | 产物 |
| --- | --- | --- |
| 把一张图做成带字幕的短片 | [Studio](https://github.com/unlimited-design/unlimited-studio) · 公开 | 可编辑工程、表演和视频 |
| 改关节、落脚时刻或相机曲线 | [Motion](https://github.com/unlimited-design/unlimited-motion) · 公开 | 画稿、骨骼、动作脚本与本地渲染结果 |
| 比较两版成片的动作质量 | [Bench](https://github.com/unlimited-design/motion-bench) · 公开 | 标准题库、自动盲评、GSB 对比与可视化报告 |

## 一只狐狸，十二秒的山路

[![《Last Light》动画预览。背灯的狐狸沿渡槽奔向山口，点击查看有声成片。](https://raw.githubusercontent.com/unlimited-design/unlimited-motion/1780bc68d1751f59efc5d1d8b21ba94c50879f04/docs/media/cover.webp)](https://github.com/unlimited-design/unlimited-motion/blob/main/docs/media/last-light.mp4)

**Last Light** · [看有声成片](https://github.com/unlimited-design/unlimited-motion/blob/main/docs/media/last-light.mp4) / [拆开这一镜](https://github.com/unlimited-design/unlimited-motion/tree/main/examples/last-light)

狐狸跑过渡槽，越过路坎，在星盘前放慢脚步。整段表演只用了一张分层画稿。沿着下面三个文件，你可以看清它是怎么动起来的。

| 想改什么 | 从这里开始 |
| --- | --- |
| 换一盏灯，保留角色的动作 | [角色画稿 · courier.svg](https://github.com/unlimited-design/unlimited-motion/blob/main/assets/cast/courier.svg) |
| 调整尾巴、四肢和头部的支点 | [骨骼绑定 · rig.json](https://github.com/unlimited-design/unlimited-motion/blob/main/examples/last-light/rig.json) |
| 把起跳提早一点，让镜头多等一拍 | [动作与镜头 · take.json](https://github.com/unlimited-design/unlimited-motion/blob/main/examples/last-light/take.json) |

打开动作脚本，找到第 6.05 秒的关键帧。这里的 `"lift": 37` 控制腾空高度，前后两个关键帧的 `lift` 都是 0。把 37 改小，狐狸就会跳得更低。

想试试人物表演？看看 [Sweet Dreams 的三轮修改](https://github.com/unlimited-design/unlimited-motion/tree/main/examples/sweet-dreams)，同一张人像，三种不同的反应。

## 动作生成得对不对，用同一套标准来比

[Motion Bench](https://github.com/unlimited-design/motion-bench) 是面向 Unlimited Motion 的视频运动评测工具。它不只判断视频能否播放，还会按固定任务和验收点检查动作是否完成，帮助定位版本迭代中的改进和退步。

- **标准测试集**：人物、动物、多物体、科普、绘本五类场景，共 40 道任务、120 个验收点。
- **细粒度评估**：覆盖轨迹、肢体动作、时序、接触物理、空间连续性、镜头等 10 个运动维度。
- **自动化盲评**：支持本地视频或 HTTP 生成服务，结合动态关键帧和视觉裁判进行匿名 A/B 对比。
- **可复现报告**：自动输出验收通过率、GSB 胜负、失败原因和耗时，生成双视频对比网页。

[查看题库、评测方法与报告 →](https://github.com/unlimited-design/motion-bench)

[使用指南](https://github.com/unlimited-design/unlimited-motion#快速开始) · [工程格式](https://github.com/unlimited-design/unlimited-motion/blob/main/docs/format.md) · [反馈问题](https://github.com/unlimited-design/unlimited-motion/issues)
