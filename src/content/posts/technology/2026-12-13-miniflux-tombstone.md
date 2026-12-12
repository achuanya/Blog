---
author: 游钓四方
pubDatetime: 2026-12-13T00:05:00+08:00
title: Miniflux Debug Notes
featured: false
draft: false
tags:
  - 技术
  - 后端
  - 开源
  - PostgreSQL
cover: cover.svg
description: 友链页突然空了一半，日志却没有任何报错
---

几个月没打理博客了，今天打开友链页，发现订阅源掉了一半

打开日志，几乎都是「订阅源暂无文章，已跳过」

我去页面上挨个点强制刷新，依然没有任何反应，真是奇了怪了

于是我让 AI 去读仓库里的文档，发现了这么一段：

> Archiving deletes non-bookmarked, non-shared read entries from the database and records a tombstone to prevent the same entry from being imported again during a later feed refresh.
>
> Set to -1 to disable automatic archiving of read entries.
>
> Default is 60 days.

也就是说已读文章默认只保留 60 天，过期就会被系统自动清理，同时还为被清理的文章加上 BUFF

这下就解释得通了

Miniflux 本身只是一个阅读器，历史记录不可能无限制地保留，否则数据库只会越来越臃肿

但我的使用场景有点特殊

我博客的友链页面，会通过 [Miniflux Lite](https://github.com/achuanya/miniflux-lite) 获取每个订阅源的最新一篇文章，再展示在页面上。但很多博客半年都不更新，等期限一到，系统便清理了

实际上我也很久没有更新博客了，平时倒是没少折腾，日常解决问题都会习惯性写文档记录，笔记已堆积成山，该也整理整理了

不过这次从开始就跑题了，好奇心驱使下，我把 Miniflux 的部分核心实现翻了一遍，仅作记录

## 文章的生命周期

Miniflux 对文章状态的设计很简单：**未读 or 已读**

但文章并不是永久保存在数据库里。系统有一套自动归档机制，根据文章状态和保存时间决定是否清理

| 文章状态 | 保留时间 |
| :------: | :------: |
|   已读   |  60 天   |
|   未读   |  180 天  |

时间依据是`entries.created_at`，也就是文章被 Miniflux 写入数据库的时间，而不是 RSS 源中发布时间

不过，仅满足时间条件还不够，文章还必须同时满足下面两个条件：

```sql
-- 未收藏
starred IS FALSE
-- 未分享
AND share_code = ''
```

也就是说，已读或未读状态决定了对应的保留时间，而收藏和分享则是额外的保护条件

三个条件全部满足，文章才会进入清理流程

这个功能其实挺合理，但我的友链页面需要数据，哪怕博主十年不更新，我也不能让系统自动删

关于这一点，Ai 在 `docs\configuration.md` 中找到了对应的两个变量：

```bash file=".env"
# ==========================================
# 文章保留策略
# ==========================================
# -1 表示禁用自动删除
CLEANUP_ARCHIVE_READ_DAYS=-1
CLEANUP_ARCHIVE_UNREAD_DAYS=-1
```

重新创建容器，让环境变量生效：

```bash
docker compose up -d --force-recreate
```

但上面的是系统自动机制，页面的手动清理又不一样：

```sql
WITH deleted AS (
    DELETE FROM entries
    WHERE user_id = $1
      AND status = $2
      AND starred IS FALSE
      AND share_code = ''
    RETURNING feed_id, hash
)
INSERT INTO entry_tombstones (feed_id, hash)
SELECT feed_id, hash FROM deleted WHERE hash <> ''
ON CONFLICT (feed_id, hash) DO NOTHING;
```

它不考虑文章保存了多少天，而是直接删除当前用户所有已读、未收藏、未分享的文章。所以，即使关闭了自动行为，只要手动执行清空历史，文章还是会被删除，并且留下防重复记录

哪天抽空得改一下，无论自动档还是手动档，每个订阅源至少保留最新的一篇文章，既控制了体积也满足友链需求

### 防重复机制

前面有提到了 **Tombstone**，这也是本次真正的问题

没有它，文章被删除后，下一次刷新可能又会重新入库，也就不会出现这次友链数据消失的情况

Tombstone 可以理解专门记录已经删除的文章

无论执行哪种方式删除文章，它都会将被删除文章的 `feed_id` 和 `hash` 写入 `entry_tombstones`

```sql
INSERT INTO entry_tombstones (feed_id, hash) // [!code highlight]
SELECT feed_id, hash FROM deleted WHERE hash <> ''
ON CONFLICT (feed_id, hash) DO NOTHING;
```

这里关键在于`hash`

该值由订阅源的文章标识来计算，不同订阅源的标识也是五花八门，啥都有，不过通常是文章的完整 URL

可以把它理解成文章在对应订阅源中的身份证

而 `(feed_id, hash)` 则共同构成了识别文章的依据

整个删除过程大致如下：

```sql
 ┌───────────────────────────────────────────────────┐
 │                    entries 表                      
 │              存在一篇符合删除条件的文章                
 └───────────────────────────────────────────────────┘
                          ↓
                   DELETE + RETURNING
                          ↓
 ┌───────────────────────────────────────────────────┐
 │                    获取文章信息                      
 │                   feed_id = 8                     
 │                   hash = abc123                   
 └───────────────────────────────────────────────────┘
                          ↓
              INSERT INTO entry_tombstones
                          ↓
 ┌───────────────────────────────────────────────────┐
 │                 entry_tombstones                   
 │          保存 8、abc123，记录这篇文章已经被删除         
 └───────────────────────────────────────────────────┘
```

之后每次刷新订阅源，Miniflux 在插入新文章时，都会检查这张表：

```sql
WHERE NOT EXISTS (
    SELECT 1
    FROM entry_tombstones
    WHERE feed_id = $9 AND hash = $2
)
```

如果发现相同的 `feed_id` 和 `hash`，就不会再把文章插入数据库

这也解释了为什么我强制刷新没有效果，源站明明还在返回文章，但 Miniflux 认为这些文章早就处理过了，直接跳过

关于 Tombstone 的管理，我用 AI 扫了文档和源码，没有找到一个面向用户的独立清理入口

直接删除订阅源虽然也能解决关联问题，但为了清理 Tombstone 就把订阅源删掉，显然有点杀鸡用牛刀

## 解决问题

前面已经解决了后续自动清理的问题，之前已经删除的文章，还得另外处理

首先从 `.env` 中读取并检查连接变量

```shell
# 从 .env 获取变量
if . /root/code/miniflux-lite/.env \
   && [ -n "$API_URL" ] \
   && [ -n "$API_TOKEN" ] \
   && . /root/code/miniflux/.env \
   && [ -n "$DATABASE_URL" ]; then 
    echo "200 OK"
else 
    echo "500 ERROR"
fi

```

检查成功后，直接清空 Tombstone 表：

```shell
# 删除全部 entry_tombstones 值
docker exec 1Panel-postgresql-PjnA \
    psql "$DATABASE_URL" \
    -v ON_ERROR_STOP=1 \
    -c "DELETE FROM entry_tombstones;"

# 或者使用数据库连接字符串

docker exec PostgreSQL容器名称 \
    psql 'postgres://数据库用户名:数据库密码@数据库容器内部地址:数据库端口/数据库名称?sslmode=disable' \
    -v ON_ERROR_STOP=1 \
    -c "DELETE FROM entry_tombstones;"
```

## 刷新全部订阅源

Tombstone 清理完毕，接下来就是让 Miniflux 把文章重新获取回来

Return：HTTP、TIME(s)、ADDED、ENTRIES、FEED

```shell
start=$(date +%s); total=0; ok=0; added_sum=0; entries_sum=0; failed=""

printf '%-6s | %-10s | %-7s | %-9s | %s\n' "HTTP" "TIME(s)" "ADDED" "ENTRIES" "FEED"
printf '%s\n' '-------|------------|---------|-----------|------------------------------'

while IFS=$'\t' read -r id title; do
  total=$((total+1))

  before=$(curl -fsS -H "X-Auth-Token: $API_TOKEN" \
    "$API_URL/v1/feeds/$id/entries?limit=1&offset=0&order=published_at&direction=desc" | jq '.total')
  before=${before:-0}

  resp=$(curl -s -o /dev/null -w '%{http_code} %{time_total}' --max-time 180 \
    -X PUT -H "X-Auth-Token: $API_TOKEN" "$API_URL/v1/feeds/$id/refresh?force=true")
  code=${resp%% *}
  t=${resp##* }

  after=$(curl -fsS -H "X-Auth-Token: $API_TOKEN" \
    "$API_URL/v1/feeds/$id/entries?limit=1&offset=0&order=published_at&direction=desc" | jq '.total')
  after=${after:-0}

  added=$((after-before))
  added_sum=$((added_sum+added))
  entries_sum=$((entries_sum+after))
  t=$(printf '%.2f' "$t")

  printf '%-6s | %-10s | %-7s | %-9s | %s\n' "$code" "$t" "$added" "$after" "$title"

  case "$code" in
    2*) ok=$((ok+1));;
    *) failed="${failed}${title} (id=${id}, code=${code})"$'\n';;
  esac
done < <(curl -fsS -H "X-Auth-Token: $API_TOKEN" "$API_URL/v1/feeds" | jq -r '.[] | "\(.id)\t\(.title)"' | tr -d '\r')

printf '\n'
printf '%-10s | %s\n' "STAT" "DESCRIPTION"
printf '%s\n' '-----------|------------------------------'
printf '%-10s | %s\n' "$total" "订阅源总数"
printf '%-10s | %s\n' "$ok" "抓取成功"
printf '%-10s | %s\n' "$((total-ok))" "抓取失败"
printf '%-10s | %s\n' "$added_sum" "本次新增合计"
printf '%-10s | %s\n' "$entries_sum" "条目总数合计"
printf '%-10s | %s\n' "$(( $(date +%s)-start ))s" "总用时"

if [ -n "$failed" ]; then
  printf '\n失败的订阅源:\n'
  printf '%s' "$failed"
fi
```

| 排名 | 博主                                 | 文章数量 | 耗时 (s) |
| ---- | ------------------------------------ | -------- | -------- |
| 1    | [小十](https://www.xiaoten.com)      | 389 篇   | 1.47s    |
| 2    | [Mr.He](https://www.mrhe.net)        | 351 篇   | 2.24s    |
| 3    | [Fooleap](https://blog.fooleap.org/) | 251 篇   | 1.30s    |

## 最后

一切妥当后，顺手点进了 Miniflux 的 Releases，看看最近又更新了什么

直到我在 [Miniflux 2.3.0](https://github.com/miniflux/v2/releases?utm_source=chatgpt.com#release-2.3.0) 的更新日志里看到这么一行：

- Prevent archived/deleted entries from reappearing as unread by using a tombstone table and removing the `removed` entry status.