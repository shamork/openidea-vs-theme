# Visual Studio Themes for OpenIDEA

一个非官方的 [OpenIDEA](https://github.com/l0ng-ai/openidea) 主题插件，包含三组配色，每组均提供 Light 和 Dark。配色参考 Visual Studio 风格，并为 OpenIDEA 调整了对比度，不是微软原版主题导出。

- **2017/2019**：共用经典蓝灰界面，方法和变量沿用正文色。
- **2022**：中性灰界面，方法、参数和类型分别着色。
- **2026**：紫色强调色、冷灰背景，搭配更明亮的深色语法配色。

## 配色预览

![Visual Studio 2017/2019、2022、2026 深色与浅色主题对比](./preview.png)

左列为深色，右列为浅色。图片使用主题文件中的颜色渲染同一段 C# 示例，并非 IDE 截图。

## 安装与切换

1. 从 [Releases](https://github.com/shamork/openidea-vs-theme/releases/latest) 下载 `.oiplugin` 文件。在 OpenIDEA 的「设置 → 插件」中打开齿轮菜单，选择「从插件包文件安装…」，打开下载的文件。也可直接选择源码中的 `plugin.toml`，无需编译。
2. 进入「设置 → 外观与行为 → 外观 → 主题」，选择对应的 Visual Studio 主题。
3. 若代码颜色没有随主题变化，将「设置 → 编辑器 → 配色方案」改为「主题默认」。自定义强调色也会覆盖主题的强调色。

每个主题的界面和编辑器颜色均在对应的 [主题文件](themes/) 中。未指定的颜色继承 OpenIDEA 的深色或浅色基础主题。参见 [OpenIDEA 主题指南](https://openidea.sh/zh/plugins/guides/themes)。
