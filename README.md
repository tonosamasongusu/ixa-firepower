# 画像で火力計算IXA α版

戦国IXAの部隊スクリーンショット（表・裏）から、部隊の火力を計算するための参照環境です。

## 使い方

1. `prompt-a.txt` のプロンプトを、自分のAI（LLM）に貼る
2. 部隊の画像を表・裏の順に貼る
3. AIは画像から「スキル名＋LV(TR)」だけを抜き出し、このリポジトリのマスターと照合する
4. AIは計算式と参照値を受け取り、**自分で計算方法を考えず、受け取った計算式に値を代入する**
5. 結果は図（スライド）とテキストで返ってくる

## このリポジトリの役割

ここは「参照」の置き場です。計算はしません。問い合わせに答えるだけです。

- `ixa-reference.json` — スキルマスター（名前＋LV(TR)をキーに、計算手順・参照値を収録）、計算の順序、最終火力の計算式、模倣の規則、飛翔の数え方、図のテンプレート
- `prompt-a.txt` — AIに貼るプロンプト
- `text-output-format.txt` — テキスト出力の形式と記入例

## 計算の前提

- 全スキルが発動する前提で計算する（発動率は照合用）
- 飛翔値はカードごとに最高値だけが部隊の合計に入る
- スキルの数値は極限枠でも模倣でも変わらない（素の値が基準）
- マスターに無いスキル名は計算を始めず、画像を見直して再照合する

マスターは運用しながら増やしていきます。

## 注意：画像の画質について

圧縮された画像や低解像度の画像では、スキル名の読み取り精度が落ちます。できるだけ元の解像度のままの、鮮明なスクリーンショットを使ってください。キーが参照と一致しない場合は、推測で埋めず、鮮明な画像で読み直します。

## Sample images (3 per skill)

Each skill's name banner is held as a set of independent renderings (`skill-images/`, suffixes `-s1` / `-s2` / `-s3` / ...): different screens, devices or magnifications of the same banner. Samples accumulate - new renderings are added, never swapped in - up to three per skill: past that, more samples are weight, not strength. The set's composition is one standard rendering (PC unit screen), one zoom rendering (magnified screen) and one smartphone rendering - the three grades a banner actually appears in. Read a name against all samples together - the character form common to all of them is the true form; a form that appears in only one reading is a completion slip. The `samples` field of each skill entry in `ixa-reference.json` lists its sample files.
