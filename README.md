# 樱之刻·翡翠画廊 | Sakura no Toki: Emerald Gallery

一款专为 **Antigravity** 桌面端打造的浅色古典水彩画廊自定义主题插件，灵感源自视觉小说《樱之刻（サクラノ刻）》中的天才少女画家 **「本间心铃」**。

以清透的**浅玉翡翠宣纸**为底、**古董香槟鎏金**勾勒细线、**暗红茶绯红**点染心铃眼眸主色，将千年樱花冠、未完画架、幼年心铃与黑猫背影，以及细红木鎏金画笔流淌出的樱粉丝绸流烟融入日常对话与编码体验。

---

## 视觉预览 / Previews

### Home 欢迎页 · 千年樱终章余韵
![Home Preview](previews/preview-home.webp)

### Chat 对话页 · 细笔淡樱流烟与渐隐猫步
![Chat Preview](previews/preview-chat.webp)

---

## 主题特色 / Features

- **浅玉秘瓷古典画廊色板**：低疲劳浅绿宣纸底色（`#E9F6EF`）无缝衔接侧栏与顶栏，半透明象牙白卡片搭配古董金细框，全部 11 项核心对比度均通过 WCAG AA 护眼校验。
- **油画颜料盘代码高亮**：专为浅色宣纸调校的 Prism 语法高亮（朱砂红关键字、古典群青函数、古董金赭石字符串、松绿灰注释），长时间阅读清透不刺眼。
- **双场景定制壁纸 + 矢量动态呼吸层**：
  - **Home 页**：2K 古典水彩插画，呈现古董鎏金双线画框、千年樱古树、未完画架与幼年心铃携黑猫离去的背影。
  - **Chat 页**：极简无框宣纸构图，左上探出千年樱花枝，左下四瓣落樱与四枚圆润渐隐小猫爪印，右下古董红木金笔轻点出零噪点淡樱丝绸流烟温柔环绕底部输入框，并叠加轻盈的 SVG 呼吸柔光与极慢飘瓣（支持 `prefers-reduced-motion` 减弱动态）。

### 核心色卡

| 用途 | 色值 | 意象说明 |
| :--- | :--- | :--- |
| 主背景 (`background`) | `#E9F6EF` | 浅玉翡翠宣纸底色 |
| 侧边栏 (`sidebar`) | `#E6F4EC` | 薄雾秘瓷绿，与画布自然融为一体 |
| 卡片与输入框 (`card`) | `#FBFDFCD8` | 温润半透明象牙白瓷底 |
| 边框细线 (`border` / `cardBorder`) | `#B2904E2E` / `#B2904E52` | 古董香槟鎏金细线 |
| 核心高亮 (`primary`) | `#A6324A` | 心铃暗红茶绯红眼眸 |
| 链接 (`link`) | `#2E568A` | 藏蓝缎带古典群青 |

---

## 安装方法 / Installation

将本仓库放到 Antigravity 本地插件目录中即可直接生效，无需任何编译或额外依赖。

### 方式一：使用 Git 克隆（推荐，方便后续更新）

- **Windows (PowerShell)**：
  ```powershell
  git clone https://github.com/Misakuraring/sakura-no-toki-emerald-gallery.git "$env:USERPROFILE\.gemini\config\plugins\sakura-no-toki-emerald-gallery"
  ```

- **macOS / Linux**：
  ```bash
  git clone https://github.com/Misakuraring/sakura-no-toki-emerald-gallery.git ~/.gemini/config/plugins/sakura-no-toki-emerald-gallery
  ```

### 方式二：手动下载 ZIP

1. 点击本仓库右上角 **Code → Download ZIP** 并解压；
2. 将解压后的文件夹重命名为 `sakura-no-toki-emerald-gallery`（确保目录内直接包含 `plugin.json`、`themes/` 和 `assets/`）；
3. 移动到对应系统的插件目录：
   - **Windows**：`C:\Users\<你的用户名>\.gemini\config\plugins\sakura-no-toki-emerald-gallery\`
   - **macOS / Linux**：`~/.gemini/config/plugins/sakura-no-toki-emerald-gallery/`

### 启用主题

1. 重新打开或刷新 **Antigravity** 桌面端；
2. 前往 **Settings（设置）→ Appearance（外观）→ Preset（预设）**；
3. 选择 **樱之刻·翡翠画廊** 即可应用。

---

## 兼容性提示 / Compatibility Notes

- 如果您同时安装了 **`agy-beautify`** 等外观增强插件，请在其模块设置中关闭 **「外观美化 / 液态玻璃」** 等主题色覆盖项，以免覆盖本主题的浅玉翡翠侧栏与配色（其余如监控台、自动压缩、中文汉化等实用模块可正常保留）。
- 更新壁纸后若遇到桌面端图片缓存未刷新，可在 **Settings → Appearance → Preset** 中先切换一次 `Default`，再切回 **樱之刻·翡翠画廊**。

---

## 版权与免责声明 / Disclaimer & License

- 本项目为基于游戏《樱之刻（サクラノ刻）》（枕 / Makura）角色与意象创作的**非商业同人粉丝主题插件**，与官方没有任何隶属或商业合作关系。
- 仓库中的壁纸图像素材为 AI 辅助生成并经人工二次精修合成，**仅供个人学习交流与桌面美化使用，严禁用于任何商业用途或二次售卖**。
- 本项目的主题 JSON 配色配置与 SVG 矢量脚本遵循 [MIT License](LICENSE) 开源。
