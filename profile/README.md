![Unlimited Design · 把一张画，演成一场戏。](./brand/cover.png)

**Unlimited Design** 为二维动画创作者开发工具。用一句话描述角色该怎么演，再打开工程，细调落脚、回头和镜头停留的时刻。

[**Unlimited Motion →**](https://github.com/unlimited-design/unlimited-motion) · [Agent Skill](https://github.com/unlimited-design/unlimited-motion/blob/main/SKILL.md) · [示例工程](https://github.com/unlimited-design/unlimited-motion/tree/main/examples)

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

[使用指南](https://github.com/unlimited-design/unlimited-motion#快速开始) · [工程格式](https://github.com/unlimited-design/unlimited-motion/blob/main/docs/format.md) · [反馈问题](https://github.com/unlimited-design/unlimited-motion/issues)
