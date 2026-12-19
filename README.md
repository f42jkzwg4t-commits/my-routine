# MY ROUTINE（無料静的サイト）
このフォルダはサイトのプログラムのみです。個人記録は入っていません。

## GitHub Pages の無料公開手順
1. GitHub Freeのアカウントでログインし、新しい公開リポジトリ（例 my-routine）を作成。公開するのはこのフォルダ内のサイトファイルだけです。
2. ZIPを展開し、index.html、style.css、app.js、manifest.webmanifest、sw.js、icon.png、icon512.png、.nojekyll をリポジトリのルートにアップロード。
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
4. Pagesの表示URLをSafariで開き、共有 → ホーム画面に追加。
5. サイトの設定 → バックアップから復元 → 別途受け取った個人用引き継ぎJSONを端末から選択。
6. 在庫・期限・成分、最新勤務・アラームは確認して更新。データ書き出しは毎週行う。

**個人用引き継ぎJSON・過去のMD・書き出したバックアップをリポジトリにアップロードしないでください。** GitHub Pagesの無料リポジトリは公開です。アプリの記録は localStorage に保存されます。外部送信、API、アカウント認証、サーバーデータベース、広告、課金処理はありません。Safariの設定やOSにより保存が消失する場合があります。iCloudやアラームとのリアルタイム同期はありません。音は画面表示中に利用できる設計で、ロック中やバックグラウンドでの動作は保証しません。初回読み込み後のオフライン利用にはHTTPSとサービスワーカー対応が必要です。GitHub Freeの利用条件や無料提供の継続はサービス提供者の方針によります。有料プランへの変更は不要です。
