# line-schedule-calendar-bot

LINEで転送された複数のスケジュールメッセージ（スクールの連絡文など）を自動で集約し、Gemini APIを用いて指定フォーマットのマークダウン形式月別カレンダー（表）に変換して返信するLINE Botシステムです。

Google Apps Script (GAS) と Google スプレッドシートを組み合わせることで、**完全無料（サーバーレス・従量課金なし）**で最大2名（ご夫婦など）の環境で安定して動作します。

---

## 🛠 システム概要・アーキテクチャ

LINEの仕様上、複数メッセージを「一括転送」すると、システムには1通ずつバラバラに、ほぼ同時に届きます。これを正しく1つのカレンダーに統合するため、以下のバッファ（一時保存）機構を採用しています。

```mermaid
flowchart TD
    subgraph phase1["1. 受信・バッファリング"]
        LINE_IN["LINE<br/>（複数メッセージを転送）"] -->|"ほぼ同時に連続リクエスト"| GAS_WH["GAS（Webhook受信）"]
        GAS_WH -->|"末尾にテキストを即時追記"| SHEET["Google スプレッドシート<br/>（一時保存）"]
    end

    subgraph phase2["2. 集約・カレンダー生成・返信"]
        SHEET -->|"最終受信から<br/>約30秒〜1分後に発火"| GAS_TR["GAS（時限トリガー実行）"]
        GAS_TR -->|"① 全テキスト抽出・結合<br/>② プロンプト付与して送信"| GEMINI["Gemini API<br/>（Google AI Studio）<br/>動的モデル解決・<br/>自動フォールバック"]
        GEMINI -->|"構造化JSONを返却"| GAS_BUILD["GAS<br/>（Flex Message生成）<br/>③ 月別Bubbleを動的生成<br/>④ バッファをクリア"]
        GAS_BUILD -->|"月ごとのFlex Messageを<br/>縦並びで送信"| LINE_OUT["LINE<br/>（グループチャットへ返信）"]
    end
```

---

## ⚙ 動作要件・制限枠のクリア（完全無料）

- **LINE Messaging API**: プッシュメッセージ（Push Message）を使用するため、LINE公式アカウントの無料メッセージ通数枠（月200通）を消費します。少人数（個人・夫婦など）のスケジュール管理であれば、月200通で十分に賄うことができます。
- **Google Apps Script (GAS) / スプレッドシート**: トリガー実行時間およびデータ保存は無料枠の範囲内（1%未満の消費）。
- **Gemini API (Google AI Studio)**: `models.list` APIから動的に選定された Flash系モデル（`gemini-2.5-flash`, `gemini-2.5-flash-lite` など）の無料枠を利用。新モデル登場時もコード変更なしで自動追従します。

---

## 📂 リポジトリ構成
- [src/Code.js](src/Code.js) : GASメインプログラム（Webhook・トリガー処理・Flex Message生成）
- [src/gemini.js](src/gemini.js) : Gemini API連携・動的モデル選定・フォールバック・プロンプト管理
- [test/gemini.test.js](test/gemini.test.js) : 動的モデル選定・API呼び出し・フォールバックの単体テスト
- [test/Code.test.js](test/Code.test.js) : 日付解析・年補正・Flex Message構築等の単体テスト
- [.claspignore](.claspignore) : GASデプロイ時の除外設定ファイル
- [docs/setup_guide.md](docs/setup_guide.md) : 環境構築マニュアル（LINE/AI Studio/GAS連携設定）
- [docs/cicd_setup.md](docs/cicd_setup.md) : CI/CD環境構築マニュアル（claspとGitHub Actionsによる自動デプロイ設定）

---

## 🚀 導入手順（セットアップフロー）

詳細な手順は [docs/setup_guide.md](docs/setup_guide.md) に記載されています。大まかな流れは以下の通りです。

