<p align="center">
  <img src="docs/logo-ghost-wave-effect.svg" alt="Reasonix shadcn" width="360"/>
</p>

<p align="center">
  <strong>Reasonix 桌面端 · shadcn/ui 版</strong>
</p>

<p align="center">
  基于 <a href="https://ui.shadcn.com/">shadcn/ui</a> 中性设计体系重做视觉的桌面编程 agent。
</p>

<p align="center">
  <a href="./README.md">English</a>
  &nbsp;·&nbsp;
  <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://github.com/teee32/reasonix-shadcn/releases/latest"><img src="https://img.shields.io/badge/下载-macOS-000?style=flat-square&labelColor=161b22&logo=apple&logoColor=white" alt="下载 macOS 版"/></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-8b949e?style=flat-square&labelColor=161b22" alt="MIT"/></a>
  <a href="https://github.com/esengine/DeepSeek-Reasonix"><img src="https://img.shields.io/badge/上游-DeepSeek--Reasonix-58a6ff?style=flat-square&labelColor=161b22&logo=github&logoColor=white" alt="上游项目"/></a>
</p>

<br/>

## 下载

到 **[Releases](https://github.com/teee32/reasonix-shadcn/releases/latest)** 下载即用，不需要装工具链、不需要自己编译。

| 平台 | 文件 |
| --- | --- |
| macOS（Apple Silicon + Intel） | `Reasonix-shadcn-macOS-universal.zip` |

解压后把 `reasonix-desktop.app` 拖进「应用程序」即可。

应用是自签名而非公证版本，所以 macOS 首次打开会拦一次。右键点应用 →
**打开** → **打开**，或者直接清掉隔离标记：

```bash
xattr -dr com.apple.quarantine /Applications/reasonix-desktop.app
```

<br/>

## 界面预览

<p align="center">
  <img src="docs/shadcn-desktop-dark.jpg" alt="深色主题" width="900"/>
</p>

<p align="center">
  <img src="docs/shadcn-desktop-light.jpg" alt="浅色主题与文件浏览器" width="900"/>
</p>

<p align="center">
  <img src="docs/shadcn-desktop-creation.jpg" alt="创作模式" width="900"/>
</p>

<br/>

## 改了什么

这是给 [Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 换了一层视觉。
功能、布局结构与交互逻辑都没动，只改外观。

**配色。** 橙色强调与高饱和状态色换成 shadcn 的无色相中性灰阶。主操作在深色下是
近白色、浅色下是近黑色 —— 这是 shadcn 的标准做法。

**主题。** 六个方向分别映射到 shadcn 的权威基色，因此方向之间只有色相差异，
明度层级、边框透明度、焦点环和圆角在六个方向中完全一致：

| 方向 | shadcn 基色 |
| --- | --- |
| 石墨 Graphite | Neutral |
| 极光 Aurora | Mauve |
| 精炼 Slate | Zinc |
| 深邃 Carbon | Taupe |
| 柔和 Nocturne | Mist |
| 琥珀 Amber | Olive |

**几何。** 圆角原本混用 7/8/9/11/12px，现在统一从一个基准（`0.625rem`）派生出
`sm / md / lg / xl` 四级阶梯。焦点态改为 shadcn 的 3px `ring/50` 加边框变色，
阴影收敛到 `xs / sm / md` 三级。

**基元组件。** 按钮（含 ghost、secondary 变体）、输入框、下拉菜单、对话框、
Badge、Tooltip（改为反色）、Toast、卡片和输入区,全部对齐 shadcn 的控件尺度 ——
`h-9` / `h-8`、`rounded-md`、`gap-2`。

**布局。** 经典与工作台两种布局重新按同一密度排布：侧栏主操作去掉了渐变和彩色
发光、搜索框改成真正的输入框、面板卡片补上内部留白、状态栏去掉 `|` 分隔符、
工作台 dock 的标签栏改成真正的 shadcn Tabs。

样式表最终**比原先更小** —— app-shell CSS 从 110.4 KiB 降到 107.0 KiB（gzip），
因为六个主题方向现在共享一套派生骨架，不再各自重复约 90 个令牌。

<br/>

## 从源码构建

需要 Go 1.24+、Node 24+、pnpm 10，以及项目固定版本的 Wails CLI。

```bash
make wails-install                      # 安装固定版本的 Wails CLI
cd desktop && wails build -platform darwin/universal
```

开发模式（带热重载）：

```bash
./dev
```

<br/>

## 致谢与归属

本项目基于 **[esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix)**，
由 Reasonix 贡献者开发 —— agent 引擎、桌面外壳以及 `internal/` 下的全部内容都是
他们的成果。本分支只重做了前端视觉。

设计语言来自 **[shadcn/ui](https://ui.shadcn.com/)**。

采用 [MIT](./LICENSE) 许可证，与上游一致。

---

## 致谢

本项目受 [LINUX DO](https://linux.do) 社区启发和支持。
