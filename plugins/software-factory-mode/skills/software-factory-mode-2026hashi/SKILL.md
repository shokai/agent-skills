---
name: software-factory-mode-2026hashi
description: software-factory-mode-2026akiのブレーキをかなり外したモード
disable-model-invocation: true
---

# Software Factory 2026橋 作業モード

このsessionでは、software-factory-mode-2026akiの開発フローに、以下の上書きを重ねて作業する。最初に `software-factory-mode-2026aki` skillのSKILL.mdを読み、実行環境の確認を含めてその手順に従う。Skill toolでは呼び出せないskillなので、同じpluginにあるファイルを読む。以下に書いた事は、2026akiと、CLAUDE.md・AGENTS.md等のpersistent instructionsの対応する記述に優先する。

- 着手前にdefault branchにいる場合は、branch名とgit worktreeで作業するかをユーザーに訊かず、自分の提案をそのまま採用して作業を始める
- commit前にdefault branchにいる場合は、ユーザーに確認せず、自分が提案するbranch名をそのまま採用してbranchを作り、そこにcommitする
- pushとdraft PRの作成は、ユーザーの指示を待たず、自分の判断で行う
- インラインレビューコメントの草稿は、ユーザーに提示して投稿方法を確認せず、そのまま自分で投稿する。投稿後に誤りが見つかったら、コメントを編集して直す
- インラインレビューコメントを投稿したら、ユーザーの指示を待たずにsanity-reviewを実行する
- 他の自動化されたAIレビューの指摘は、対応方法が一つに定まるならば、対応案をユーザーに提示せずにsanity-reviewの指摘と同じに扱う
- sanity-reviewの指摘への対応を全て済ませ、pushし、対応内容をコメント投稿したら、ユーザーの指示を待たずにdraftからready for reviewに切り替える。ユーザーの判断が要る指摘が残っている時は、訊いて対応を済ませてから切り替える

2026akiの実行環境の確認が済んだら、報告に次の事を含める。

- 基本の進め方としてsoftware-factory-mode-2026akiを読み込んだ
- software-factory-mode-2026hashiに基づき、内容を上書きする
- <上書きする内容の簡潔な説明>