### 1. Google AI Studio での準備
1. Google AI Studio (https://aistudio.google.com/) にログイン。
2. **APIキー（API KEY）** を作成し、安全に手元に控える。

### 2. LINE Developers での準備
1. LINE Developers (https://developers.line.biz/) にログイン。
2. プロバイダーおよび「Messaging API」のチャネルを作成.
3. **チャネルアクセストークン（長期）** を発行。
4. **チャネルシークレット** を確認。
5. LINE公式アカウントの設定画面から「グループ・複数人チャットへの参加を許可」を**有効**にする。

### 3. Google スプレッドシート & GAS の設定
1. 新規スプレッドシートを作成し、シート名を buffer に変更。
2. メニューの「拡張機能」＞「Apps Script」を開く。
3. src/ 配下のコードを配置。
4. スクリプトプロパティ（環境変数）に以下を設定：
   - `LINE_CHANNEL_ACCESS_TOKEN`（必須）: LINEチャネルアクセストークン
   - `GEMINI_API_KEY`（必須）: Google AI Studio の APIキー
   - `GEMINI_MODEL`（任意）: 特定のモデルを最優先指定したい場合のみ設定（未設定時は動的選定モデルを自動利用）
5. GASを「ウェブアプリ」としてデプロイし、発行された Webhook URL をコピー。

### 4. 連携の仕上げ
1. LINE Developers の「Webhook URL」にGASのURLを貼り付け、「検証」が成功することを確認。
2. 「Webhookの利用」を**オン**にする。
3. 対象のLINE公式アカウント（Bot）を、夫婦2人が入っているLINEグループに招待する。

---

## 🔁 動的モデル解決・エラーハンドリング・耐障害性

Gemini API の安定稼働のため、以下の多層防御および動的モデル追従を実装しています。

1. **特性分散型の動的モデル解決 (`getAvailableGeminiModels`)**:
   - `models.list` APIから利用可能なモデル一覧を動的に取得。
   - `generateContent` をサポートし、特殊用途（画像生成、TTS、音声など）を除外した Flash 系モデルから、「①最新の標準モデル（最先端の精度）」「②最新の軽量Liteモデル（別系統で過負荷に強い）」「③最も成熟した安定モデル（インフラが確立）」を自動選定して候補リスト（上位最大3件）を編成。
   - モデル名は一切ハードコードされておらず、新モデル登場時や旧モデル廃止時も自動追従。同一クラスタの最新モデル過負荷時にも、別系統（Liteや成熟版）へ自動フォールバックして耐障害性を最大化。
2. **指数バックオフリトライ & 自動フォールバック**:
   - 一時的エラー（503: 高負荷等）発生時は最大3回リトライ（待機: 1.5秒 → 3秒 → 6秒）。
   - 404エラーまたはリトライ上限超過時は、次候補モデルへ自動フォールバック。
3. **サーキットブレーカー**:
   - レートリミット（429）や不正リクエスト（400）検知時は即座にエラーをスローし、無駄なフォールバック試行による遅延・タイムアウトを防止。

---

## 🧪 単体テストの実行

Node.js 22 以降が必要です（推奨は 24。`.nvmrc` は `24`、CI は Node.js 24）。Jest を用いて GAS の各機能やモック連携の単体テストをローカルで実行できます。

```bash
npm install
npm test
```

---

## 📝 コアロジック＆システムプロンプト

GASに組み込むシステムプロンプトの原本です。Geminiへの指示として固定で埋め込みます。  
実行時にGASのシステム日付（現在年・月）が動的に挿入されます。

```text
# 依頼：スケジュールを解析し、指定のJSONフォーマットで出力してください

以下の【スケジュール】から日付ごとの予定を月別に抽出し、指定の【JSONフォーマット】のみを出力してください。
マークダウンのコードブロック（```json ... ```）などの装飾は一切不要です。純粋なJSON文字列のみを返してください。

---

### ⚠️ 年の補完ルール（重要）
現在の日付（GASシステム日時）: YYYY年M月  ← 実行時に動的挿入
スケジュールメッセージに西暦年が明記されていない場合は、以下のルールで年を補完してください：
- 言及されている月 >= 現在の月 → 現在年として扱う
- 言及されている月 <  現在の月 → 翌年として扱う（翌年の予定）
絶対に過去の年（例: 2020年）を使用しないでください。

---

### 📅 抽出・判定ルール
1. スケジュール内に含まれる全ての月を判定し、"months" 配列に追加してください。
2. メイン対象月（案内がメインとして扱っている月）は "is_main": true を設定してください。**メイン対象月を必ず配列の先頭に置いてください。**
3. 【is_main: true の月】メイン対象月内の全ての日付について、レッスン（通常・コンクール等含む）の記載がある日は status を "🟣"、記載がない（休み）日は "❌" と判定してください。全日付を漏れなく列挙すること。
4. 【is_main: false の月】明示的なレッスン記載がある日は "🟣"、特殊予定（後述）がある日は "⚠️" のみ追加してください。❌は付けない。スケジュールに記載のない日はリストに含めないでください。
5. 「コンクールクラス」も通常レッスンと同じ扱いとし、status は "🟣" に統一してください。
6. 「時間変更」「特別クラス（コンテンポラリーなど）」「合宿」などの特殊な予定がある日は、status を "⚠️" とし、優先度を最優先にしてください（🟣や❌を上書きする）。その詳細（時間・内容・場所等）を "note" に記載してください。
7. 通常レッスン・休みの日の "note" は空文字（""）にしてください。

### 【JSONフォーマット】
{
  "months": [
    {
      "target_month": "YYYY-MM",
      "is_main": true,
      "events": [
        { "date": "YYYY-MM-DD", "status": "🟣", "note": "" },
        { "date": "YYYY-MM-DD", "status": "❌", "note": "" },
        { "date": "YYYY-MM-DD", "status": "⚠️", "note": "14:00〜 時間変更" }
      ]
    }
  ]
}
```

> Geminiの返答はGAS側で解析され、月ごとの独立した **Flex Message (Bubble)** としてLINEに縦並びで送信されます（複数月がある場合でも横スクロールではなく、上から下へ月順に投稿されます）。

### 🗓 年の自動補完・修正（二重保護）

元のスケジュールメッセージに西暦年が含まれない場合（例：「7月スケジュール」のみ）、以下の2段階で年を正しく補完します。

| レイヤー | 内容 |
|---|---|
| **プロンプト指示** | GASシステム日付を元に年補完ルールをAIへ明示（1次防御） |
| **`correctYears_()` による強制修正** | Gemini出力のJSONをパース後、GASシステム日付で年を強制上書き（2次防御） |

補完ロジック：
- 言及月 ≥ 現在月 → **現在年**（例: 6月時点で「7月」→ 2026年7月）
- 言及月 < 現在月 → **翌年**（例: 6月時点で「3月」→ 2027年3月）

> カレンダーの曜日レイアウトは `buildMonthBubble()` がGASの `new Date(year, month-1, 1)` から独自計算するため、年を修正すれば曜日も正しく反映されます。

---

## 🔄 CI/CD (自動デプロイ) の導入

本リポジトリは GitHub Actions と `@google/clasp` を用いた自動デプロイ環境に対応しています。
`main` ブランチへのプッシュまたはプルリクエストのマージ時に、GAS プロジェクトへ自動で最新コードが反映されます。

詳細な導入・設定手順については、**[GAS CI/CD 環境 構築ガイド](docs/cicd_setup.md)** を参照してください。

---

## 🔒 セキュリティ運用（Dependabot alerts の自動 Issue 化）

[.github/workflows/dependabot-alerts-to-issues.yml](.github/workflows/dependabot-alerts-to-issues.yml) により、1 時間ごと（毎時 31 分、または手動実行 `workflow_dispatch`）にオープン中の Dependabot alerts を取得し、パッケージ単位で GitHub Issue（ラベル: `security`, `dependabot`）を自動作成・更新します。対象パッケージのアラートがすべて解消されると該当 Issue を自動的にクローズします。

### 必要な GitHub Secrets
リポジトリの Settings > Secrets and variables > Actions に以下を登録してください。

| Secret名 | 内容 |
| :--- | :--- |
| `DEPENDABOT_ALERTS_TOKEN` | `Dependabot alerts: Read-only` 権限を付与した Fine-grained Personal Access Token |

### 依存パッケージの `overrides` 運用方針
- `package.json` の `overrides`（`glob`: `^15.0.14` / `minimatch`: `^11.0.33`）は、`jest`・`@google/clasp` の推移的 devDependencies に残る脆弱性（CVE-2026-162274, CVE-2026-162277, CVE-2026-162270, CVE-2026-162268, CVE-2026-162207 等）を解消するため設定しています。
- 上流の `jest` / `@google/clasp` が該当パッチ済みバージョン以上へ追従したタイミングで、`overrides` は順次解除します。
- `zod`（CVE-2023-54404）は `@google/clasp@3.4.1` が v3（`^3.25.76`）を必須とし v4 への強制変更は破壊的となるため（未使用の MCP サブコマンド経由・Dependabot `auto_dismissed` 済み）、上流対応待ちとします。
