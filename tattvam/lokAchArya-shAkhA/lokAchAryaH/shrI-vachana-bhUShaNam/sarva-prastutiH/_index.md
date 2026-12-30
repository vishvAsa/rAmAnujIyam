+++
title = "+सर्व-प्रस्तुतिः"
+++

<details><summary>TODO: Pending</summary>

Paid-LLM proofreading & semantic spot-check pending (do not treat as fully proofread):

- Sources interleaved by deterministic/DP alignment: `en/rAma_au.md` (1–463), `shrIvachana-bhUShaNam_kn.pdf` (pp. 8–183 re-OCR'd via `surya-ocr-2.5` + `aistudio/gemini-3.5-flash` on pp. 168–177; full `1..463` coverage except sūtra `292` omitted in edition), `sa-hi` (`0.md..4.md`, 1–480 mapped to 1–463), `ta_aNNangarAchArya_sAraH.md`, and `ta_aNNangarAchArya_sArArthaH.md` (Devanagarified & Maṇipravāḷified).
- Pending (paid, Kannada/Sanskrit/Hindi/Tamil): OCR cleanup of `वकुळ-भूषणः (सं)/(क) (यान्त्रिक-पाठः)`, `गोवर्धन-रङ्गाचार्यः / पुरी-राजगोपालमठः (यान्त्रिक-पाठः)`, and `अण्णङ्गराचार्यः - सारः / सारार्थः (यान्त्रिक-पाठः)`, plus fine boundary spot-checks on merged/split sūtras.

Remove this block only when the pending pass is completed.
</details>

<details><summary>LLM-hydrogen - en/kn/sa-hi/ta_aNNangarAchArya interleaving</summary>

- **Method**: Normalized host `sarva-prastutiH` (`1..463`), then aligned `en/rAma_au.md`, `kn/vakuLa-bhUShaNa` (`1.md..4.md`), `sa-hi` (`0.md..4.md`), and Devanagarified + Maṇipravāḷified `ta_aNNangarAchArya_sAraH.md` / `ta_aNNangarAchArya_sArArthaH.md` monotonically per segment using phonetic 4/5-gram Dice DP + OCR-digit + anchor constraints. Added open `विश्वास-प्रस्तुतिः` presentation blocks and moved `मूलम्` (without `open`) inside `सर्वाष् टीकाः`. Removed completely-interleaved source files (`en/rAma_au.md`, `kn/vakuLa-bhUShaNa/`, `sa-hi/`, `ta_aNNangarAchArya_sAraH.md`, `ta_aNNangarAchArya_sArArthaH.md`).
- **Host corrections**:
  - Split embedded sūtras `२४` and `२५` out of `२३` in `2_upAyaH.md`.
  - Inserted host-omitted sūtra `१५७` (`“ऎऩ्ऩै नॆगिऴ्क्किलुम्”, “कोलमलर्प्पावैक्कु अऩ्बागिय”`) in `3_adhikAri-niShThA-kramaH.md` from `en #157` + `sa-hi #162` + `ta_aNNangarAchArya`.
  - Fixed duplicate/misnumbered host headings (`## १८२` from `## १८३`, `## १९७` from `## १९६`, `## ४५३` from `## ५४३`) and relabeled two mislabeled `मूलम्` commentary blocks (`१५९`, `३८१`) to `सौम्य-जामाता - व्याख्यानम्`.
- **Recension differences & source quirks**:
  - `en/rAma_au.md`: covers all `1..463` sūtras + Introduction + 63 topical headings + 2 footnotes (`[^rAma_1]` on 348, `[^rAma_2]` on 381).
  - `sa-hi`: covers `1..463` in 473 units (numbered `1..480` due to printed numbering jumps/skips `81->83`, `232` duplicated, `248->289->259`, `293->299`); splits canonical sūtras `5` (`5–6`), `8` (`9–11`), `32` (`35–36`), `33` (`37–38`), `34` (`39–40`), `84` (`88–89`), `182` (`187–190`), `348` (`367–368`); merges canonical sūtras `57–59` (`#63`), `78–79` (`#83`), `199–200` (`#207`), `343–344` (`#363`), `353–354` (`#373`), `399–401` (`#418`).
  - `shrIvachana-bhUShaNam_kn.pdf` (`वकुळ-भूषणः`): replaced the mangled legacy OCR (`325` partial entries) with fresh vision OCR over pages `8–183` (`surya-ocr-2.5` on pp. `8–167, 178–183`, `aistudio/gemini-3.5-flash` on pp. `168–177`) transliterated to Devanagari (`sanscript.KANNADA` → `DEVANAGARI`); covers `462/463` sūtras (`243` split across `243–249` in source; combined spans `244–245`, `276–277`, `289–290`, `338–339`, `359–360`, `370–371`, `414–415`; `292` omitted in source); maṅgalaślokas (p. 8) added to `0.md` and closing śloka/colophon (p. 183) to `6_charama-parva-niShThA-prakaraNam.md`.
  - `ta_aNNangarAchArya_sAraH.md` & `ta_aNNangarAchArya_sArArthaH.md`: both Devanagarified and restored via `manipravaalifier`; `sAraH` covers `1..463` in 403 summary spans (combining runs such as `23–25`, `65–68`, `280–288`, `301–306`, `343–348`, `357–362`); `sArArthaH` covers `1..463` (separating duplicate `मूलम्` lines and attributing combined runs such as `23–25`, `41–42`, `66–68`, `78–79`, `105–107`, `228–233`, `269–273`, `315–319` to the opening sūtra of each span).
</details>

<details open><summary>विश्वास-प्रस्तुतिः</summary>

श्रीः श्रीमते रामानुजाय नमः  
श्रीरङ्गनायकि समेत श्रीरङ्गनाथ परब्रह्मणे नमः  
श्री पद्मावति समेत श्री श्रीनिवास परब्रह्मणे नमः  
स्वामि पिळ्ळैलोकाचार्यर् तिरुवडिगळे शरणम् स्वामि  
मणवाळमामुऩिगळ् तिरुवडिगळे शरणम्  
स्वामि पिळ्ळैलोकाचार्यर् अरुळिच्चॆय्द श्रीवचन-भूषणम् 
( इदऱ्कु स्वामि मणवाळमामुऩिगळ् अरुळिच् चॆय्द व्याख्याऩ मूलम्, ऎळिय तमिऴ्नडै)
</details>

<details><summary>सर्वाष् टीकाः</summary>

<details><summary>मूलम्</summary>

श्रीः श्रीमते रामानुजाय नमः  
श्रीरङ्गनायकि समेत श्रीरङ्गनाथ परब्रह्मणे नमः  
श्री पद्मावति समेत श्री श्रीनिवास परब्रह्मणे नमः  
स्वामि पिळ्ळैलोकाचार्यर् तिरुवडिगळे शरणम् स्वामि  
मणवाळमामुऩिगळ् तिरुवडिगळे शरणम्  
स्वामि पिळ्ळैलोकाचार्यर् अरुळिच्चॆय्द श्रीवचन-भूषणम् 
( इदऱ्कु स्वामि मणवाळमामुऩिगळ् अरुळिच् चॆय्द व्याख्याऩ मूलम्, ऎळिय तमिऴ्नडै)
</details>
</details>
