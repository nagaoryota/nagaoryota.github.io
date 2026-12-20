# nagaoryota.github.io

Android アプリとサイトを結びつける Digital Asset Links（`/.well-known/assetlinks.json`）を置くためだけのリポジトリです。

- `com.forevertail.nadishodhana` … ナディーショーダナ（https://nagaoryota.github.io/nadi-shodhana/）

`sha256_cert_fingerprints` には **アップロード鍵** と **Play アプリ署名鍵**（Play Console → テストとリリース → 設定 → アプリの完全性）の両方を入れること。片方でも欠けると、アプリの上部に URL バーが表示される。

`.nojekyll` は必須（Jekyll はドットで始まるフォルダを公開しないため）。
