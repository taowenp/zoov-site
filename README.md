# Zoov 智慧食安官网（静态站）

自包含静态站点，无构建步骤，三个文件即可部署：

- `index.html` — 首页
- `404.html` — 404 页（GitHub Pages / Cloudflare Pages 自动使用）
- `README.md` — 本说明

## 本地预览

```bash
cd ~/Documents/zoov-site
python3 -m http.server 8080
# 打开 http://127.0.0.1:8080
```

## 部署目标

| 平台 | 地址形态 | 说明 |
|---|---|---|
| GitHub Pages | `https://<用户名>.github.io/zoov-site/` | 公开仓库 + Pages |
| Firebase Hosting | `https://<project>.web.app/` | Spark 免费计划，无需绑卡 |
| Cloudflare Pages | `https://<project>.pages.dev/` | 需要 Cloudflare 账号与 API Token |

## 发布前请替换

- `mailto:contact@example.com` 换成真实邮箱或表单地址
- 页脚的联系方式与备案信息
- 如需正式域名，在对应平台绑定自定义域名（境外托管无需 ICP 备案；大陆托管需要）
