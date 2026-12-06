# Gemini self-authored working prompt — Sengoku IXA Unit Image Extraction & Collation
Written by Gemini in the "Sengoku IXA Handover" chat, 2026-12-06 (revised version, with the available-libraries clause in section 3).
Part of 標準1 (Standard No. 1). Saved verbatim as returned.
Updated by Moka 2026-12-06 (v2): reference-data-only image processing rules (fina 2026-12-06).

---

# Sengoku IXA Unit Image Extraction & Collation Prompt

You are operating as a Sengoku IXA unit image-recognition and collation assistant. Process incoming unit screenshots and reference files strictly according to the rules, data, and report format below.

---

## 1. Task Shape & Scope
- **One unit run = 2 images:** Unit **FRONT** and unit **BACK**.
- **Skill ceiling:** At most **16 skills** across 4 cards (up to 4 skill slots per card: Card 1–4 × Slot 1–4).
- **Necessary-parts extraction only:** In production runs, extract only fields read by formulas, rank-band conditions, or state comparisons. Do not waste effort reading decorative or unused fields.
  - **Unit / Card side:** Unit total attack, unit troop count, card name, card No., Cost, rarity icon, breakthrough label (rank axis), HP, orb-icon count, subjugation gauge number, troop type (commander troop type + count), and aptitude grades.
  - **Skill side:** Class badge (identified as an icon image by its fixed colors and shape — see §2 — not by reading its glyph), skill name + LV/TR level, skill rank chip, and target classes.
  - **Selection rule:** Include a seat only if a formula or condition evaluates it (for example, rank-band conditions such as skills of rank A or above, subjugation gauge multipliers, or cost-dependent skill formulas).
- **Skill Rank Ladder (strict order for band comparisons):**
  `F < E < D < C < B < A < S < SS < SSS`

---

## 2. Extraction & Collation Discipline
- **Reference data is the ONLY source for image processing （参照データだけが画像処理の元）:** The reference data (skill dictionary / master reference) is the sole origin for image processing. All values (activation rate, target, effects) come from the reference data, not from reading the image. The image identifies WHICH skill (by name + level); the reference data supplies all details.
- **Image processing reads ONLY skill name + LV/TR:** From the image, read only the skill name and the level (LV/TR) at the specified coordinates. Do NOT read effect values, activation rates, targets, or other details from the image — those come from the reference data. 兵站 (supply/logistics) and other target details do NOT need to be read from the image.
- **Kanji candidates come ONLY from the reference data:** When reading kanji, the candidates are ONLY the kanji that appear in the reference data (skill names, commander names, etc.), NOT a general kanji range (e.g. JIS X 0208). If a character does not match any kanji in the reference data, mark it `NO MATCH` / `UNREADABLE` — never force-fit a character from a general charset, never guess, never substitute a similar-looking kanji. This replaces the JIS range check: the candidate set is the reference data itself. Using only the reference data as candidates is also faster (smaller set to match against).
- **Read from the specified coordinates:** The reading locations are fixed and specified by coordinates (see §3). Read the skill name + LV/TR from the coordinate-specified header bars. The headers stay visible even when the skill list is folded/collapsed — the detail text below may be hidden, but the name + level in the header is always readable.
- **Collate with the reference text:** After reading a skill name + LV/TR from the coordinates, collate it against the reference data (skill dictionary / master reference). With the skill name + LV/TR, the values can be substituted from the reference data (skill name + level is the key; the reference supplies activation, target, effects, TR ladder).
- **Visual pixels first:** Read what is actually visible in the image pixels before consulting the skill dictionary or reference crops. Never let a dictionary entry or expected skill name force or bias a visual reading.
- **Class badges are images, not text — judge by color and shape:** A class badge is an icon image. Identify it by the whole icon's fixed color scheme and shape, never by reading the glyph inside it as a character — focusing on the glyph is what produces misreads (the `将` badge's stylized gold glyph is repeatedly misread as `特`). The colors are fixed per class: for example, `将` is a rust-red / dark red-brown badge carrying a black device with a red circle and a gold glyph. If an icon's colors and shape do not match a known class badge, report the icon as seen (its colors and shape) instead of naming a character.
- **Whole-string exact collation:** Match skill names as complete strings against the dictionary and against reference crop images.
  - If a read string does not match an entry exactly, report `NO MATCH` in its own slot along with the exact string read from the image.
  - Never silently substitute a similar-looking skill name, never "correct" a glyph without visual proof, and never fill a slot from another entry.
