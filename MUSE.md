# Muse（ちょぱ）側の運用メモ

- Muse はこのリポジトリを15分ごとに確認し、`posts/` 内の `status: "pending"` のフォルダを処理します。
- 投稿は `scheduled_at` を過ぎた最初のチェックで実行します（最大15分ほど遅れることがあります）。Instagram フィード / リール / ストーリーと Threads が対象です。
- 投稿が終わったら、対象フォルダの `post.json` の `status` を `"posted"` に書き換え、`posted_links` に各SNSの投稿URLを追記します。
- 失敗した場合は `status` を `"error"` にし、`error_note` に理由を書きます。同じ投稿を自動で再送はしません。
- 素材ファイルは投稿時にダウンロードして使います。`media_url` がある場合はそちらを優先します。
