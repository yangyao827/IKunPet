# IKunPet — 小黑子

> 鸡你太美~

“小黑子”是一只为 Codex / ChatGPT 桌面端制作的 v2 动画宠物：圆润的小黄鸭造型、银灰色中分发型、黑白运动服，以及随身携带的橙色篮球。

![小黑子在宠物选择页中的效果](assets/codex-pets-preview.png)

## 动画效果

宠物图集包含 9 组标准状态动画：待机、向右移动、向左移动、挥手、跳跃、失败、等待输入、工作中和结果审阅。

![小黑子动画总览](assets/animation-overview.png)

此外还包含 v2 格式要求的 16 个连续观察方向：

![小黑子 16 向观察设计图](assets/look-directions.png)

## 文件结构

```text
IKunPet/
├─ pet/
│  ├─ pet.json          # 宠物名称、简介和图集版本
│  └─ spritesheet.webp  # 1536 × 2288 的 v2 动画图集
└─ assets/              # README 效果图
```

## 安装教程

### Windows

1. 下载或克隆本仓库。
2. 在资源管理器地址栏输入 `%USERPROFILE%\.codex\pets` 并回车。
3. 新建文件夹 `silver-feather-baller`。
4. 将仓库 `pet` 目录中的 `pet.json` 和 `spritesheet.webp` 复制进去。
5. 打开 Codex，进入 **Settings → Pets**，点击 **Refresh**。
6. 选择“小黑子”，再使用 `/pet` 或 **Wake Pet** 唤醒它。

也可以在 PowerShell 中运行：

```powershell
$target = Join-Path $env:USERPROFILE ".codex\pets\silver-feather-baller"
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item ".\pet\pet.json", ".\pet\spritesheet.webp" -Destination $target -Force
```

### macOS / Linux

在仓库根目录运行：

```bash
mkdir -p ~/.codex/pets/silver-feather-baller
cp pet/pet.json pet/spritesheet.webp ~/.codex/pets/silver-feather-baller/
```

然后打开 Codex，进入 **Settings → Pets**，点击 **Refresh** 并选择“小黑子”。

## 使用方法

- **显示或隐藏宠物**：输入 `/pet`，或使用命令菜单中的 **Wake Pet / Tuck Away Pet**。
- **切换宠物**：进入 **Settings → Pets**。
- **终端中使用**：在支持宠物显示的 Codex CLI 中输入 `/pets` 打开选择器。

## 常见问题

### 安装后看不到宠物

确认目录结构必须正好是：

```text
~/.codex/pets/silver-feather-baller/pet.json
~/.codex/pets/silver-feather-baller/spritesheet.webp
```

之后回到 **Settings → Pets** 点击 **Refresh**。如果仍未出现，请重启 Codex。

### 宠物没有动画

检查系统是否启用了“减少动态效果 / Reduced Motion”。启用该设置时，宠物可能只显示静态帧。

### 可以修改名字和简介吗？

可以。编辑 `pet.json` 中的 `displayName` 和 `description`，不要修改 `spriteVersionNumber: 2` 或 `spritesheetPath`。修改后重新复制配置并在宠物设置中刷新。

## 图集规格

- 格式：WebP，透明背景
- 尺寸：1536 × 2288
- 单帧：192 × 208
- 布局：8 列 × 11 行
- 版本：`spriteVersionNumber: 2`

