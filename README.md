# ジャジバ公式SNS 投稿受け渡しリポジトリ

Claude が作った投稿を、Muse（ちょぱ）が読み取って Meta（Instagram・Threads・Facebook ページ）に投稿するためのリポジトリです。

## 役割

| 担当 | やること |
|---|---|
| Claude | 素材の編集・文章とハッシュタグ作成。`posts/` にフォルダを置く。YouTube・TikTok などは Postiz から投稿 |
| Muse（ちょぱ） | `status: "pending"` のフォルダを読み、`scheduled_at` に Instagram・Threads・Facebook へ投稿。結果を `status` に書き戻す |

Facebook ページも 2026-12-01 から Muse の担当です。`captions` が空の媒体には投稿されません。Muse 側の詳しい動きは [MUSE.md](MUSE.md) を参照。

## フォルダ

`posts/YYYY-MM-DD-<slug>/` に `post.json` と素材を入れます。

## post.json

```json
{
  "scheduled_at": "2026-12-03T12:00:00+09:00",
  "type": "feed | reel | story",
  "media": ["IMG_001.jpg"],
  "cover": "動画がある場合のカバー画像ファイル名（任意）",
  "media_url": "重い動画をリポジトリに入れない場合のダウンロードURL（任意）",
  "captions": {
    "instagram": "文面＋ハッシュタグ",
    "threads": "文面＋ハッシュタグ",
    "facebook": "文面＋ハッシュタグ"
  },
  "status": "pending"
}
```

## 決まり

- `scheduled_at` はタイムゾーン付き（`+09:00`）。
- `media` は表示順。Instagram のカルーセルは全素材を同じ縦横比にする。
- Instagram の文面は 2,200 字以内。
- Threads に動画を出す場合、カバー画像を同じフォルダに入れて `cover` に書く。
- 投稿が終わったら Muse が `status` を `"posted"` に書き換えてリンクを追記する。失敗したら `"error"` と理由を書く。
- Claude は `status` が `"pending"` 以外のフォルダを書き換えない。
