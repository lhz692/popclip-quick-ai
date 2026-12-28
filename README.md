# Quick AI · PopClip 扩展

把 [Tinycast](https://tinycast.dev) 的 **Quick AI（快速 AI）** 接到 [PopClip](https://www.popclip.dev) 的文字选择条上：选中文字，点一下按钮，文字会直接送到 Tinycast 的 Quick AI 输入框。

## 功能

选中文字后，PopClip 文字条会出现 **Quick AI** 按钮。点击后：

- 默认使用**热键**方式：复制选中文字 → 唤出 Tinycast 面板 → 粘贴文字 → 按 `Tab` 进入 Quick AI。
- 也可在齿轮里切换为**链接**方式：用 `tinycast://` 链接直接把文字放进 Quick AI。

## 前置条件

- macOS 26 或更高版本
- 已安装 [Tinycast](https://tinycast.dev) 并开启 Quick AI
- 已安装 [PopClip](https://www.popclip.dev)

## 安装

### 方式一：Releases（推荐）

1. 打开 [Releases](https://github.com/lhz692/tinycast-popclip-quick-ai/releases/latest)，下载 `Quick-AI.popclipextz`。
2. 双击下载的 `Quick-AI.popclipextz`，PopClip 会提示安装。
3. 在 PopClip 设置中确认“Quick AI”已启用。

### 方式二：从源码安装

1. 下载本仓库。
2. 双击 `Tinycast-Quick-AI.popclipext` 文件夹，PopClip 会提示安装。
3. 也可以在 PopClip 设置中确认“Quick AI”已启用。

## 配置

在 PopClip 设置里找到 **Quick AI**，点齿轮：

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| 传递方式 | 热键（推荐） | `hotkey` 使用模拟按键；`deeplink` 使用 `tinycast://` 链接 |
| Tinycast 唤出快捷键 | `command space` | 仅热键方式使用，需与 Tinycast 中唤出面板的快捷键一致 |

如果 Tinycast 的唤出快捷键不是 `⌘Space`，请改成你在 Tinycast 里实际设置的组合，例如 `option space`。

## 使用

1. 在任意 App 中选中一段文字。
2. 点击 PopClip 的 **Quick AI** 按钮。
3. Tinycast 的 Quick AI 面板会打开，文字已填入输入框。
4. 按 `Enter` 发送给 AI。

## 两种传递方式

### 热键（默认）

PopClip 会依次执行：

1. 把选中文字写入剪贴板
2. 按下 Tinycast 唤出快捷键（默认 `⌘Space`）
3. 等待面板打开后按 `⌘V` 粘贴
4. 等待片刻后按 `Tab` 切换到 Quick AI

优点是没有额外确认弹窗；缺点是依赖面板打开速度。如果粘贴没进输入框，可以在 `Config.yaml` 中把 `wait 350` / `wait 200` 改大一些。

注意：剪贴板会被替换成你选中的文字。

### 链接（deeplink）

PopClip 会打开：

```text
tinycast://command/ai-chat?fallbackText=<URL 编码后的选中文字>
```

优点是路径确定，不依赖快捷键和界面时序；缺点是 Tinycast 会把外部链接携带的文本视为敏感输入，每次都会弹出确认框，需要点 **Run Once**。

## 常见问题

- **按了按钮没有反应**：确认 Tinycast 的唤出快捷键与齿轮里的 `Tinycast 唤出快捷键` 完全一致。
- **文字没有进 Quick AI**：把 `delivery` 改成 `deeplink` 试试，或加大 `Config.yaml` 里的等待时间。
- **Tinycast 提示链接确认**：这是 Tinycast 对外部 deeplink 的安全提示；链接方式每次都会出现，热键方式不会。
- **微信里选区消失**：选中后立即点击 PopClip 按钮，不要先切到其他 App。

## 自定义

打开 `Tinycast-Quick-AI.popclipext/Config.yaml` 可修改等待时间、默认传递方式或图标。脚本使用 PopClip 官方 API：`popclip.copyText()`、`popclip.pressKeys()` 和 `popclip.openUrl()`。
