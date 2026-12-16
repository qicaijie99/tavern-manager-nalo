# 店长娜洛 · Tavern Manager Nalo

[**下载切换器整合版 · Windows**](https://github.com/qicaijie99/tavern-manager-nalu/releases/download/v3.3.2.3/Nalu-Switcher-3.3.2.3-Windows.zip)　｜　[**下载手动版 · 无 EXE**](https://github.com/qicaijie99/tavern-manager-nalu/releases/download/v3.3.2.3/Nalu-Visuals-3.3.2.3.zip)　｜　[English](#english)

《酒鬼女神的酒诡》非官方角色外观 MOD　·　Steam / Windows　·　**v3.3.2.3**

![店长娜洛举杯相迎，AI 生成宣传插画](media/cover.jpg)

今晚由娜洛看店。进门时是她向你问好，举杯时能看到她卷起的金色长发和耳边的两片绿叶。她会在立绘、待机、对白和动作中接替法姆，原版配音和玩法保持不变。

## 选一个下载

两个版本都有完整的 **54 段动画、185 张贴图和一份口型表**。无需安装旧版、UE4SS 或其他加载器。**请勿混装**。

| 下载 | 适合你，如果你想… | 第一步 |
| --- | --- | --- |
| [切换器整合版 · 110.46 MiB](https://github.com/qicaijie99/tavern-manager-nalu/releases/download/v3.3.2.3/Nalu-Switcher-3.3.2.3-Windows.zip) | 用按钮启用、恢复原版或撤销上一次操作 | 解压到游戏目录外，运行 `NaluModSwitcher.exe` |
| [纯手动版 · 109.13 MiB](https://github.com/qicaijie99/tavern-manager-nalu/releases/download/v3.3.2.3/Nalu-Visuals-3.3.2.3.zip) | 自己复制六个文件，无需运行额外程序 | 解压到空目录，按下方路径复制 |

[所有版本](https://github.com/qicaijie99/tavern-manager-nalu/releases) · [SHA-256 校验值](https://github.com/qicaijie99/tavern-manager-nalu/releases/download/v3.3.2.3/SHA256SUMS.txt) · [报告问题](https://github.com/qicaijie99/tavern-manager-nalu/issues)

请使用上方下载按钮或 Releases 中的安装包。GitHub 自动生成的 Source code 和 Code → Download ZIP 只含本页说明与预览图。

## 安装和卸载

先退出游戏，停用其他替换法姆画面的 MOD。如果手动装过旧版娜洛或 FoxGirl，将旧包备份到 `Content\Paks` 之外。保留原版文件和其他 MOD。

### 用切换器

1. 在游戏目录外解压并运行。工具为中文界面，需要 .NET Framework 4.7.1 或更高版本。程序未签名，偏好手动安装可以直接选上面的纯手动版。
2. 如果没有自动识别游戏，点击「选择目录」，选择包含 `PUKEY_GODDESS_SHOT_TRICK.exe` 的目录。
3. 点击「启用娜洛」。右上角出现「娜洛 V3.3.2.3」后，从 Steam 启动。
4. 想换回法姆时，退出游戏，点击「恢复原版外观」。想回到上一次切换之前，选择「撤销」。请保留 `%LOCALAPPDATA%\NaluModSwitcher` 下的备份。

![中文外观切换器，展示游戏立绘，使用示例路径与模拟状态](media/switcher.png)

[切换器操作与升级说明](docs/SWITCHER-zh-CN.txt)

### 手动复制

1. 在 Steam 库右键游戏，选择「管理 → 浏览本地文件」。
2. 在 EXE 同级找到游戏同名文件夹，将解压出的同名文件夹合并进去。若提示覆盖，先停下检查旧版。
3. 从游戏根目录核对以下路径。`~mods` 不存在时可新建。

```text
PUKEY_GODDESS_SHOT_TRICK.exe
PUKEY_GODDESS_SHOT_TRICK/
└── Content/Paks/~mods/
    ├── NaluVisuals_v3323_1050_P.pak
    ├── NaluVisuals_v3323_1050_P.ucas
    ├── NaluVisuals_v3323_1050_P.utoc
    ├── NaluTextures_v3323_1051_P.pak
    ├── NaluTextures_v3323_1051_P.ucas
    └── NaluTextures_v3323_1051_P.utoc
```

卸载时退出游戏，仅移出上面六个文件。升级时先移出旧版两组文件，再放入新版。[完整安装说明](docs/INSTALL.txt)

## 本版变化

v3.3.2.3 重新处理了 24 张口型贴图和一份口型定位表，减轻娜洛说话时嘴边出现的矩形色块。片头、部分剧情 CG、结局缩略图仍使用原版画面。

<details>
<summary>查看举杯动作的制作贴图</summary>

![娜洛举杯动作贴图预览，未叠加游戏场景](media/toast.png)

</details>

出现问题时，请提供游戏版本、安装方式、遇到问题的场景及其他外观 MOD 名称。截图前请遮挡个人路径。

## English

**Choose one complete download** for [Drunken Goddess Reflux](https://store.steampowered.com/app/4150720/Drunken_Goddess_Reflux/) on Steam for Windows.

- [Windows switcher with all assets](https://github.com/qicaijie99/tavern-manager-nalu/releases/download/v3.3.2.3/Nalu-Switcher-3.3.2.3-Windows.zip) · Extract outside the game. The Chinese interface supports enable, restore and undo. Unsigned, requires .NET Framework 4.7.1+. [Button guide](docs/SWITCHER-en.txt)
- [Manual version without an executable](https://github.com/qicaijie99/tavern-manager-nalu/releases/download/v3.3.2.3/Nalu-Visuals-3.3.2.3.zip) · Close the game and merge the extracted game folder next to the EXE. Remove only the six listed files to uninstall. [Installation guide](docs/INSTALL.txt)

Nalu replaces Femme Soule in portraits, idle loops, dialogue and actions. Both downloads include 54 clips, 185 textures and one mouth placement table. Version 3.3.2.3 reduces the rectangular border around the mouth during speech. Voices, gameplay, the opening movie, some story art and ending thumbnails remain unchanged. No UE4SS or previous version is required.

## 制作说明 · Credits

本作品为《酒鬼女神的酒诡》的非官方二次创作。角色画稿含 GPT Image 生成内容，制作使用了本地 ComfyUI、Real-ESRGAN、L0 平滑、逐帧合成与口型定位。封面为 AI 宣传插画，切换器图使用模拟状态，举杯图为制作贴图。代码与文案编写也使用了 AI。

Unofficial fan project. Rights remain with the respective owners. The mod includes AI-generated artwork, local processing and animation compositing. The cover is AI-generated promotional art. The switcher preview uses an example path and simulated state. The toast preview is a production texture.
