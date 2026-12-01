# Muse（ちょぱ）側の運用メモ

- Muse はこのリポジトリを定期的に確認し、`posts/` 内の `status: "pending"` のフォルダを処理します。
- Instagram フィード / リールは予約投稿を使います。Threads とストーリーは指定時刻にその場で投稿します。
- 投稿が終わったら、対象フォルダの `post.json` の `status` を `"posted"` に書き換え、`posted_links` に各SNSの投稿URLを追記します。
- 失敗した場合は `status` を `"error"` にし、`error_note` に理由を書きます。同じ投稿を自動で再送はしません。
- 素材ファイルは投稿時にダウンロードして使います。`media_url` がある場合はそちらを優先します。
