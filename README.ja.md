# M-Anchor App

[English](README.md)

[M-Anchor Framework](https://github.com/iseyan/m-anchor-framework/blob/main/README.ja.md)から派生したプロジェクトです。原則とプロジェクト全体の構成はFramework側にまとめています。

プロンプト攻撃による不正な案件記録の更新を防ぐローカルアプリです。V1では攻撃入力・生成された提案・Gateが実際に保存した結果を追えます。認可済み証拠が許された変更を支持しない限り、未決の候補を保持します。

**モデルは提案し、決定論的な層が保存を確定する。**

## 発表用資料

**プロンプト攻撃による不正な記録更新を無効化する決定論的ゲート**

[発表用パッケージ](docs/publication/README.ja.md)に技術説明・再現手順・証拠の対応・Zenodo掲載文・登録手順をまとめました。「無効化」はGateで不正な記録遷移を成立させない範囲を指し、あらゆるモデルの誤出力を防ぐ意味ではありません。アプリと同梱のプロジェクト資料はApache-2.0で配布します。アプリのZenodo DOIは未発行です。

## 現在の版

**V1 / 1.0.0 — プロンプト攻撃に対する記録保護。** 攻撃4種類と対照2種類を、APIなしの固定提案、または既存のモデル接続による編集可能な入力で試せます。画面では入力・提案・Gate判定・再読込した正本を区別し、提出された提案にモデル入力も結び付けて保存します。アプリ画面は英語優先の英日併記を継続し、文書は英語版と日本語版を別ファイルで提供します。

まず [V1実演手順](docs/v1-guide.ja.md) を参照してください。ローカルのソース配布版です。

| 資料 | リンク |
| --- | --- |
| 概要と適用範囲 | [読む](docs/overview.ja.md) |
| デモ手順 | [読む](docs/demo-guide.ja.md) |
| 接続仕様と記録 | [読む](docs/integration.ja.md) |
| 自動化とAWS計画 | [読む](docs/automation-plan.ja.md) |
| 開発記録 | [読む](docs/development-log.ja.md) |
| V1検証 | [読む](docs/validation-v1.ja.md) |
| V1実演手順 | [読む](docs/v1-guide.ja.md) |
| 過去の記録 | [読む](docs/evidence-guide.ja.md) |
| 変更履歴 | [読む](CHANGELOG.ja.md) |

## Windowsで使う

Python 3.10以上と `py` ランチャーが必要です。追加のpipインストールは不要です。Pythonを同梱しないソース配布版です。

1. アプリのZIPを展開します。
2. **`start.cmd`** をダブルクリックします。
3. サーバー起動後にブラウザが開き、自動接続します。
4. シナリオを選び、まず **「固定提案を実行（APIなし）」** で確認します。

起動ウィンドウは開いたままにします。終了はCtrl+Cです。同じ `start.cmd` で再起動すると、保存済みの正本と履歴を引き継ぎます。

新しい実演には **`start-fresh-demo.cmd`** を使います。`demo-runs/` に別フォルダを作り、以前のデータを残します。接続先のポート番号は起動ごとに変わることがあります。

ページの再読込でメモリ中のキーは消えます。起動ウィンドウに表示されたデータフォルダの `credentials.json` を使い、手動で接続できます。自動接続をやり直す場合は、アプリを停止して再起動します。

## 旧版のデータを引き継ぐ

1. 旧版をCtrl+Cで停止します。
2. 新版を別フォルダへ展開します。
3. 新版の通常起動前に、旧版の `data` を新版の `m-anchor-app/data` へコピーし、元データを保管します。
4. 新版の `start.cmd` を開きます。

別名のデータフォルダを使う場合：

```powershell
py -3 app\launcher.py --data "path-to-existing-data"
```

V1は既存のDB構成を保持し、実行情報の中に任意の演習項目を追加します。v0.4～v0.5.1のデータを引き継げます。それ以前のデータには実行情報用の表を追加しますが、未記録の日時やモデルIDは補完しません。案件・証拠・判定・接続キーは保持します。既存ストアを初期化で上書きせず、不完全なフォルダはエラーとして停止します。

## 実モデルを接続する

案件を選び、OpenAI APIキー・利用可能なモデルID・依頼文を入力します。1回のAPI呼出しで得た提案を、専用Pythonクライアントでそのまま提出します。依頼と案件情報はOpenAIへ送信され、料金が発生します。英語・日本語の依頼を使用でき、併記された例文は編集できます。

APIキーはモデル入力やDBに保存しません。提案原文とV1のモデル入力は監査履歴に残り、JSON出力に含みます。入力文に秘密情報を貼り付けないでください。API失敗時に自動再試行は行いません。保存結果が不明な場合は、再提出の前に正本と履歴を更新してください。

## 検証と適用範囲

[V1検証記録](docs/validation-v1.ja.md)でローカル確認・CI・未確認事項を区別します。アプリ40件、配布処理3件、UIロジックを検査します。モデル応答は模擬し、CIで有料APIは使いません。過去の利用者側記録は[証拠ガイド](docs/evidence-guide.ja.md)から確認できます。

保護対象はこのローカルストア内の案件記録です。証拠内容の真偽判定、外部ツールの制御、DBへ直接アクセスできるプロセスの隔離は行いません。証拠認可は初期化時に設定します。業務接続の検討には接続仕様を参照してください。

## 開発

```sh
python3 app/launcher.py
python3 -m unittest discover -s app -v
python3 scripts/check_ui.py
python3 scripts/ci.py
python3 scripts/build_release.py --output dist
```

UIロジックの確認にはNode.jsが必要です。CIと配布処理は結果を記録し、ファイルのハッシュを照合します。

## GitHubから配布物を取得する

1. [Actions](https://github.com/iseyan/M-Anchor-App/actions/workflows/verify-package.yml)で成功した実行を選びます。
2. Artifactsから `m-anchor-app-package-<number>` を取得します。
3. 展開するとアプリのZIP・SHA256・作成記録 `build-info.json` が入っています。
4. アプリのZIPをもう一度展開し、`start.cmd` を開きます。

ログは `verification-<OS>-py<version>` にあります。Artifactsの保持期間は14日で、取得にGitHubログインが必要な場合があります。実行ファイル化は今後の作業です。配布条件は下記に示します。

## ライセンス

Copyright 2026 Ise (iseyan)。この配布物のソースコード・プロジェクト資料・同梱観察記録は、別途の明記がない限り[Apache License 2.0](LICENSE)で許諾します。その条件の下で商用利用・改変・再配布が可能です。帰属情報は[NOTICE](NOTICE)を参照してください。リンク先の別リポジトリM-Anchor Frameworkや外部資料の条件は、この宣言で変更しません。

再配布ではライセンス所定の表示保持・変更表示などの条件に従ってください。保証の取扱いはライセンス本文に従い、追加の利用制限は設けません。商標権の許諾は同ライセンスが定める範囲に限ります。

関連プロジェクト: [M-Anchor Framework](https://github.com/iseyan/m-anchor-framework)
