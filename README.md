# shuyuan-km

Koma 韩语（`ko`）书源订阅仓库。

书源移植自 [keiyoushi/extensions-source](https://github.com/keiyoushi/extensions-source) 的 `src/ko` 目录，按该库的移植规范逐项对照后实现为 Koma WASM 源，并在真实站点上验证过列表、搜索、详情、目录与阅读链路。

## 订阅地址

```
https://raw.githubusercontent.com/wzxyz/shuyuan-km/main/index.json
```

## 当前书源

| 书源 | 目录 | 站点 | 内容分级 |
|---|---|---|---|
| RawDEX | `ko-rawdex` | rawdex.net | 成人向 |
| PandaToons | `ko-pandatoons` | pandatoons.com | 成人向 |
| Manga24 | `ko-manga24` | ko.manga24.net | 成人向 |
| Cookmana | `ko-cookmana` | cookmana12.com | 成人向 |
| Mangatoki | `ko-mangatoki` | mg.mangatoki2.com | 成人向 |
| DDToon | `ko-ddtoon` | ddtoon35.com | 含成人内容 |
| GoodToon | `ko-goodtoon` | www.goodtoon015.com | 含成人内容 |
| NewXToon | `ko-newxtoon` | newxtoon5.com | 含成人内容 |
| Marumaru | `ko-marumaru` | marumaru112.com | 含成人内容 |
| Toonkor | `ko-toonkor` | 015.toonkor.net | 含成人内容 |
| 11toon | `ko-toon11` | www.11toon.com | 含成人内容 |
| Wolf.com | `ko-wolf` | wfwf558.com | 含成人内容 |
| Naver Webtoon | `ko-navercomic` | comic.naver.com | 全年龄 |
| Toonily | `ko-toonily` | toonily.com | 含成人内容 |
| ManhwaClub.net | `ko-manhwaclub` | manhwaclub.net | 成人向 |

## 新增：英文源（覆盖 A Dangerous Deal）

`A Dangerous Deal and The Girl Next Door`（韩文原名 `위험한 거래 그리고 옆집 여자`）此前只有 RawDEX 与 Toonkor 收录，现补充两个英文源：

- **Toonily**（`ko-toonily`）：Madara 阅读器，作品经 `/serie/` 索引，实测 74 章。
- **ManhwaClub.net**（`ko-manhwaclub`）：Madara 阅读器，实测 75 话（译版），生肉 raw 话按上游 en/ko 规则过滤掉。

两者均移植自 keiyoushi/extensions-source（`src/en/toonily`、`src/all/manhwaclubnet`）并在真实站点验证。

## 分类筛选

各书源在「浏览」和「搜索」两个入口都提供官网自身的筛选项，选中后直接按该条件取数据：

| 书源 | 筛选项 | 数量 |
|---|---|---|
| PandaToons | 题材 | 16 |
| DDToon | 题材 | 16 |
| GoodToon | 题材 | 28 |
| NewXToon | 题材 | 20 |
| Marumaru | 题材 | 22 |
| RawDEX | 题材 | 12 |
| Manga24 | 分类 | 10 |
| Cookmana | 题材 | 27 |
| Mangatoki | 排序 | 2 |
| Naver Webtoon | 排序 | 5 |
| 11toon | 排序 | 3 |
| Wolf.com | 排序 | 3 |

Toonkor 站点当前对所有路径返回同一列表（类型、状态、排序均不生效），因此不提供筛选项，避免给出无效的分类。

## 未收录的站点

以下上游 `src/ko` 站点在移植时无法通过源内实现访问，故未收录：

- **BlackToon**、**Jjaptoon**：域名已下线（DNS 无解析/超时）。
- **Newtoki (SBXH)**、**NameeToon**：站点被 Cloudflare 的人机校验拦截，源内请求只能拿到校验页。
- **RidiBooks**、**Lezhin Comics**：目录与阅读需要账号登录会话，且为付费授权内容。

## 说明

- 每个源目录内含 `README.md`，记录该源与上游实现的逐项对照、参考差异和验证结果。
- 图标取自各站点官方发布的品牌资源；处理方式记在对应源的 `README.md`。
