# 垂钓人生 · PakePlus 打包说明（iOS）

这个文件夹就是 PakePlus 需要的「静态文件包」：入口是 `index.html`，游戏所有代码、画面、存档逻辑全部在这一个文件里，无任何外链、无网络请求，断网也能玩。

```
垂钓人生-PakePlus/
├── index.html        ← 入口（整款游戏，242KB）
├── icon.png          ← 1024×1024 应用图标（PakePlus「APP 图标」选这个）
├── icon-512.png      ← 512（PWA / 备用）
├── icon-180.png      ← 180（iOS 添加到主屏用，index.html 已引用）
└── manifest.json     ← 可选，走 PWA 路线时用
```

## 一、PakePlus 里怎么填

新建项目后，按下面填（其余留默认）：

| 配置项 | 填什么 |
|---|---|
| APP 名称 | `垂钓人生`（不要带空格） |
| 网站地址 | 选「本地文件」，指向本文件夹的 `index.html`（也可以直接把整个文件夹拖进去） |
| APP 标识 | `com.ryan.fishinglife` |
| APP 版本 | `0.1.0` |
| APP 图标 | 本文件夹的 `icon.png` |
| 圆角图标 | 勾上 |
| 窗口模式 | 选 **iPhone**（要 iPad 就选 iPad） |
| 窗口大小 | 不用管，移动端按屏幕自适应 |
| 开发调试 | 第一次打包建议勾上，出问题能在控制台看报错 |

保存 → 预览（确认是竖屏游戏画面）→ 发布。云端打包走 GitHub Actions，大约 10 分钟。

## 二、iOS 安装的现实问题

PakePlus 只负责「把网页变成 App 工程」，**不做签名**，所以：

- 装到自己手机上：需要有 Apple 开发者账号（个人账号 $99/年），用 Xcode 打开打包产物签名安装；没有账号可以用 AltStore / Sideloadly 这类 7 天免费签名工具。
- 想给别人用（TestFlight / App Store）：必须有开发者账号 + 审核，游戏里没有内购、没有联网，审核阻力不大。
- 只想自己随手玩：不必打包，Safari 打开页面 → 分享 → **添加到主屏幕**，效果和 App 几乎一样（全屏、无地址栏、有图标），存档也在本地。

## 三、这一版为 iOS 做的适配

- `viewport-fit=cover` + `apple-mobile-web-app-*` 全套标签，全屏无状态栏遮挡
- 刘海与底部 Home 条的**安全区自动测量**：顶栏、鱼护、背包、三根竖条、摇杆、抛竿键都会按真机安全区内缩，判定区不变
- 禁用了双击缩放、长按弹出菜单、页面橡皮筋回弹
- 存档走 `localStorage`（键 `fishing_save_v1`），WKWebView 内正常持久化
- 音效为 WebAudio 实时合成，首次触摸后解锁，无需加载音频文件

## 四、当前界面参数（想微调就改这几行）

| 位置 | 说明 |
|---|---|
| `body.portrait .fight-hud .bar` | 张力/收线竖条：40×344 |
| `body.portrait .fight-hud .bar[style]` | 体力竖条：32×344 |
| `body.portrait .dir-hint` | 「鱼向左冲」提示：31px，屏幕中段 |
| `body.portrait .hud-center` | 顶部说明条：21px 半透明胶囊 |
| `--safe-t` / `--safe-b` | 安全区变量，由 `resize()` 自动写入，不用手改 |
