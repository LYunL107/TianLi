# 天力轮胎官网（tianli-tyre.com）中英文数据抓取与校验报告

## 1. 总体汇总

| 数据模块 | 英文站 (www.tianli-tyre.com) | 中文站 (cn.tianli-tyre.com) | 合计 |
| :--- | ---: | ---: | ---: |
| 产品分类 (`categories`) | 6 | 6 | 12 |
| 产品详情 (`products`) | 244 (另见下方旧站异常说明) | 214 | 458 |
| 轮胎规格明细行 (`product_specs`) | 2034 | 1914 | 3948 |
| 新闻资讯 (`news`) | 28 | 90 | 118 |
| 轮胎课堂 (`faqs`) | 0 | 1 | 1 |
| 品牌/基础页面 (`pages`) | 4 | 4 | 8 |
| 经销商查询 (`/dealer.html`) | 0（原站数据库为空） | 0（原站数据库为空） | 0 |

## 2. 静态媒体资源下载与校验

- **媒体文件总数**：1283 个（成功 **1278** 个，失败 **5** 个）
- **总磁盘占用**：**1216.74 MB**
- **按类型分布**：图片 `1272` 个、视频 `6` 个、文档 `0` 个
- **数据引用路径本地核对**：共核对 1190 个引用路径，本地缺失或 0 字节文件数：**5**

## 3. 各产品分类数量核对

| 语言 | 分类名称 | URL Path | 列表声明数 | 实际解析详情数 |
| :--- | :--- | :--- | ---: | ---: |
| EN | Radial OTR | `/Radial-OTR-Tires` | 65 | 58 |
| EN | Bias OTR | `/Bias-OTR-Tires` | 56 | 55 |
| EN | Agricultural Tires | `/Agricultural-Tires` | 74 | 74 |
| EN | Forestry Tires | `/Forestry-Tires` | 20 | 20 |
| EN | Port Tires | `/Port-Tires` | 29 | 28 |
| EN | Sand Tires | `/Sand-Tires` | 9 | 9 |
| CN | 全钢工程子午线轮胎 | `/quanganggongchengluntai` | 49 | 49 |
| CN | 斜交工程轮胎 | `/xiejiaogongchengluntai` | 60 | 60 |
| CN | 农业轮胎 | `/nongyeluntai` | 51 | 51 |
| CN | 林业轮胎 | `/linyeluntai` | 18 | 18 |
| CN | 港口轮胎 | `/gangkouluntai` | 27 | 27 |
| CN | 沙漠轮胎 | `/shamoluntai` | 9 | 9 |

## 4. 旧站本身存在的数据异常（已定位并尽可能抢救）

### 4.1 英文站旧 CMS 的 `+` 号 Slug 冲突与 500 报错（共 9 处）
英文站旧系统在生成产品 URL 时自动去掉了花纹名中的 `+` 号，导致：
- **2 个产品详情页在旧官网本身即返回 HTTP 500 报错**（无法打开详情页，但已从列表页卡片抢救出名称、封面图、卖点文案至 `data/en_anomalous_products_salvaged.json`）：
  - `/Radial-OTR-Tires/TUE302` (HTTP 500) — 对应花纹：**TUE302+**（中文站对应：`/quanganggongchengluntai/175`）
  - `/Radial-OTR-Tires/TUE666` (HTTP 500) — 对应花纹：**TUE666+**（中文站对应：`无直接同名`）
- **7 组产品因 URL 冲突指向同一详情页**（英文站 `/product` 共展示 253 张卡片，去重 URL 后为 246 个，其中 244 个返回 200）：
  - `/Bias-OTR-Tires/SOOPER-SCOOPER-1-L-5S` 被 2 张卡片共用：**SOOPER SCOOPER-1+ L-5S / SOOPER SCOOPER-1 L-5S**（列表中另一款卡片的封面图与卖点已抢救至 `data/en_anomalous_products_salvaged.json`）
  - `/Port-Tires/HARBOUR4A` 被 2 张卡片共用：**HARBOUR4A / HARBOUR4A+**（列表中另一款卡片的封面图与卖点已抢救至 `data/en_anomalous_products_salvaged.json`）
  - `/Radial-OTR-Tires/TUE333` 被 2 张卡片共用：**TUE333 / TUE333+**（列表中另一款卡片的封面图与卖点已抢救至 `data/en_anomalous_products_salvaged.json`）
  - `/Radial-OTR-Tires/TUE402PRO` 被 2 张卡片共用：**TUE402PRO / TUE402PRO**（列表中另一款卡片的封面图与卖点已抢救至 `data/en_anomalous_products_salvaged.json`）
  - `/Radial-OTR-Tires/TUE410` 被 2 张卡片共用：**TUE410 / TUE410+**（列表中另一款卡片的封面图与卖点已抢救至 `data/en_anomalous_products_salvaged.json`）
  - `/Radial-OTR-Tires/TUE500` 被 2 张卡片共用：**TUE500 / TUE500+**（列表中另一款卡片的封面图与卖点已抢救至 `data/en_anomalous_products_salvaged.json`）
  - `/Radial-OTR-Tires/TUL300` 被 2 张卡片共用：**TUL300 / TUL300+**（列表中另一款卡片的封面图与卖点已抢救至 `data/en_anomalous_products_salvaged.json`）

### 4.2 产品缺图 / 缺规格表核查
- 无主图产品数：**1**
- 无 HTML 规格表行数据的产品数：**0**（其中 0 个使用图片形式展示规格表，图片已一并下载）

### 4.3 下载失败的静态资源清单（原站 404 或失效链接）
- `https://www.westlakeotr.com/upload/image/20240812/1723446565980552.jpg` -> HTTP 500 (usages: news_body:/gongsixinwen/15)
- `https://www.westlakeotr.com/upload/image/20240812/1723446645722690.jpg` -> HTTP 500 (usages: news_body:/gongsixinwen/15)
- `https://www.westlakeotr.com/upload/image/20240812/1723446718239201.jpg` -> HTTP 500 (usages: news_body:/gongsixinwen/15)
- `https://www.westlakeotr.com/upload/image/20240812/1723447013701343.jpg` -> HTTP 500 (usages: news_body:/gongsixinwen/15)
- `https://www.westlakeotr.com/upload/image/20240812/1723447041713754.jpg` -> HTTP 500 (usages: news_body:/gongsixinwen/15)

## 5. 跳过项说明
- 英文站网站地图底部的 3 个受限下载页（`/generic-form`、`/electronic-sample-book`、`/tire-rendering`）均重定向至 `/login`，按约定跳过。

## 6. SQLite 数据库表行数 (`data/tianli.db`)

| 表名 | 行数 |
| :--- | ---: |
| `categories` | 12 |
| `products` | 458 |
| `product_specs` | 3948 |
| `news` | 118 |
| `faqs` | 1 |
| `pages` | 8 |
| `seo_url_map` | 612 |
| `assets` | 1285 |
