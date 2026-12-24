# Shijie-site · 视界 官方网站

视界（Android 媒体播放器）的静态站点，托管在 GitHub Pages：

- `index.html` — 产品介绍、下载入口、插件市场地址
- `trakt/callback/` — Trakt OAuth 授权回调落点。正式版由已验证的 App Link 直接接管，
  该页面只为未通过验证的环境提供「打开视界」兜底按钮，参数原样透传给
  `freeplay://trakt/callback?...` / `freeplay-debug://trakt/callback?...`
- `assets/` — 应用图标与界面截图

## 与 App 的耦合点

| 位置 | 值 |
| --- | --- |
| 回调地址 | `https://fandouniuniune-prog.github.io/Shijie-site/trakt/callback/` |
| App Link host / path | `fandouniuniune-prog.github.io` / `/Shijie-site/trakt/callback/` |
| assetlinks.json | 放在用户站点根仓 `fandouniuniune-prog.github.io` 的 `/.well-known/assetlinks.json` |
| 包名 / 签名 SHA-256 | `com.freeplay.mobile` / `b8ac611ba3b6680c180038fb1f97e399ecb6621019a7eed25333a870e4baa75b` |

改域名、改回调路径或换签名证书时，必须同步修改 `TraktConfig.REDIRECT_URI`、
`OAuthCallbackLinks`、`AndroidManifest.xml` 的 App Link 与本站回调页，四处缺一不可。
