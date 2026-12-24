# kimi · Codex 桌面宠物

大家好呀，这是我的小猫 kimi！它是一只赛尔凯克卷毛猫，背上有金棕色的卷毛，胸前有一圈蓬松的白围脖。

[下载 v1.0.4 安装包](https://github.com/LiyuanMAI/Kimi/releases/download/v1.0.4/kimi-codex-pet.zip) · [版本说明](https://github.com/LiyuanMAI/Kimi/releases/tag/v1.0.4) · [English](#install-in-english)

| 闲下来时 | Codex 工作时 |
| :---: | :---: |
| ![kimi 坐好后慢慢眨眼](previews/idle.gif) | ![kimi 蜷成金棕色毛球转圈](previews/working.gif) |

向左或向右拖动 kimi，它会朝前看，竖着尾巴跟你小跑。仔细看，蓬松的尾尖还会打个弯。

![kimi 竖起尾巴向左和向右小跑](previews/side-run.gif)

## 安装到 Codex

**直接安装**

复制下面的整行链接，粘贴到浏览器地址栏，按回车后在 Codex 里确认安装。

```text
codex://pets/install?name=kimi&imageUrl=https%3A%2F%2Fraw.githubusercontent.com%2FLiyuanMAI%2FKimi%2Fv1.0.4%2Fkimi%2Fspritesheet.webp&description=kimi%20is%20a%20golden-brown%20and%20white%20Selkirk%20Rex%20kitten%20who%20stays%20curled%20in%20a%20ball%20and%20spins%20while%20Codex%20works.&spriteVersionNumber=2
```

**手动安装或更新**

1. [下载 kimi 桌宠 ZIP](https://github.com/LiyuanMAI/Kimi/releases/download/v1.0.4/kimi-codex-pet.zip)，解压后找到包含 `pet.json` 和 `spritesheet.webp` 的 `kimi` 文件夹。
2. 将整个 `kimi` 文件夹放进 Windows 的 `%USERPROFILE%\.codex\pets\` 或 macOS 的 `~/.codex/pets/`。如果设置过 `CODEX_HOME`，请使用该目录下的 `pets` 文件夹。更新已有的本地安装时，替换原文件夹中的这两个文件。
3. 在 Codex 桌面客户端打开「设置 → 宠物（Pets）」，刷新并选中 **kimi**。如果浮窗已收起，点「唤醒宠物（Wake Pet）」。

## 探头动作预览

![kimi 从边缘慢慢探出一只眼睛](previews/edge-peek-concept.gif)

这段 GIF 参考了 kimi 藏在挡板后面偷看的照片。它只作展示，拖到屏幕边缘不会触发这段动画。

## 文件

| 文件 | 用途 |
| --- | --- |
| `kimi/pet.json` | 桌宠名称、说明和格式版本 |
| `kimi/spritesheet.webp` | 透明动画图集，含九种状态和十六个注视方向 |
| `previews/` | 坐姿、工作转圈、左右小跑和探头示意 |

图集的 `running-left` 和 `running-right` 各有八帧。`running` 对应 Codex 工作状态，kimi 在六帧里始终蜷成一团，原地转一整圈。

美术由 ImageGen 参考 kimi 的照片绘制。桌宠美术及本说明以 **LiyuanMAI** 署名，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 分享。

## Install in English

kimi is a golden-brown and white Selkirk Rex kitten who stays curled in a ball and spins while Codex works. Drag kimi in either direction to see the raised-tail trot.

[Download the pet](https://github.com/LiyuanMAI/Kimi/releases/download/v1.0.4/kimi-codex-pet.zip). Extract the ZIP and copy the `kimi` folder to `~/.codex/pets/` (Windows: `%USERPROFILE%\.codex\pets\`). Open **Settings → Pets**, refresh, and select **kimi**. The edge-peeking GIF is a concept preview only.
