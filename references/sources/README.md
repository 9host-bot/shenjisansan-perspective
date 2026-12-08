# 采集记录（sources）

## 可用接口（2026-12-08 实测）
- `api.bilibili.com/x/web-interface/search/type`：关键词搜索，返回 author/mid/bvid/play/pubdate/description
- `x/polymer/web-space/seasons_series_list?mid=27219987`：14 个合集与 season_id
- `x/polymer/web-space/seasons_archives_list?mid=&season_id=&page_size=100`：合集内全量标题、播放、时长、发布时间
- `x/web-interface/view?bvid=`：aid/cid/desc/stat/pubdate
- `x/v2/reply?type=1&oid=<aid>&sort=2`：评论，含 upper.top 置顶
- `x/v2/reply/main?type=1&oid=&mode=3`：含 replies 与分页 cursor，可筛 mid=27219987 找他本人回复
- `x/space/article?mid=&pn=&ps=30&sort=publish_time`：27 篇文章元数据
- `www.bilibili.com/read/cv<id>`：文章正文可直接抓

## 不可用
- `x/space/arc/search`、`x/space/wbi/arc/search`、`x/space/navnum`、`x/space/channel/video`、`x/polymer/web-dynamic`、`x/space/dynamic` 均空或 404
- `x/article/view?id=` 空
- 全部视频无 AI 字幕（`x/player/wbi/v2` 的 subtitle.subtitles 为空数组）——因此没有视频文字稿，只有标题、简介、评论

## 关键 ID
- mid 27219987；代表作 aid：310407938（情景模拟）、287147156（现金流量表）、662510325（用人话讲全流程）、1050413929（看账勾稽）、754254332（货币资金01）、526183631（抽凭）、115381830359276（50 年后的审计）、114707906237907（审 计 现 状）
- 长文 cv：42750624（黑话01）、42904752（黑话03）、35757864（3000 块）、7203949（货币资金底稿）、7965897（账龄）、40651600（AI 写说明）、44675057（银行函证）、22009832（实操课销售页）
