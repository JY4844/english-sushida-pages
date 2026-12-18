# 🍣 英単語 寿司打（スペル版）

回転寿司のレーンに流れる **日本語の意味と品詞ヒント** を見て、英単語のスペルをタイピングし、タイムを競うWebゲームです。  
**スペル非表示（暗記チャレンジ）** と **スペル表示（タイピング練習）** をいつでも切り替えられます。

## 主な機能

- **4コース × 計5,000語**（厳選品質コア 557語 ＋ CEFR拡張）
  - **基礎・日常**（厳選 148語 / 全 1,250語）
  - **大学受験用**（厳選 159語 / 全 1,250語）
  - **TOEIC**（厳選 122語 / 全 1,250語）
  - **難関・IT学術**（厳選 128語 / 全 1,250語）
- **4つのプレイモード**
  - **10皿タイムアタック**（パス・時間切れは +5秒ペナルティ）
  - **今日の10皿**（日付シード固定で全員同じ順の10皿を競争）
  - **60秒スコアアタック**
  - **リベンジ皿**（過去にミス・パスした苦手単語だけを集中攻略）
- **学習・操作サポート**
  - スペル表示／非表示の切替（記録は別管理）
  - 結果画面の復習リスト＆英語音声読み上げ（Web Speech API）
  - コース別ベスト記録・直近10回の推移グラフ・結果コピー
  - Web Audio効果音（ミュート切替対応）、スマホ入力・全角IME警告
- **コメント・フィードバック欄（giscus対応）**

## GitHub Pages 公開手順

1. このリポジトリの **Settings → Pages** を開く
2. **Source** を `Deploy from a branch`、**Branch** を `main` / `/ (root)` にして **Save**
3. 数分で `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

## giscus（公開コメント欄）を有効にする手順

1. リポジトリの **Settings → General → Features → Discussions** にチェックを入れる
2. [giscus.app/ja](https://giscus.app/ja) でリポジトリ名を入力し、発行された `data-repo` / `data-repo-id` / `data-category` / `data-category-id` を控える
3. `index.html` 内の `GISCUS_CONFIG` にその4つの値を貼り付けてコミットする

## データ出典・ライセンス

- **アプリ本体コード（HTML/CSS/JS）**: MIT License
- **英和辞書データ**: [EJDict-hand](https://github.com/kujirahand/EJDict)（Public Domain / CC0）
- **CEFR難易度データ**:
  - [CEFR-J Vocabulary Profile v1.5](https://github.com/openlanguageprofiles/olp-en-cefrj)（東京外国語大学 投野研究室 / 出典明記で商用・研究利用可）
  - [Octanove Vocabulary Profile C1/C2 v1.0](https://github.com/openlanguageprofiles/olp-en-cefrj)（CC BY-SA 4.0）
- **組み込み語彙データセット**: CC BY-SA 4.0（出典の継承条件に基づく）
