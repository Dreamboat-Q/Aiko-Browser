# 双指中心缩放 + 文字按屏宽重排（Aiko 个人修改版）

> 版本：`0.7.0-reflow.1`（versionCode 20，基于上游 v0.7.0 / versionCode 19）。
> 对应 issue：[UndergroundAlzar/Aiko-Browser#1](https://github.com/UndergroundAlzar/Aiko-Browser/issues/1) 需求 1。
> 参考体验：360 极速浏览器 Android「设置 → 网页浏览设置 → 自动换行」开启后的双指缩放（360 用私有内核扩展 `WebSettingsExtension.setTextWrapEnabled()`，普通系统 WebView 没有这个 API，这里用「WebView 原生 textZoom + 自绘双指手势 + JS 文本锚点补偿」实现同类效果）。

## 怎么用

1. 在文章 / 小说 / 普通网页上，用两根手指在**任意位置**捏合：
   - 张开 → 放大字号，最大 **250%**；
   - 捏合 → 缩小字号，最小 **50%**。
2. 文字按屏宽**重新排版**、不横向裁切；捏合中心下的文字（锚点）保持在手指附近不跳走。
3. 松手后 Toast 显示「字号 200% · 已按屏宽重排」，该缩放值写入**站点设置（SiteProfile.zoom）**，同一站点的新页面自动沿用；捏回 100% 清除记录。
4. 缩放后单指滚动、点击链接不受影响；缩放手势进行中不触发 WebView 原生缩放和页面滚动。

## 与 360 极速浏览器的对照

| 项目 | 360 极速浏览器（自动换行开启） | 本实现 |
| --- | --- | --- |
| 缩放入口 | 双指捏合，以捏合点为中心 | 双指捏合，以捏合点下文字为锚点（`caretRangeFromPoint`，退化 `elementFromPoint`） |
| 文字重排 | 私有内核 `setTextWrapEnabled` 按屏宽重排 | WebView 原生 `WebSettings.setTextZoom()` 触发按新字号的布局重排 |
| 横向裁切 | 无 | 无（宽度跟随视口；宽视口桌面页按 visualViewport 折算坐标，整页保持适配屏宽） |
| `user-scalable=no` 页面 | 可缩放 | 可缩放（textZoom 不受 viewport meta 的 `maximum-scale` / `user-scalable` 限制） |
| 界面元素（底栏、悬浮按钮） | 不缩放 | 不缩放（只改网页文字，原生 UI 不变） |
| 记忆 | 按站点设置 | 按站点记忆（同站新页面自动沿用） |

> 说明：arm64 版 360 极速浏览器在 x86 模拟器里内核崩溃（`qwv_crash libqihoowebview.so`），无法做同机双开实时对比；上表 360 一列依据 issue #1 描述与真机实测记录，本实现一列来自下方模拟器实测。

## 实现位置

| 文件 | 改动 |
| --- | --- |
| `MainActivity.java`（`ScrollWebView`） | `dispatchTouchEvent` 在第二指按下（`ACTION_POINTER_DOWN`）时接管双指手势：向 `super` 发 `ACTION_CANCEL` 并吞掉整段多指事件；`startZoomSession` / `onZoomMove` / `applyZoomStep` / `endZoomSession` 按双指间距相对起始间距的比例算出目标缩放（50–250），调用 `setTextZoom(baseTextZoom * z / 100)`，再通过 `evaluateJavascript` 让页面端锚点补偿；`ACTION_CANCEL`/中断时回滚 `textZoom`；松手时保存站点 zoom 并弹 Toast。 |
| `MainActivity.java`（`createWebView`） | `setBuiltInZoomControls(false)`、`setDisplayZoomControls(false)`、`setSupportZoom(false)`：关闭 WebView 原生缩放，避免与重排缩放两套手势打架。 |
| `PageToolkit.java` | 新增 `reflowZoomScript()`：注入 `window.__aikoReflowZoom`（`begin(vx,vy,z)` / `step(vx,vy,z)` / `end()`）。`begin` 在触点处取文本 Range 作锚点并记录 `off = 触点y - 锚点top`；每次 `step` 用 rAF 循环重测锚点，算出 `targetTop = 触点y − off × (z/z0)`，用 `scrollBy` 把锚点拉回触点附近（`pending` 标记 + `tries≥24 / calm≥3 且 tries≥5` 判稳，避免 textZoom 尚未应用时过早退出）。坐标按 `devicePixelRatio` 与 `visualViewport.scale/offset` 折算，兼容宽视口概览页。 |
| `SiteProfile.java` | 新增 `MIN_ZOOM = 50`、`MAX_ZOOM = 250`，构造/decode 时校验；zoom 编码为 `value << 2` 存 `site_profiles.xml`（bits 2..9）。 |

## 测试（仅 x86 模拟器，不动真机）

脚本在仓库外的 `test/`：`zoom_fixture.py` 起本地 HTTP 服务（`/article` 手机文章、`/novel` 带 `user-scalable=no`、`/desktop` 无 viewport 980px 宽页、`/plain` 同站第二页），`pinch.py` 通过 `/dev/input/event2` 注入双指捏合。

| 用例 | 结果 |
| --- | --- |
| 文章页 100% → 双指在屏幕中部张开 → 200%（及 250%、175%、105%） | 通过：文字按屏宽重排无裁切，Toast 显示字号，`site_profiles.xml` 写入对应值 |
| 锚点保持（捏合中心下的行放大后仍在手指附近） | 通过：如 105% 时 begin 锚点 top=301.7 / 触点偏移 7.6px，结束时仍在 ≈ 同一位置；桌面宽页 200% 误差约 11px（受最大滚动量限制） |
| 右侧焦点（x=400, y=450）捏合 | 通过：右侧正文照常放大重排，锚点保持 |
| 中段滚动后再捏合 | 通过：位置不乱跳 |
| 捏回 100% | 通过：恢复原布局，站点 zoom 记录清除 |
| 同站新页面 `/plain` | 通过：打开即沿用 150% |
| `user-scalable=no` 页面 `/novel` | 通过：可放大到 229% 并重排 |
| 无 viewport 的 980px 宽桌面页 `/desktop` | 通过：保持概览缩放显示，200% 在 980 布局内重排，整页仍适配屏宽、不裁切 |
| 缩放后单指上下滚动 | 通过：正常滚动 |

## 已知限制

- 只在 x86 模拟器（Android 15 / API 35，540×1080，WebView 124）实测，未上真机。
- 关闭原生缩放后，WebView 自带的双击缩放/缩放按钮不再可用（双击缩放重排暂未提供）。
- 缩放期间横向滚动位置会被复位到 0（保证不横向裁切）。
- 无限滚动 / 懒加载页面若在缩放瞬间于上方插入内容，锚点可能偏移。
- 站点字号 pill 档位仍是 75–200%，>200% 时无对应高亮档（标签仍显示实际百分比）。
- `AikoV040Ui.java` 的快览 WebView 未同步改动。
- 动态页面（如 canvas 画布、固定绝对定位的浮层）文字重排效果取决于页面自身布局。