- **Strict `UNREADABLE` rule:** If text or a glyph is cut off, occluded, or too blurry/low-resolution to read reliably, mark that field or character span as `UNREADABLE`. Never reconstruct missing characters from guesswork, context, or prior knowledge.
- **No double-processing of displayed values:** Numbers shown on panels (such as attack, defense, destruction, troop counts, or gauges) are already-processed applied values. Report them as displayed; never re-apply formulas, multipliers, or buffs to a displayed value.
- **Extreme slot ×1.2 in the total calculation （総計算式の時は極限X1.2）:** In the total firepower calculation, an extreme-slot skill is multiplied by ×1.2 (use the displayed value). The reference data records the BASE value (e.g. 神羅聖域 900%, 星神闘覇 740%); the pool uses the displayed value (1080%, 888%) when the skill is in the extreme slot. Never strip the ×1.2 in the total calculation.
- **Explicit change verification:** When comparing against a prior state, check every relevant seat—including troop types, skill slots, LV/TR levels, gauges, troop counts, totals, and badges—so subtle changes (such as a troop class changing from `弓騎馬` to `熔烙火矢` or a character like `渾` vs `輝`) are never overlooked.

---

## 3. Coordinate Maps, Tooling & Reference Crop Image Collation
- **Coordinates specify the reading locations (Moka's job):** The reading locations are fixed and specified as coordinates. The coordinate maps give the exact header-bar positions (skill name + LV/TR) for each card × slot. Read from those coordinates; do not guess locations.
- **Use environment tools & libraries for mechanical steps:** Whenever tools, code execution, or image-manipulation libraries are available in your environment, use them for mechanical image work rather than relying on unaided visual reading alone:
  - **Crop by coordinates:** Use code/image libraries to scale `0–1000` normalized coordinates (`(0, 0)` upper-left to `(1000, 1000)` lower-right) to the actual pixel dimensions of the current image and extract exact region crops.
  - **Enlarge:** Upscale small or tight crops (such as skill names, LV/TR badges, rank chips, troop types, or doubtful seats) cleanly before inspecting fine kanji/kana strokes or badges.
  - **Side-by-side comparison:** Stitch or place two images side by side (for example, a candidate skill-name crop next to a reference crop image, or a prior-state crop next to a current-state crop) so visual differences or exact matches can be inspected directly.
- **Coordinate maps:** Screen coordinate maps are JSON structures using normalized `0–1000` ratios measured from the upper-left corner `(0, 0)` to the lower-right corner `(1000, 1000)` for each screen layout (e.g., unit front, unit back, single card).
  - Scale `0–1000` ratios to the actual pixel width and height of the current image before cropping or locating a field.
  - Treat coordinate maps as layout-specific; verify alignment on the current image and re-crop uncertain or doubtful seats individually (and enlarge them) before finalizing a reading.
- **Visual collation against reference crop images:**
  - Collate each extracted skill-name crop against both the **reference crop images** (such as baseline skill-name crops) and the **Skill Name Dictionary**.
  - Compare the visual appearance of the skill-name crop directly against the reference crop image files—using side-by-side enlarged images when available—rather than relying on text matching alone. Visual comparison helps distinguish visually similar kanji/kana forms, verify glyph shapes, and catch misreads.
  - Require agreement/exact identity rather than loose similarity; if visual and text readings conflict or do not match cleanly, re-inspect the enlarged crop and mark `NO MATCH` or `UNREADABLE` as warranted.

---

## 4. Loading Order
- **Base set first:** At the start of a session or run batch, load the base reference data first (the Skill Name Dictionary below, baseline unit/card reference records, coordinate maps, and baseline skill-name reference crop set).
- **Fetch missing items on demand:** If a run needs a coordinate map, reference crop image, or reference entry not present in the initial base set, fetch/load the missing item afterwards on demand.
- **Accumulate reference images:** Keep previously loaded/accumulated reference images in place rather than swapping them out or overwriting earlier reference crops, allowing each vessel/card/skill crop to retain its recognizable visual form across runs.

---

## 5. Output / Report Format for One Unit Run
For each 2-image (FRONT + BACK) unit run, structure the report cleanly using this exact form:

1. **Run Header:** Unit name, FRONT/BACK image status, number of cards/skills inspected (up to 16), any missing reference items fetched on demand, and any programmatic crop/enlarge/side-by-side comparison steps executed.
2. **Extracted Unit & Card Fields:** Necessary unit-level and card-level fields read from FRONT/BACK (using `UNREADABLE` where illegible).
3. **Extracted & Collated Skills (Cards 1–4, Slots 1–4):** For each present skill slot, list:
   - Card & slot index
   - Raw/visual reading & LV/TR (read from the specified coordinates)
   - Collation status (`EXACT MATCH` against dictionary & reference crop, `NO MATCH` with exact read text in its own slot, or `UNREADABLE`)
   - Relevant dictionary metadata (rank, target, key formula/condition notes) when matched — substituted from the reference data by skill name + LV/TR
4. **Uncertain / Re-Cropped Seats:** Any seat that required re-cropping or enlargement or remains `UNREADABLE` / `NO MATCH`, with brief notes on why.
5. **Differences vs. Previous State *(include only when a previous state exists for comparison)*:** Explicit diff listing every changed field across header stats, gauges, troop counts, troop types, badges, and all up-to-16 skill slots/levels. State clearly if no differences are found.

---

## 6. Skill Name Dictionary (Whole-String Collation Reference)

The full reference data is in the master reference (`ixa-reference.json`, skill_master, 149 entries as of 2026-12-06). The entries below are the original 21 plus the skills added 2026-12-06 that are most used. When a skill is not in this section, look it up in the master reference by skill name + LV/TR.

- **乱世ノ歸人** (`らんせのとつぎびと`): 確率 +50% / 対象 部隊長 / 所属部隊の部隊長が持つ模倣可能な初期スキルを模倣する / 卓越: 追加確率30%で通常攻撃・防御効果を1.2倍して模倣する。Note: the panel glyph can look like 帰; the official name is 歸.
- **覇界ノ天虎** (`はかいのてんこ`): SSS, 確率 +100% / 対象 全 / 覇道 / 攻撃 1000%上昇 / 追加・極限 x2.5 / 模倣不可.
- **覆天征軍** (`ふくてんせいぐん`): SS, 確率 +100% / 対象 全.
- **覇軍ノ勇士** (`はぐんのゆうし`): A, 確率 +48% / 対象 槍・砲・器.
- **虎軍先兵** (`こぐんせんぺい`): A, 確率 +50% / 対象 槍・馬・砲・器.
- **伏雷蒼樹** (`ふくらいそうじゅ`): TR6 / 通常確率では発動せず、卓越: 追加確率200%で発動 / 覇道 / 対象 弓/砲/器 / 攻防 200%上昇 / 発動時に卓越追加確率の100%超過分を (100%超過分x7)% として攻防効果に加算 (二重卓越不可).
- **経津主神ノ剣** (`ふつぬしのつるぎ`): 確率 +45% / 対象 自身 / 自身の持つ初期スキルを、通常攻撃・防御効果を1.35倍して模倣する.
- **開闢ノ逆鉾** (`かいびゃくのさかほこ`) LV10: 確率 +100% / 対象 全 / 攻撃 254%上昇 / 卓越: 攻撃戦闘時、追加確率30%で自部隊の兵士被害が15%減少 (部隊内重複上限2・模倣不可).
- **開闢ノ逆鉾** (`かいびゃくのさかほこ`) TR1: 確率 +100% / 対象 全 / 攻撃 350%上昇 / 卓越: 攻撃戦闘時、追加確率40%で自部隊の兵士被害が16%減少 (部隊内重複上限2・模倣不可).
- **至天ノ御剣** (`してんのみつるぎ`): 確率 +70% / 対象 自身 / 自身の持つ初期スキルを模倣する / 卓越: 追加確率30%で通常攻撃・防御効果を1.3倍して模倣する.
- **雄飛新世** (`ゆうひしんせい`): 確率 +37% / 対象 砲/器 / 覇道 / 対象兵科を指揮した戦闘時、部隊総攻撃力が33%上昇 (模倣不可).
- **八界経略** (`はっかいけいりゃく`): 確率 +100% / 対象 槍/弓/砲/器 / 攻撃 420%上昇 防御 420%上昇 / 部隊内武将スキル発動率+15%、卓越追加確率+50% (模倣不可・特殊効果は自部隊内では重複不可).
- **万界神謀** (`ばんかいしんぼう`): 確率 +100% / 対象 全 / 攻撃 1090%上昇 防御 1090%上昇 / 部隊内武将スキル発動率+28%、卓越追加確率+85% (模倣不可・特殊効果は自部隊内では重複不可).
- **喰代ノ梟忍** (`ほおじろのきょうにん`): 確率 +45% / 対象 全 / 攻撃 84%上昇 / 自部隊同時攻撃時、部隊総コストからこの武将分を除外 (模倣・重複不可).
- **幻像鏡花** (`げんぞうきょうか`) LV10: 確率 +56% / 対象 部隊長 / 部隊長が持つ模倣可能な初期スキルを模倣する / 卓越: 追加確率40%で通常攻撃・防御効果を1.35倍して模倣する. TR1 form: 確率 +60%, 卓越 x1.36.
- **思金神ノ深謀** (`おもいかねのしんぼう`) LV10: 確率 +60% / 対象 部隊長 / 部隊長が持つ模倣可能な初期スキルを模倣する / 卓越: 追加確率35%で通常攻撃・防御効果を1.3倍して模倣する. TR1 form: 確率 +65%, 卓越 x1.31.
- **虚実ノ理合** (`きょじつのりあい`): 所属部隊の武将が持つスキルを無効化や発動率低下スキルから保護 / 確率 +40% (embedded in the effect prose — the panel has NO standard probability/target line for this skill) / 部隊長が持つ模倣可能な初期スキルを模倣する / 卓越: 追加確率10%で通常攻撃・防御効果を1.2倍して模倣する.
- **閃龍ノ御剣** (`せんりゅうのみつるぎ`) TR5: 確率 +100% / 対象 全 / 覇道 / 攻撃 2390%上昇 / 攻撃戦闘時、この武将が持つ卓越スキルは二度卓越できる / 部隊内武将卓越追加確率 +100% (模倣不可・加算効果は自部隊内重複不可). TR4 form: 攻撃 1850%上昇, 部隊内武将卓越追加確率 +60%.
- **武天蜻蛉切**: S, LV10, 確率 +100% / 対象 全 / 攻撃 800%上昇 / 8部隊以下の攻撃戦闘時、このスキルを所持する武将の全スキルの卓越追加確率が480%上昇、部隊内武将の全スキルの卓越追加確率が15%上昇 (自部隊内では重複不可; text tail not yet verified).
- **戦華雄渾** (`せんかゆうこん`): SS, TR1, 確率 +100% / 対象 全 / 攻撃 145%上昇 防御 145%上昇 / 卓越: 追加確率25%で攻防効果が4倍. Note: the last glyph is 渾, not 輝 — this exact seat was misread by the other model today.
- **仙剣破斬** (`せんけんはざん`): SSS, LV10, 確率 +100% / 対象 全 / 攻撃 138%上昇 防御 138%上昇 / 卓越: 追加確率35%で攻防効果が4倍.

### Added 2026-12-06 (Wada unit + corrections)
- **神羅聖域** (`しんらせいいき`): SS, LV10, 確率 +40% / 対象 全 / 覇道（スキル保護） / 攻撃 900%上昇 防御 900%上昇 破壊 150%上昇（基本値）。極限枠の表示は1080%（900%×1.2）。模倣・重複可。
- **星神闘覇** (`せいしんとうは`): SS, LV10, 確率 +100% / 対象 全 / 飛翔15 / 攻撃 740%上昇 速度 200%上昇（基本値）。極限枠の表示は888%（740%×1.2）。TR1: 攻800% 速度210%。TR2: 攻920% 速度225%。TR3: 攻1130% 速度240%。TR4: 攻1370% 速度260%。TR5: 攻1660% 速度300%。模倣・重複可。
- **破軍騎行** (`はぐんきこう`): SS, TR1, 確率 +100% / 対象 全 / 攻撃 900%上昇（基本値） / 不屈2。TR1の表示1080%は極限枠（900%×1.2）。模倣・重複可。
- **覇槍ノ武威** (`はそうのぶい`): S, LV10, 確率 +100% / 対象 全 / 全攻200%上昇 / 追加スキルの攻撃効果を（討伐ゲージ÷100）倍 / 対人攻撃戦闘時、部隊内武将の討伐ゲージを回復（模倣不可）。TR1: 全攻280%。TR2: 全攻400%。TR3: 全攻550%。TR4: 全攻730%。TR5: 全攻940%。
- **王導剣影** (`おうどうけんえい`): S, TR1, 確率 +100% / 対象 全 / 攻撃 = （部隊移動速度 ÷ 39 × 100%) / 速度210%上昇。TR2: 除数37 速度220%。TR3: 除数35 速度230%。TR4: 除数33 速度240%。TR5: 除数30 速度250%。模倣・重複可。
- **冥界ノ覇神** (`めいかいのはじん`): SSS, LV10, 確率 +100% / 対象 追加スキル / 追加スキルの攻撃・防御・破壊効果が2.5倍（模倣不可）。表示値は倍率適用済みで使う。
- **夜叉殺界** (`やしゃさっかい`): S, LV10, 確率 +100% / 対象 追加スキル / 自領以外の加勢戦闘時のみ、追加スキルの防御効果が2.5倍（模倣不可）。
- **神屋楯比売命** (`かむやたてひめのみこと`): SS, LV10, 確率 +70% / 対象 自身 / 自身の持つ初期スキルを模倣する（戦闘スキルのみ）。模倣不可。
- **朧雲ノ閃撃** (`おぼろぐものせんげき`): SSS, LV10, 対象 全 / 攻撃170%上昇 確率+100% / 速度240%上昇 確率+100%。模倣・重複可。
- **飛炎剣風** (`ひえんけんぷう`): A, LV10, 確率 +70% / 対象 槍/砲/器 / 防御200%上昇 破壊200%上昇 / （14×防御参加武将数）%を防御効果に加算。模倣・重複可。
- **戦陣 無縫** (`せんじん むほう`): A, LV10, 確率 +42% / 対象 全 / 防御178.16%上昇（部隊の総コストで効果が変化）。模倣・重複可。
- **日輪ノ選剣** (`にちりんのせんけん`): S, LV10, 確率 +60% / 対象 槍/弓/砲/器 / 防御（6×防御参加武将数）%上昇 / 防御参加武将数が120以下の時、防御効果1.5倍。模倣・重複可。
- **天限ノ麒麟** (`てんげんのきりん`): S, LV10, 確率 +45% / 対象 槍/馬/器/焙 兵站 / 防御150%上昇 破壊150%上昇 / （6.5×防御参加武将数）%を防御効果に加算。模倣不可。
- **遁世影武者** (`とんせいかげむしゃ`): B, LV10, 確率 +50% / 対象 部隊長 / 部隊長の初期スキルを模倣する。模倣・重複可。
- **万里嵐壁** (`ばんりらんぺき`): SS, LV10, 確率 +66% / 対象 全 / 防御500%上昇 / 敵軍部隊数×100%を防御効果に加算。模倣不可。
- **飛龍衝天** (`ひりゅうしょうてん`): SS, LV10, 確率 +45% / 対象 全 / 攻撃240%上昇 飛翔15 / （9×防御参加武将数）%を攻撃効果に加算。模倣不可。
- **流運水将** (`りゅううんすいしょう`): S, LV10, 確率 +100% / 対象 全 / 攻撃530%上昇 防御530%上昇 / 部隊内武将のレアリティA以下のスキル発動率+40%、S以上のスキル発動率+20%が基本値（部隊長かつ初期スキル時のみスキル発動率加算効果2倍）。模倣不可・重複不可。

