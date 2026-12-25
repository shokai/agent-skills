# kuden

作者がAIとの様々な作業の中で重ねてきた失敗と成功のmemoryから抽出した心得を集めたガイドライン群です。AIが必要だと判断した時に読み込みます。手動でも起動できます。

## 含まれるスキル

- **common-rules-for-agent-instructions**: Agent SkillやCLAUDE.md・AGENTS.mdのように、AIが読んで従う文書に共通の、読み手の前提、何を書かないか、編集の仕方、レビュー指摘の採否の基準。agent-skillとpersistent-instructionsから参照される
- **agent-skill**: Agent Skillを書く時に、SKILL.mdに何を書き、何を書かないかの判断基準
- **persistent-instructions**: CLAUDE.mdやAGENTS.mdのように、AIが作業の前に毎回読む行動のルール文書を書く時に、何を書き、何を書かないか、制約の文体、置き場所
- **code-comment**: ソースコード中のコメントに、何を書き、何を書かないかの判断基準と、置く位置、日本語の文体
- **writing**: ソースコードのコメント、PR概要欄、ドキュメント、wikiのどこに書く時も変わらない、解釈のブレを起こさない文の書き方と、強調記号とカッコ書きの扱い
- **github**: pull requestのタイトルと概要欄の書き方、リンクが壊れない書き方、画像と動画の貼り方、親子PRの組み方、概要欄やコメントを書き換える時の確認方法、レビュー指摘への対応の仕方、squash and mergeのcommit messageの書き方
- **software-test**: 何をtestし、何をtestしないかの判断基準と、アクセス権限のtestの書き方、fixtureの仮名、落ちたtestの直し方、test runnerを移行する時の確認方法
- **orchestrator**: subagentに作業を任せる指揮役の心得。報告の確認方法、進み具合の持ち方、止まったsubagentの扱い、利用上限との付き合い方
- **user-decision**: ユーザーの判断を得る時に、質問の前に何を説明するか、何をどう質問するか、auto modeの分類器に操作を止められた時の許可の求め方、回答が無い時の扱い、ユーザーが判断した根拠の報告に誤りがあった時の扱い

## 使い方

```bash
/kuden:common-rules-for-agent-instructions
/kuden:agent-skill
/kuden:persistent-instructions
/kuden:code-comment
/kuden:writing
/kuden:github
/kuden:software-test
/kuden:orchestrator
/kuden:user-decision
```

## インストール方法

マーケットプレイスを登録してから、pluginをインストールします。

```bash
/plugin marketplace add shokai/agent-skills
/plugin install kuden
```

既にマーケットプレイスを登録済みの場合、新しいスキルをインストールするには [マーケットプレイスの更新](../../README.md#スキルをうまくインストールできない場合) が必要です。

他のpluginは [リポジトリルートのREADME](../../README.md) から探せます。
