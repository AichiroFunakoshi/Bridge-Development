# iOS スタンドアロンアプリ セットアップガイド

このガイドでは、Bridge TranslatorをiOSネイティブアプリとしてビルド・実行する手順を説明します。

## 前提条件

### 必須環境
- **macOS** (Xcode実行に必須)
- **Xcode 14.0以降** (App Storeからインストール)
- **Node.js 16.x以降** & npm
- **CocoaPods** (iOS依存関係管理)

### 任意
- **Apple Developer Account** (実機テスト・App Store配布用)
  - 無料アカウント: 実機テスト可能（7日間の署名期限）
  - 有料アカウント ($99/年): App Store配布可能

---

## セットアップ手順

### 1. 依存関係のインストール

```bash
# リポジトリをクローン（既にクローン済みの場合はスキップ）
git clone https://github.com/AichiroFunakoshi/Bridge-Development.git
cd Bridge-Development

# Node.js 依存関係をインストール
npm install
```

### 2. CocoaPods のインストール（未インストールの場合）

```bash
# CocoaPods をインストール
sudo gem install cocoapods

# バージョン確認
pod --version
```

### 3. iOS プロジェクトの初期化

```bash
# Capacitor で iOS プロジェクトを追加
npm run install:ios

# または手動で
npx cap add ios
```

このコマンドにより、`ios/` ディレクトリにXcodeプロジェクトが生成されます。

### 4. iOS プロジェクトの同期

```bash
# Web アセットを iOS プロジェクトに同期
npm run sync:ios

# または手動で
npx cap sync ios
```

---

## ビルド & 実行

### シミュレータで実行

```bash
# Xcode を開く
npm run open:ios

# または手動で
npx cap open ios
```

Xcodeが開いたら：

1. 上部のターゲット選択で **任意のiOSシミュレータ**（例: iPhone 15 Pro）を選択
2. ▶️ ボタン（Command + R）でビルド & 実行
3. シミュレータが起動し、アプリが表示されます

### 実機で実行

1. iPhoneをMacにUSBケーブルで接続
2. Xcodeのターゲット選択で **接続したiPhone** を選択
3. Signing & Capabilities タブで：
   - **Team**: Apple Developer アカウントを選択
   - **Bundle Identifier**: 必要に応じて変更（例: `com.yourname.bridge`）
4. ▶️ ボタンでビルド & 実行

**初回実行時の注意**:
- iPhone側で「設定」→「一般」→「VPNとデバイス管理」→「開発元を信頼」の設定が必要

---

## トラブルシューティング

### Pod install エラー

```bash
cd ios/App
pod install --repo-update
cd ../..
npm run sync:ios
```

### ビルドエラー（Signing関連）

1. Xcodeで `ios/App/App.xcworkspace` を開く
2. プロジェクト設定 → **Signing & Capabilities**
3. **Automatically manage signing** にチェック
4. **Team** を選択（Apple IDでログイン必要）

### マイク権限のエラー

`Info.plist` に以下が含まれているか確認：

```xml
<key>NSMicrophoneUsageDescription</key>
<string>音声翻訳のためマイクアクセスが必要です</string>

<key>NSSpeechRecognitionUsageDescription</key>
<string>音声認識のため音声入力が必要です</string>
```

### Capacitor ファイルが見つからない

Web側のファイルを同期：

```bash
npm run sync:ios
```

---

## 開発ワークフロー

### Web コードを変更した場合

```bash
# 1. 変更を iOS に同期
npm run sync:ios

# 2. Xcode でリビルド（Command + R）
```

### Capacitor プラグインを追加した場合

```bash
# 1. プラグインをインストール
npm install @capacitor/[plugin-name]

# 2. iOS に同期
npm run sync:ios

# 3. CocoaPods を更新
cd ios/App
pod install
cd ../..

# 4. Xcode でリビルド
```

---

## App Store へのデプロイ

### 1. アーカイブの作成

1. Xcode で `Any iOS Device` を選択
2. メニューバー → **Product** → **Archive**
3. アーカイブが完成したら **Organizer** が開く

### 2. App Store Connect へアップロード

1. Organizer で作成したアーカイブを選択
2. **Distribute App** → **App Store Connect**
3. 指示に従ってアップロード

### 3. App Store Connect で設定

1. [App Store Connect](https://appstoreconnect.apple.com/) にログイン
2. アプリ情報、スクリーンショット、説明文などを設定
3. 審査に提出

---

## ディレクトリ構造

```text
Bridge-Development/
├── ios/                      # iOS ネイティブプロジェクト
│   └── App/
│       ├── App.xcodeproj
│       ├── App.xcworkspace   # ← これを Xcode で開く
│       ├── Podfile
│       └── App/
│           ├── Info.plist
│           └── public/       # Web アセット（自動生成）
├── package.json              # Node.js 依存関係
├── capacitor.config.json     # Capacitor 設定
├── index.html                # Web UI
├── app.js                    # アプリロジック
└── style.css                 # スタイル
```

---

## 便利なコマンド一覧

```bash
# iOS プロジェクトを追加（初回のみ）
npm run install:ios

# Web コードを iOS に同期
npm run sync:ios

# Xcode を開く
npm run open:ios

# ビルド & Xcode を開く（同期 + オープン）
npm run build:ios

# クリーンビルド
npm run clean
```

---

## 参考リンク

- [Capacitor 公式ドキュメント](https://capacitorjs.com/docs)
- [iOS 開発者ガイド](https://developer.apple.com/documentation/)
- [App Store 審査ガイドライン](https://developer.apple.com/app-store/review/guidelines/)

---

## サポート

問題が発生した場合は、[GitHub Issues](https://github.com/AichiroFunakoshi/Bridge-Development/issues) で報告してください。