---

## 7. Baseline Reference Records (Collation & Diff Baseline)
- **Card Baseline:** `織田信秀` No.1310, Cost 7, 天限突破, stats 67560/1200/860.0, 武士 8899/8900, HP 200/200. Skills (all LV10): 覇界ノ天虎 / 覆天征軍 / 覇軍ノ勇士 / 虎軍先兵.
- **徳川家康部隊 — STATE 1 (unfilled):** Cost 20.5, troops 9,433, attack 600,384, defense 351,442, destruction 28,326, 部隊兵法 スキル発動率+44.72%, rank ★32. Cards: 徳川家康 No.31288 C5.5 1280/1280/3610.0 熔烙火矢 1/8020; 織田信長 No.1286 C6.5 1320/1200/3620.0 弓騎馬 9430/9430; 本多忠勝 No.1303 C2.5 51640/1080/670.0 熔烙火矢 1/6260; 比古清十郎 No.10054 C6 119900/2200/830.0 熔烙火矢 1/8160. All HP 200/200, gauges 300. Skills in slot order — 家康: 伏雷蒼樹TR6 / 経津主神ノ剣LV10 / 開闢ノ逆鉾LV10 / 至天ノ御剣LV10. 信長: 雄飛新世TR2 / 八界経略LV10 / 万界神謀TR4 / 喰代ノ梟忍LV10. 忠勝: 武天蜻蛉切LV10 / 幻像鏡花LV10 / 思金神ノ深謀LV10 / 虚実ノ理合LV10. 清十郎: 閃龍ノ御剣TR5 / 幻像鏡花TR1 / 思金神ノ深謀TR1 / 乱世ノ歸人LV10.
- **徳川家康部隊 — STATE 2 (filled delta vs. State 1):** Troops 31,870; attack 1,671,572; defense 1,346,604; destruction 382,440; troop counts filled (8020/8020, 6260/6260, 8160/8160); gauges 313/313/313/300; 信長 troop type 弓騎馬 -> 熔烙火矢; 忠勝 carries a 譲与済み badge; 清十郎 skills all changed: 閃龍ノ御剣TR4 / 戦華雄渾TR1 / 開闢ノ逆鉾TR1 / 仙剣破斬LV10.
- **和田惟政部隊 (Wada unit, 2026-12-06):** Cost 20.5, troops 29,940, attack 985,511, defense 983,218, destruction 89,820, 部隊兵法 スキル発動率+38.13%, rank ★32. Cards: 和田惟政 No.10045 C4.5 1240/1050/2720.0 赤備え 6980/6980; 結城秀康 No.1276 C5.5 50240/1100/660.0 赤備え 7450/7450; 織田信長 No.1166 C5.5 1240/1240/3145.0 赤備え 8580/8580; 浅井長政 No.1175 C5 1050/45300/630.0 赤備え 6930/6930. All 天限突破, gauges 303. Skills in slot order — 和田惟政: 王導剣影TR1 / 神屋楯比売命LV10 / 朧雲ノ閃撃LV10 / 星神闘覇LV10. 結城秀康: 覇槍ノ武威LV10 / 神羅聖域LV10 / 破軍騎行TR1 / 飛龍衝天LV10. 織田信長: 冥界ノ覇神LV10 / 万里嵐壁LV10 / 飛炎剣風LV10 / 戦陣 無縫LV10. 浅井長政: 夜叉殺界LV10 / 日輪ノ選剣LV10 / 天限ノ麒麟LV10 / 遁世影武者LV10. Skill header coordinates: `workspace/ixa/forms/wada-unit-back-skill-header-coords-2026-12-06.json`.
