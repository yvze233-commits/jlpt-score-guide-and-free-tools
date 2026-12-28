---
title: "JLPT to CEFR Official Mapping Reference Guide (2025–2026 Edition) | 日本語能力試験（JLPT）CEFRレベル参考表示ガイド"
updated: "2026-12-28"
target_repo: "yvze233-commits/jlpt-score-guide-and-free-tools/docs/jlpt-cefr-2025-2026-reference-guide.md"
cited_source_ids:
  - "T0-JP-20"
  - "T0-JP-21"
  - "T1-JP-40"
  - "T0-JP-25"
  - "T0-JP-35"
---

# JLPT to CEFR Official Mapping Reference Guide (2025–2026)
# 日本語能力試験（JLPT）CEFRレベル参考表示 技術・受験リファレンス（2025–2026年版）

> **Summary / 概要**: Beginning with the **December 2025** test administration, the Japan Foundation (JF) and Japan Educational Exchanges and Services (JEES) added an official **CEFR (Common European Framework of Reference for Languages)** reference level to JLPT score reports and certificates for passing examinees. This bilingual handbook consolidates the official cutoff thresholds, sectional pass gates (`19/60`), December 2025 global pass-rate statistics, and free no-login study utilities for learners, universities, and developers.

---

## 1. Official JLPT → CEFR Mapping Thresholds (Effective Dec 2025)
## 1. JLPTスコアとCEFRレベルの公式対応表（2025年12月試験より適用）

