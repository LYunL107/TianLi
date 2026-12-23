# 天力轮胎官网（tianli-tyre.com）中英文数据迁移交付包

本交付包包含 `https://www.tianli-tyre.com/`（英文站）与 `https://cn.tianli-tyre.com/`（中文站）全站公开页面的结构化数据、本地化媒体原文件、原始 HTML 快照及完整性校验报告。

## 目录说明

- `data/`：面向自研后台的结构化数据（JSON / CSV / SQLite 三份同步）
  - `tianli.db`：SQLite 单文件数据库，含 `categories`、`products`、`product_specs`、`news`、`faqs`、`pages`、`seo_url_map`、`assets` 8 张表
  - `categories.{json,csv}`：中英文 12 个产品分类（各 6 大类）
  - `products.{json,csv}`：458 个产品详情（EN 244 + CN 214），含轮播图、卖点、应用类型、性能图标、精简规格表 HTML
  - `product_specs.{json,csv}`：3,948 条展开合并单元格后的轮胎规格明细行（含归一化核心字段与完整原始列 `cells`）
  - `news.{json,csv}`：118 篇中英文新闻（EN 28 + CN 90），正文 `<img>` 路径已自动改写为 `assets/...` 相对路径
  - `faqs.{json,csv}`：中文站天力轮胎课堂文章（1 篇）
  - `pages.json`：首页、关于天力、联系天力、隐私政策的结构化版块与正文
  - `seo_url_map.csv`：全站 612 个旧 URL 与 SEO Meta 映射表（用于新站 301 重定向）
  - `assets_manifest.{json,csv}`：全部 1,283 个媒体资源的原 URL、本地路径、大小、MD5 与下载状态
  - `en_anomalous_products_salvaged.json`：旧站英文版 9 处 `+` 号 URL 冲突/500 报错产品的列表卡片抢救数据
- `assets/`：本地化的 1,278 个媒体原文件（1,272 张图片 + 6 个视频，约 1.22 GB），保留 `assets/en/...` 与 `assets/cn/...` 原路径结构
- `reports/migration_report.md`：全量数据核对与旧站异常说明报告
- `raw/site/`：全站 732 个原始页面 HTML 与筛选接口 JSON 快照（备查与二次解析用）

## 自研后台快速对接建议

1. 将整个 `assets/` 目录上传至新站的 OSS / COS / S3 或静态文件服务器；
2. 导入 `data/tianli.db` 或 JSON/CSV 到新站数据库时，将数据中的 `assets/` 路径前缀批量替换为新图床域名（如 `https://cdn.your-domain.com/`）即可全站生效；
3. 上线前参考 `data/seo_url_map.csv` 为旧站 URL 配置 301 跳转。
