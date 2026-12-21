# Humor Skills

ユーモアや風刺を目的としたスキルを収録します。記事や論文など、事実を正確に伝える文章の執筆・校正には使いません。

[ai-odorokiya](skills/ai-odorokiya/SKILL.md) は、日常の出来事を画期的な新技術のように紹介する日本語の風刺投稿を作ります。大げさな宣伝と、実際にしていることの落差を楽しむ啓蒙・煽動型と、技術の意味を理解するにつれて語り手が発狂する理解・発狂型を選べます。

## 使い方

[スキルのフォルダ](skills/ai-odorokiya/)を丸ごと取得し、利用環境の手順に従って導入します。スキルを直接読み込めない環境では、SKILL.md を指示文として渡し、[技法](skills/ai-odorokiya/references/patterns.md)と[生成例](skills/ai-odorokiya/references/examples.md)を参照できるようにします。プロジェクト固有の編集方針を優先してください。

> ai-odorokiya で「自動販売機」を短文、誇張度4で紹介してください。

商品を補充する手間まで新機能として称賛するような投稿が返ります。[試作した投稿と評価](evaluations/ai-odorokiya/results.md)で仕上がりを確認できます。

題材だけでも使えます。以下の三つのパラメータを独立して指定できます。

| パラメータ | 選択肢 | 既定値 |
| --- | --- | --- |
| `style` | `evangelist`（啓蒙・煽動型） / `meltdown`（理解・発狂型） / `auto`（題材・指示から選択） | `evangelist` |
| `intensity` | 1〜5 | 4 |
| `length` | 短文 / 標準 / 長文 | 標準（500〜900字程度） |

> ai-odorokiya で「折り紙」を style=meltdown intensity=5 length=標準 で紹介してください。

「発狂型で短く、誇張度5」などの自然言語でも指定できます。既存の呼び出しでは従来の文体が選ばれます。新文体の手順は[理解・発狂型](skills/ai-odorokiya/references/meltdown.md)を参照してください。字数、観点、残したい事実、避けたい表現も指定できます。通常の説明や事実確認には使いません。

共通部分はMarkdownだけで構成し、特定のAPIやCLIを必要としません。ChatGPT・Claude・Geminiでの導入や自動選択は未検証です。

## 配布と生成物

配布物は [AGPL-3.0-only](LICENSE)、クレジットは Xpotato.net / Xpotato1024 です。[NOTICE](skills/ai-odorokiya/NOTICE)を含め、再配布時に必要な表示を保持してください。

スキルの利用だけを理由に、投稿への作者表示やAGPLの適用を求めません。例文の組み込みに関する追加許諾は[生成物の利用方針](skills/ai-odorokiya/OUTPUT-PERMISSION.md)を参照してください。利用者と第三者の既存の権利は変わりません。
