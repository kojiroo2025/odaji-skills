# 一人社長とAI従業員：実践編のスキルファイル

ニュースレター「一人社長とAI従業員」（合同会社ODAJI）の実践編で、読者の方にお配りしているスキルファイルの保存場所です。スキルファイルは、1つの担当業務について、手順・参照する資料・任せる範囲・確認の方法を書いたファイルです。オフィス開設キット（https://github.com/kojiroo2025/odaji-office-kit ）で作った AIオフィスに入れて、Claude Code と一緒に使います。

## お配りしているスキル

| 号 | スキル | ダウンロード |
|---|---|---|
| 第14号（実践編 第2回） | 提案書・企画書作成スキル（proposal-writing）と、Word を作る・検査するプログラム | https://github.com/kojiroo2025/odaji-skills/releases/tag/ai014 |
| 第15号（実践編 第3回） | 商談の事前準備スキル（meeting-prep）と、相手の記録の見本・質問集 | https://github.com/kojiroo2025/odaji-skills/releases/tag/ai015 |
| 第16号（実践編 第4回） | 議事録の作成スキル | https://github.com/kojiroo2025/odaji-skills/releases/tag/ai016 |
| 号外6 | 文字起こしのスキルと議事録作成スキルの第2版 | https://github.com/kojiroo2025/odaji-skills/releases/tag/aiex6 |
| 第17号（実践編 第5回） | 調査のスキル（research）と、ファクトチェックのスキル（fact-check）の第2バージョン・補足の照合のプログラム | https://github.com/kojiroo2025/odaji-skills/releases/tag/ai017 |

## ダウンロードと使い方

1. 上の表のダウンロードのページを開き、「Assets」の下にある ZIP のファイル名をクリックしてダウンロードします。
2. エクスプローラーで「ダウンロード」フォルダを開き、ダウンロードした ZIP を右クリックして、「すべて展開」を選択します。
3. 展開してできたフォルダを開き、中にあるフォルダ（第14号は `.claude`・`Programs`・`Shared_Assets`、第15号は `.claude`・`Clients`・`Shared_Assets`、第17号は `.claude`・`Programs`）を、AIオフィスのフォルダ（`CLAUDE.md` があるフォルダ）にコピーします。同じ名前のファイルがあると表示されたら、「ファイルをスキップする」を選択し、Claude Code に「同じ名前のファイルがあります。どうすればよいですか」と聞いてください。
4. 展開したフォルダにある説明書（「はじめにお読みください」）を開き、そのあとの手順に進みます。

## ご注意

- お配りしているスキルは、どの会社でも使えるように汎用的に作っています。使いながら、Claude Code と対話して、自社のやり方に合わせて修正してください。
- 第14号の同梱のプログラムは、Word の作成と検査だけを行い、外部と通信しません。
- 第15号は文章だけのファイルで、パソコンの上で動くプログラムは入っていません。
- 第17号の同梱のプログラム（`Programs\fact-check\hosoku_check.py`）は、ファクトチェックの補足の数え方を確認するだけで、外部と通信しません。Python の標準ライブラリだけを使います。何をして何をしないかは、同じフォルダの `README.md` に書いてあります。
- 壁打ちのときに、相手から秘密保持の約束のもとで受け取った資料や、相手の担当者の個人的な情報は、Claude Code に入力したり、アップロードしたりしないでください。

合同会社ODAJI　https://odaji.jp
