![Unlimited Studio · 从一句话、一张图，到一部动画。](./brand/cover.png)

**[Studio 工作台](https://github.com/unlimited-design/unlimited-studio) · [Motion 引擎](https://github.com/unlimited-design/unlimited-motion) · [Bench 评测](https://github.com/unlimited-design/motion-bench)**

**Unlimited Design** 是一组开源的二维动画工具。你可以在 Studio 里做一条短片，用 Motion 调整角色的表演，再用 Motion Bench 比较两版动作。

## 从第一条短片开始

| [月亮为什么会变弯？](https://github.com/unlimited-design/unlimited-studio/blob/main/docs/media/moon.mp4) | [指南针小跳](https://github.com/unlimited-design/unlimited-studio/blob/main/docs/media/compass.mp4) | [梅下追蝶](https://github.com/unlimited-design/unlimited-studio/blob/main/docs/media/plum.mp4) |
| :---: | :---: | :---: |
| [![Q 版讲解员与月相图解](./brand/moon.webp)](https://github.com/unlimited-design/unlimited-studio/blob/main/docs/media/moon.mp4) | [![山谷里的指南针起跳落地](./brand/compass.webp)](https://github.com/unlimited-design/unlimited-studio/blob/main/docs/media/compass.mp4) | [![剪纸人物跟着金蝶转动视线](./brand/plum.webp)](https://github.com/unlimited-design/unlimited-studio/blob/main/docs/media/plum.mp4) |
| Q 版讲解员 · 10 秒 | SVG 动效 · 3 秒 | 剪纸动画 · 12 秒 |

第一次用，建议先试中间这枚指南针。[打开 Studio 的本地教程](https://github.com/unlimited-design/unlimited-studio#先试一段本地动画)，导入现成 SVG，选「小跳后落地」。装好工作台后，这一步无需模型或 API Key。

制作讲解视频时，想改一句台词，可以在[作品库](https://github.com/unlimited-design/unlimited-studio#在作品库修改分镜)里选中那一镜，重新配音并保存新版。

## 让狐狸跳得低一点

[![《Last Light》动画预览，提灯信使沿着渡槽奔向山口。](https://raw.githubusercontent.com/unlimited-design/unlimited-motion/1780bc68d1751f59efc5d1d8b21ba94c50879f04/docs/media/cover.webp)](https://github.com/unlimited-design/unlimited-motion/blob/main/docs/media/last-light.mp4)

**Last Light** · [看 12 秒有声成片](https://github.com/unlimited-design/unlimited-motion/blob/main/docs/media/last-light.mp4) · [打开 Motion 示例](https://github.com/unlimited-design/unlimited-motion/tree/main/examples/last-light)

狐狸跑过渡槽，在第 6.05 秒腾空。想改变这一跳，保留[角色画稿](https://github.com/unlimited-design/unlimited-motion/blob/main/assets/cast/courier.svg)和[骨骼绑定](https://github.com/unlimited-design/unlimited-motion/blob/main/examples/last-light/rig.json)，把[动作脚本](https://github.com/unlimited-design/unlimited-motion/blob/main/examples/last-light/take.json)中的 `"lift": 37` 调小，再渲染一次。

也可以用 [Agent Skill](https://github.com/unlimited-design/unlimited-motion/blob/main/SKILL.md) 描述动作，或从 [CLI 快速开始](https://github.com/unlimited-design/unlimited-motion#快速开始)直接出片。

## 怎么知道动作改对了？

以「园丁搬花盆」为例。园丁有没有先屈膝？花盆离地时，双手还扶着盆沿吗？最后有没有站直，把花盆举到腰部？

[**Motion Bench**](https://github.com/unlimited-design/motion-bench) 用同一组验收点比较两版视频。五类场景共 40 道题、120 个验收点。可以先跑[离线演示](https://github.com/unlimited-design/motion-bench#快速开始)看双视频报告，再用自己的素材和视觉裁判做[正式评测](https://github.com/unlimited-design/motion-bench#对比两版成片)。

---

**反馈问题**　[Studio](https://github.com/unlimited-design/unlimited-studio/issues) · [Motion](https://github.com/unlimited-design/unlimited-motion/issues) · [Bench](https://github.com/unlimited-design/motion-bench/issues)
