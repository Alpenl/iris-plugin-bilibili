# 哔哩哔哩插件（`community.bilibili` · Protocol 2 / ABI 2）

面向 [Iris](https://github.com/Alpenl/iris)（`v0.0.3+`）的**独立哔哩哔哩 Wasm 沙箱插件**，完全基于公开的 `iris-plugin-sdk` 构建，零主体代码侵入。

## 核心特性

1. **双登录与安全凭据隔离（`secrets`）**：
   - 支持**客户端扫码登录**与**浏览器 Cookie（`SESSDATA` / `bili_jct`）导入登录**，自动完成 WBI 动态密钥刷新与参数签名；登录态加密存储于系统凭据库（macOS Keychain / Windows 凭据管理器）。
2. **七大媒体源浏览与搜索（`media_source`）**：
   - 侧栏内置：`首页推荐`、`热门与排行`、`关注动态`、`我的收藏`（支持收藏夹展开与夹内搜索）、`番剧与影视`、`观看历史`、`哔哩直播`。
3. **链接直达与编码/画质选流（`url_resolver`）**：
   - 支持直接打开 `bilibili.com/video/BV...`、`bangumi/play/ep...`、`live.bilibili.com/...`、`b23.tv/...` 短链，或通过命令面板输入 `BV / av / ep / 直播间号` 起播。
   - 支持 **DASH 音画分轨**（杜比视界 / 8K / 4K / 1080P60 高码率，HEVC / AV1 / AVC 编码优选与多 CDN 备用线路自动切换）以及直播 HLS 播放。
4. **弹幕、字幕与章节增强（`media_enhance` + `ui_overlay`）**：
   - 自动拉取并解压 XML 实时弹幕渲染叠加（支持右键菜单随时开关与刷新）、CC/AI 字幕自动转 WebVTT 挂载，以及视频看点章节进度条标记。

## 安装方式

1. 前往本仓库 **Releases** 页面下载最新版的 `community.bilibili.irisplugin`（附 `SHA256SUMS` 校验）。
2. 打开 **Iris → 设置 → 插件 → 安装插件包**，选择 `community.bilibili.irisplugin` 并确认权限审查即可启用。

## 本地开发与可重现打包

```bash
# 1. 运行完整离线单元测试
cargo test --locked

# 2. 编译 Wasm 并执行双次可重现校验打包
rustup target add wasm32-unknown-unknown
python3 -B package.py --locked --verify-reproducible --versioned-copy
```

构建产物输出至 `dist/community.bilibili.irisplugin` 与 `dist/SHA256SUMS`。

## 许可证

采用 `MIT OR Apache-2.0` 双重许可发布。
