# Claude Code Agent Skills by shokai

- https://github.com/shokai/agent-skills

## インストール方法

### 1. マーケットプレイスを登録

```bash
/plugin marketplace add shokai/agent-skills
```

### 2. スキルをインストール

各pluginのREADMEに書かれたコマンドでインストールします。

### スキルをうまくインストールできない場合

既にマーケットプレイスを登録済みの場合、新しいスキルをインストールするにはマーケットプレイスの更新が必要です。

1. `/plugin` コマンドを実行
2. 「Update marketplace」を選択
3. 「Browse plugins」から新しいスキルをインストール

## 含まれるスキル

### オススメ

- [dependency-update](plugins/dependency-update/README.md) - dependabotやrenovateが作成した依存関係の更新pull requestを、リポジトリごとに決めた自動化段階までレビュー・修正・mergeする指揮。Claude Code on the webのroutineに登録して毎日動かす。1件の更新を手元でレビューする事もできる
- [security-news](plugins/security-news/README.md) - セキュリティニュースを巡回し、プロダクトが使っている物に関するニュースの影響評価レポートを作って通知する。Claude Code on the webのroutineに登録して毎日動かす。1件のニュースを手元で調べる事もできる
- [codex-consultation](plugins/codex-consultation/README.md) - Codex CLI（OpenAI）に、批判的思考の連鎖を使ったセカンドオピニオンを求める
- [subagent-consultation](plugins/subagent-consultation/README.md) - Agentツール（subagent）に、批判的思考の連鎖を使ったセカンドオピニオンを求める
- [conversation-context](plugins/conversation-context/README.md) - AIとの対話で決まったやる事、制約、やらない事とその理由をテキストとしてexportする。別セッションやレビューでimportできる
- [sanity-review](plugins/sanity-review/README.md) - PRのレビュー報告書を作成し、実装者の正気を疑う
- [codepatrol](plugins/codepatrol/README.md) - リポジトリを領域ごとに巡回するセキュリティ調査ツール。発見した脆弱性をトリアージし、自動修正と自動mergeも行う
- [software-factory-mode](plugins/software-factory-mode/README.md) - セッションをSoftware Factory Modeに切り替え、極めて正確な実装を行う。基本フローの2026akiと、branchの作成からready for reviewへの切り替えまでを指示を待たずに進める2026hashiの2つのmodeがある
- [kuden](plugins/kuden/README.md) - 作者がAIとの様々な作業の中で重ねてきた失敗と成功のmemoryから抽出した心得を集めたガイドライン群
- [skill-usability-test](plugins/skill-usability-test/README.md) - Agent SkillやCLAUDE.md等のルール文書のusability test。文書を実際に使うtierのmodelのsubagentにゴールを与えて観察し、文書の記述を根拠に完遂できたかを確かめる
- [remote-claude-session](plugins/remote-claude-session/README.md) - Claude Codeのremote sessionをtmux内に新しく起動し、URLを返す。remote controlで繋いだsessionに頼めば、スマホからでも別のディレクトリの新しいsessionを作れる

### その他

- [unconventional-simplification](plugins/unconventional-simplification/README.md) - 定石外発想で実装をシンプルにする

### deprecated

- [library-update-review](plugins/library-update-review/README.md) - dependabotやrenovateが作成する、ライブラリ更新pull requestのレビューを支援する。dependency-updateに置き換えた
