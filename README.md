# Favoripa iOS アプリ

Capacitor で https://favoripa.jp をそのまま開く iOS アプリ（バンドルID `com.favtokyo.favoripa`）。

- アプリから開くと、ユーザーエージェントの最後に `FavoripaApp/1.0` が付く。
- iPhone だけ・縦向きだけ・ダーク表示。暗号化は使わない（`ITSAppUsesNonExemptEncryption = NO`）。
- 決済の 3D セキュアなど、ほかの場所へのページもアプリの中で開く（`allowNavigation: ["*"]`）。

## ビルドとアップロード（Mac なし）

GitHub の Actions →「iOSビルドしてApp Store Connectへ」→ Run workflow。
macOS のランナーでアーカイブし、署名は App Store Connect の API キーで自動、そのまま App Store Connect にアップロードする。
ビルド番号は実行の回数（`github.run_number`）、バージョンは `MARKETING_VERSION`（1.0）。

リポジトリに入れておく設定（Settings → Secrets and variables → Actions）:

| 種類 | 名前 | 中身 |
|---|---|---|
| Secret | `ASC_KEY_ID` | API キーのキー ID |
| Secret | `ASC_ISSUER_ID` | 発行者 ID |
| Secret | `ASC_KEY_P8` | ダウンロードした `AuthKey_XXXX.p8` の中身をそのまま |
| Variable | `APPLE_TEAM_ID` | Apple のチーム ID |

API キーは App Store Connect の「ユーザとアクセス」→「統合」→「App Store Connect API」→「チームキー」で、アクセスを「Admin」で作る（署名の証明書を自動で作るため）。

## 中身を変えるとき

```bash
npm install
npx cap sync ios   # capacitor.config.json を変えたら（Node 24 以上）
```
