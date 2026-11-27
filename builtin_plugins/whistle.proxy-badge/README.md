# whistle.proxy-badge

在页面左下角显示一个 **代理中 · 域名 · 时间** 的小标识，用来一眼确认当前页面确实走了 whistle 代理。
点击标识可收起为圆形 `W` 按钮，再点展开。

该插件随 `@zhictory/whistle` 一起发布（`builtin_plugins/whistle.proxy-badge`），无需单独安装。

## 用法

在 Rules 里加一条规则：

```
* whistle.proxy-badge://
```

也可以只对特定域名生效：

```
example.com whistle.proxy-badge://
```

规则会应用插件自带的默认规则（只注入 HTML 文档）：

```
* jsPrepend://`{whistle.proxy-badge/proxy-badge.js}` enable://strictHtml
```

## 值

| 值 | 说明 |
| --- | --- |
| `{whistle.proxy-badge/proxy-badge.js}` | 徽标脚本本体，可手动用于 `jsPrepend://` 等协议 |

## 行为说明

- 仅注入 HTML 文档（`enable://strictHtml`），不会污染 JS/CSS/JSON 等响应；
- 顶层窗口才显示，iframe 内自动跳过；
- 同一页面只注入一次（`window.__whistleProxyBadge` 守卫）；
- 纯前端脚本，不发起任何网络请求，不改动页面内容。
