# Claude Code 入門編 - YouTube動画コンテンツパイプライン

本リポジトリは、YouTube動画の企画・構成案・台本制作のための「コンテンツパイプライン」の実行成果物を管理するリポジトリです。
テーマは**「Claude Code入門編」**です。

## 📊 パイプライン概要

```mermaid
graph TD
    U["ユーザー：URLを送る"] --> A["① NotebookLM\nソース投入"]
    A --> B["② YouTube コメント抽出\n（自動）"]
    B --> C["③ 視聴者インサイト分析\n（コメントのみ）"]
    A --> D["④ 動画の逆解析\n（動画台本のみ）"]
    C --> E["⑤ 構成案を一発生成"]
    D --> E
    E --> R["📝 全工程レポート\n＋ GitHubにPush"]
```

競合するYouTube動画のトランスクリプト（台本）をNotebookLMで逆解析し、かつ動画コメント欄のインサイト分析（心理障壁・葛藤・ニーズ）を独立したブランチで実施。最終的に双方のデータを合流させることで、高い視聴維持率とエンゲージメントを両立させる構成案を一発で自動生成しています。

## 📦 成果物ファイル一覧

*   [claude_code_intro_構成案.md](claude_code_intro_構成案.md)：タイトル案・サムネ案・感情曲線と仕掛けが設計された25分構成案の完全版。
*   [claude_code_intro_pipeline_report.md](claude_code_intro_pipeline_report.md)：ソース登録から分析、構成案生成までの詳細な全工程レポート。
*   [③_視聴者インサイト分析.md](③_視聴者インサイト分析.md)：視聴者コメントから抽出した心理クラスターと示唆。
*   [④_動画の逆解析.md](④_動画の逆解析.md)：参考動画の構成パターン・仕掛け・パクれる技法分析。
*   [comments_raw.md](comments_raw.md)：YouTube APIで取得したコメント生データ。
*   [fetch_comments.sh](fetch_comments.sh)：コメント抽出に使用したAPIスクリプト。

## 🔗 参考動画URL一覧

1.  [【神回！】『Claude Code』完全入門マニュアル！【初心者でも絶対に理解できる！ 】](https://youtu.be/DkClEbyXyq4) (パソコン博士TAIKI)
2.  [【Claude Code完全入門】初心者でもスグ使える基礎から応用までを徹底解説。この動画だけで全部理解できる](https://youtu.be/efUq1leYMus) (ソウタ AIの先生)
3.  [【超入門】初心者でもスグに使えるClaude Codeの基礎と神活用を徹底解説するで！](https://youtu.be/F6GHmnOuQZc) (キノコード)
4.  [【Claude Code超入門】超基本的なことをたった30分で学べます｜使い方からおすすめ設定、仕事の自動化まで全手順を解説](https://youtu.be/EpUWXT0Fcic) (にゃんたのAIチャンネル)
5.  [【2025年最新版】Claude Code完全入門｜Rewind・Planモード・Git・ultrathink・Agent Skill...よく使う重要機能を紹介してみた](https://youtu.be/_OiMAiaG1js) (AIハイボール)
