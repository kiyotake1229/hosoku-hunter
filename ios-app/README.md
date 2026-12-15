# 法則ハンター iOSアプリ（Capacitor 7）

1つ上のフォルダの Web アプリ本体（`../index.html`）を、そのまま iOS アプリに同梱するためのプロジェクト。

- **ビルド・App Store 申請の手順（岩崎さん向け）** → [岩崎さんへの引き渡し手順.md](岩崎さんへの引き渡し手順.md)
- 開発の記録 → [../docs/20261026_NEW_0005_IOS_iOSアプリ化.md](../docs/20261026_NEW_0005_IOS_iOSアプリ化.md)（ネイティブ連携の中身は #0004）

| 項目 | 内容 |
|------|------|
| Bundle ID / 表示名 | `work.ltv.hosoku` / ホーム画面も「法則ハンター」（`Info.plist`） |
| 対応 | iPhone・縦向きのみ（iOS 14 以上） |
| プラグイン | App / Haptics / LocalNotifications / Preferences / StatusBar（すべて 7 系） |
| ビルド確認 | GitHub Actions（`../.github/workflows/ios-build.yml`）。手元の Mac には Xcode が無い |

## よく使うコマンド（このフォルダで実行）

```bash
export LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8   # 日本語のパスで CocoaPods が止まらないように
npm install        # 最初に1回（node_modules は Dropbox が重くなるので消してある）
npm run sync       # ../index.html の変更を iOS 側へ反映（www/ へコピー → cap sync → pod install）
npm run open       # Xcode で開く（ios/App/App.xcworkspace。要 Xcode）
npm run icons      # assets/ の画像からアイコンと起動画面を作り直す（最後に起動画面の画像を 2048px に縮める。docs #0007）
```

- `www/` と `ios/App/App/public/` は `npm run sync` が作るコピー。直接は編集しない（`.gitignore` 対象）
- `screenshots/` は App Store 用のスクリーンショット（6.7 / 6.5 / 5.5 インチ × 6枚。中身は `screenshots/README.md`）
- `assets/icon.png`（1024px）と `assets/splash.png` / `splash-dark.png`（起動画面の元・2732px。角を丸めたアイコンを地の色の真ん中に置いたもの）は、`../tools/make-images.py icons` が `../icon.svg` から作る。アプリに入れる起動画面の画像は、`npm run icons` が最後に 2048px に縮める（`npx @capacitor/assets generate` を直接実行しない。docs #0007）
- 使い終わったら `rm -rf node_modules ios/App/Pods` で消す（どちらも `npm install` / `npm run sync` で戻る）
