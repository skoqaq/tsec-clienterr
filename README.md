# tsec-clienterr

腾讯 T-Sec Web 应用防火墙（WAF）默认拦截页面及各类自定义静态错误页模板集合。

## 目录结构

| 目录 / 文件 | 说明 |
| :--- | :--- |
| `index.html` / `tsec404/` | T-Sec WAF 默认拦截与 404 错误页模板 |
| `btpanel-default/` | 常见站点状态页（`404-error.html`、`default-created.html`、`site-not-found.html`、`website-suspended.html`） |
| `cloudflare/` | Cloudflare 拦截提示页示例 |
| `flight24/` / `kiwifarms/` / `skk1020/` / `sukka/` | 第三方风格参考与自定义错误页模板 |
| `static/` | 共享样式与 SVG 图标资源 |

## 使用说明

静态页面可直接挂载至 Nginx、OpenResty 或对象存储，配合 `error_page` 指令作为自定义错误响应页：

```bash
python -m http.server 8080
```