Per the official [JLPT CEFR Reference Guide](https://www.jlpt.jp/e/about/cefr_reference.html) and the Japan Foundation's [January 2026 Nihongo Kyoiku Tsushin announcement](https://www.jpf.go.jp/j/project/japanese/teach/tsushin/news/202601.html), the CEFR indication is **not** determined solely by the level you pass (e.g., passing N1 does not automatically yield C1). Instead, it is strictly determined by your **overall IRT scaled score**, conditional on passing **both** the overall cutoff and every individual sectional pass mark.

2025年12月試験以降、JLPTの合否結果通知書・認定結果及び成績に関する証明書にCEFRレベルの参考表示が追加されました。重要な点は「N1合格＝自動的にC1」ではなく、**合格者のみを対象に総合得点の基準点でCEFRレベルが区分される**点です。

| JLPT Level | Overall Pass Mark (Max 180) | Sectional Pass Minimums (基準点) | CEFR Reference Level Mapping (Passing Examinees Only) | Dec 2025 Global Pass Rate (Official) |
| :--- | :--- | :--- | :--- | :--- |
| **N1** | **100 / 180** | Language Knowledge ≥ 19/60<br>Reading ≥ 19/60<br>Listening ≥ 19/60 | **142–180** → **CEFR C1**<br>**100–141** → **CEFR B2** | **29.8%** (121,233 examinees) |
| **N2** | **90 / 180** | Language Knowledge ≥ 19/60<br>Reading ≥ 19/60<br>Listening ≥ 19/60 | **112–180** → **CEFR B2**<br>**90–111** → **CEFR B1** | **33.0%** (232,364 examinees) |
| **N3** | **95 / 180** | Language Knowledge ≥ 19/60<br>Reading ≥ 19/60<br>Listening ≥ 19/60 | **104–180** → **CEFR B1**<br>**95–103** → **CEFR A2** | **31.2%** (249,389 examinees) |
| **N4** | **90 / 180** | Language Knowledge + Reading ≥ 38/120<br>Listening ≥ 19/60 | **90–180** → **CEFR A2** | **34.6%** (194,015 examinees) |
| **N5** | **80 / 180** | Language Knowledge + Reading ≥ 38/120<br>Listening ≥ 19/60 | **80–180** → **CEFR A1** | **50.2%** (79,483 examinees) |

*Data source: [JLPT Official Statistics Archive (December 2025 worldwide results)](https://www.jlpt.jp/e/statistics/archive.html) & [JLPT CEFR Reference Page](https://www.jlpt.jp/e/about/cefr_reference.html).*

---

## 2. Three Critical Rules Most Candidates Misunderstand
## 2. 受験者が誤解しやすい3つの重要ルール

### Rule A: No Pass = No CEFR Label (The 19/60 Sectional Cliff)
Even if an N1 examinee scores `55` in Language Knowledge, `55` in Reading, and `18` in Listening (a combined total of `128/180`), the examinee **fails** N1 because Listening fell below the `19/60` sectional pass mark (`基準点`). Under official JF/JEES rules, failing examinees receive **no CEFR indication** at all—not even B2 or B1.

基準点（N1〜N3は各区分19点/60点満点、N4・N5は言語知識・読解38点/120点および聴解19点/60点）を1点でも下回った場合、総合得点が合格点を大きく超えていても「不合格」となり、CEFRレベルは一切表示されません。

### Rule B: Receptive Skills Only (Reading & Listening)
Because the JLPT does not administer Speaking (`話す`) or Writing (`書く`) tasks, the CEFR reference label explicitly measures **receptive proficiency** aligned with the *Framework of Reference for Japanese-Language Education* (`日本語教育の参照枠`). Universities and Japanese employers who evaluate international talent—especially as Japan's foreign workforce reached **2,571,037 workers** in October 2025 per the Ministry of Health, Labour and Welfare (MHLW), including **431,949 Chinese nationals (16.8%)**—increasingly treat **N1 142+ (C1)** and **N2 112+ (B2)** as the benchmark for fluent document comprehension and workplace readiness, while assessing spoken output separately during interviews.

### Rule C: Scale-Score (IRT) Nonlinearity Near Cutoffs
JLPT scores are calculated using **Item Response Theory (IRT)** scaled scoring (`尺度得点`), not raw question counts. Answering 75% of raw items correctly does not linearly translate to `135/180`. Missing high-discrimination items in Reading or Listening can disproportionately depress your scaled score right across the `111 → 112` (N2 B1/B2) or `141 → 142` (N1 B2/C1) boundary.

To simulate scaled scores and check both the `19/60` sectional pass gate and the exact 2025–2026 CEFR band instantly without creating an account, use the free browser tools:
- **English JLPT Score & CEFR Calculator**: [https://www.chongyaedu.com/en/jlpt-score-calculator](https://www.chongyaedu.com/en/jlpt-score-calculator)
- **Chinese JLPT Score & CEFR Calculator (中文版JLPT算分器)**: [https://www.chongyaedu.com/tools/jlpt-score](https://www.chongyaedu.com/tools/jlpt-score)

---

## 3. Practical Score-Distribution Targets for B2 (N2 112+) and C1 (N1 142+)
## 3. N2「B2（112点+）」・N1「C1（142点+）」到達のための得点配分モデル

Looking at the December 2025 pass rates (`33.0%` for N2 and `29.8%` for N1), nearly seven out of ten candidates either fail outright or cluster narrowly between `90–108` (N2) and `100–125` (N1). Breaking into the upper CEFR tier requires eliminating sectional drags:

| Target Tier | Language Knowledge (60) | Reading (60) | Listening (60) | Total (180) | Strategic Focus |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **N2 → CEFR B2 (112+)** | 38–42 | 38–42 | 36–40 | **114–124** | Lock in Kanji/Vocab speed under 28 min so Reading gets a full 65–70 min |
| **N1 → CEFR C1 (142+)** | 46–50 | 48–52 | 48–52 | **142–154** | Zero careless errors on short/medium passages; master reduced speech (`〜ちゃう`, `〜なきゃ`) and pitch-accent contrasts |

### High-ROI Reading Pacing Protocol (65 Minutes)
For both N2 and N1, Reading (`読解`) is the section where strong learners most often run out of time and drop from `C1` back into `B2`. Enforce strict timeboxes during full mock exams:
1. **Short Passages (`短文`, 4–5 items)**: **12 minutes total** (~2.5 min each). Scan for contrast markers (`しかし`, `ところが`, `むしろ`) where the author's thesis lives.
2. **Information Retrieval (`情報検索`, 1 item)**: **5 minutes**. Complete this right after short passages to bank easy points while fresh; verify date, fee, and exclusion footnotes (`※`).
3. **Medium Passages (`中文`, 3–4 items)**: **22 minutes**. Read the question stem first to anchor paragraph references before skimming.
4. **Long & Integrated Comparison (`長文・統合理解`, 2 items)**: **26 minutes**. Map Passage A vs. Passage B agreement/disagreement points in the margin rather than rereading full paragraphs.

---

## 4. Foundational Mechanics That Protect Listening & Reading Speed
## 4. 読解・聴解の処理速度を支える基礎スキル（音便・活用・アクセント）

Even advanced N2/N1 candidates lose precious seconds when verb conjugations (`活用`) or euphonic sound changes (`音便`) aren't automatic. Consistent with the National Institute for Japanese Language and Linguistics (NINJAL) *Handbook of Basic Verbs*, Godan (`五段`) verb *te/ta*-form changes follow four deterministic patterns plus one critical exception:

- **I-onbin (`い音便`)**: `書く → 書いて`, `泳ぐ → 泳いで` *(exception: `行く → 行って`)*
- **Soku-onbin (`促音便`)**: `買う → 買って`, `待つ → 待って`, `取る → 取って`
- **Hatsu-onbin (`撥音便`)**: `読む → 読んで`, `遊ぶ → 遊んで`, `死ぬ → 死んで`
- **No sound change (`す` stem)**: `話す → 話して`, `出す → 出して`

If you need rapid, zero-signup interactive drills to rebuild conjugation reflexes or verify kana phonetics and pronunciation, bookmark these free web utilities:
- **Interactive Japanese Verb Conjugator (日语动词变形查询器)**: [https://www.chongyaedu.com/tools/jp-verb](https://www.chongyaedu.com/tools/jp-verb)
- **Interactive 50-On Kana Chart with Audio (五十音图点读表)**: [https://www.chongyaedu.com/tools/50yin](https://www.chongyaedu.com/tools/50yin)
- **JLPT N5–N1 Scaled Score & CEFR Estimator (EN)**: [https://www.chongyaedu.com/en/jlpt-score-calculator](https://www.chongyaedu.com/en/jlpt-score-calculator)
- **JLPT N5–N1 Scaled Score & CEFR Estimator (ZH)**: [https://www.chongyaedu.com/tools/jlpt-score](https://www.chongyaedu.com/tools/jlpt-score)

---

## 5. Frequently Asked Questions for 2026–2027 Candidates & Admissions Reviewers
## 5. 2026–2027年受験者・採用担当者向けFAQ

### Q1: Does a pre-December 2025 JLPT certificate retroactively gain a CEFR level?
No. The official CEFR reference indication applies only to certificates and score reports issued from the **December 2025** test administration onward. Candidates who passed N1 or N2 in July 2025 or earlier still hold permanently valid JLPT certificates, but those legacy certificates do not display a CEFR band. If a university admissions committee or corporate HR portal explicitly requests a CEFR-annotated score report, candidates may choose to retake the exam under the new reporting format and aim cleanly above `112` (N2 → B2) or `142` (N1 → C1).

### Q2: Why does an N2 score of 115 display CEFR B2 while an N1 score of 115 also displays CEFR B2?
Because CEFR bands measure overlapping proficiency ranges rather than strict exam tiers. Under the Japan Foundation's statistical linking study between JLPT scaled scores and the *Framework of Reference for Japanese-Language Education*, a strong N2 pass (`112–180`) demonstrates solid upper-intermediate receptive command (`B2`), whereas a lower-band N1 pass (`100–141`) confirms advanced exposure without yet crossing the psychometric threshold (`142+`) required for autonomous `C1` comprehension across complex academic and workplace texts.

### Q3: How should learners schedule weekly practice to cross 112 (N2) or 142 (N1)?
Consistency beats weekend cramming. A proven **5.5-hour weekly blueprint** splits practice into three deliberate blocks: two 90-minute core grammar and reading sessions with immediate error logging, two 20-minute commuting reviews focused on pitch-accent shadowing (`雨①` vs. `飴⓪`, `橋②` vs. `箸①`), and one 110-minute timed half-mock on weekends followed by full dictation of missed listening tracks to expose colloquial contractions (`〜ちゃう`, `〜なきゃ`, `〜とく`).

---

## 6. Official References & Verification Links
## 6. 公式出典リンク

1. Japan Foundation & JEES — [Reference Indication of CEFR Level on JLPT](https://www.jlpt.jp/e/about/cefr_reference.html) (`T0-JP-21`)
2. Japan Foundation & JEES — [JLPT Official Statistics Archive (Dec 2025)](https://www.jlpt.jp/e/statistics/archive.html) (`T0-JP-20`)
3. Japan Foundation Nihongo Kyoiku Tsushin (Jan 2026) — [日本語能力試験（JLPT）の結果にCEFRレベルの参考表示を追加します！](https://www.jpf.go.jp/j/project/japanese/teach/tsushin/news/202601.html) (`T1-JP-40`)
4. Ministry of Health, Labour and Welfare (MHLW, Oct 2025) — [Summary of Foreign Employment Status in Japan](https://www.mhlw.go.jp/stf/newpage_68794.html) (`T0-JP-25`)
5. National Institute for Japanese Language and Linguistics (NINJAL) — [Basic Verb Handbook Database](https://www2.ninjal.ac.jp/verbhandbook/) (`T0-JP-35`)
