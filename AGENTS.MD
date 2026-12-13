## Project Overview

**Alien Phonics Decoder** is an interactive web application designed to help young children (ages 4–6) practice decoding pseudo-words ("alien words") in preparation for the **UK Year 1 Phonics Screening Check**.

The application focuses on systematic synthetic phonics (SSP)—encouraging children to sound out individual graphemes aloud and blend them together without relying on picture clues or sight-word guessing.

## Core Educational & Domain Rules (UK Phonics)

When modifying or extending the word bank, UI, or audio features, strictly adhere to UK Department for Education (DfE) synthetic phonics standards:

1. **Alien / Pseudo-Word Context:**
   * Every pseudo-word must be accompanied by an illustration of an alien. In the official UK Year 1 Phonics Screening Check, alien images signal to the child that the word is not real so they do not attempt to self-correct into a real English word.

2. **Phonics Phase Progression (`WORD_BANK`):**
   * **Phase 2:** Simple CVC words and double-consonant endings (`ff`, `ll`, `ss`), e.g., *zop*, *vap*, *luff*.
   * **Phase 3:** Consonant digraphs (`sh`, `ch`, `th`, `qu`, `ng`) and vowel digraphs/trigraphs (`ee`, `oa`, `ai`, `igh`, `oo`, `ar`, `or`, `ur`, `ow`, `oi`, `ear`, `air`, `er`), e.g., *vight*, *shearp*.
   * **Phase 4:** Adjacent consonants / consonant clusters (CVCC, CCVC, CCVCC, CCCVC) without new graphemes, e.g., *fleg*, *sprot*, *skreb*.
   * **Phase 5:** Alternative pronunciations/spellings (`ay`, `ou`, `ie`, `ea`, `oy`, `ir`, `ue`, `aw`, `wh`, `ph`, `ew`, `oe`, `au`) and **split digraphs** (`a_e`, `e_e`, `i_e`, `o_e`, `u_e`), e.g., *zape*, *strake*.

3. **Grapheme Segmentation & Sound Buttons:**
   * Words in `WORD_BANK` must be explicitly segmented into graphemes (not individual letters) so sound buttons render accurately:
     * **Single-letter grapheme:** Renders a circular **dot**.
     * **Digraph / Trigraph (2–3 letters):** Renders a horizontal **dash**.
     * **Split digraph:** Marked via `splitDigraph: [vowelIndex, eIndex]` so both letters highlight simultaneously when tapped.

4. **Typography & Letterforms:**
   * All target words must render in **lowercase** using rounded, child-friendly letterforms (`Fredoka`) that mirror standard UK primary school handwriting styles (e.g., clear single-storey `a` and `g`).

## Technical Architecture & Hosting

* **Multi-File Static Architecture (GitHub Pages):** The project is structured as a multi-file static web application hosted on **GitHub Pages**. Separation of concerns across clean modules is encouraged (e.g., `index.html`, `styles/`, `js/wordBank.js`, `js/audio.js`, `js/alienSvg.js`, `js/app.js`).
* **Relative Asset Paths:** All internal script, stylesheet, and asset references must use **relative paths** (e.g., `./js/app.js` rather than `/js/app.js`) so the site deploys cleanly under a GitHub Pages repository subpath (`https://<username>.github.io/<repo-name>/`).
* **Styling:** Tailwind CSS (via CDN or a lightweight static build output) configured with custom pastel color tokens (`pastel.*`) and tactile button physics (`.chunky-btn`).
* **Audio & TTS (`en-GB`):**
  * **Tactile Feedback:** Uses the browser Web Audio API (`playTapPop`) to generate gentle rising pitch pops when a child taps each sound button.
  * **Parent Check TTS:** Uses `window.speechSynthesis` configured for `en-GB` at `0.85` rate. Because browser TTS cannot reliably pronounce isolated pure phonemes (e.g., pronouncing `"m"` as *"em"* instead of *"mmm"*), TTS is intentionally restricted to speaking the **blended whole word** using phonetic respellings (`ttsWord`) alongside a written parent breakdown (`guide`).

## Key Conventions for Future Edits

* **Static Compatibility:** Ensure the final output remains 100% static client-side HTML/CSS/JS with no server-side runtime dependencies so it runs directly on GitHub Pages without custom backend infrastructure.
* **No Unsolicited Real Words:** Ensure any newly added pseudo-words in `WORD_BANK` are genuinely non-words in standard British English (e.g., avoid accidental real words like *boat*, *grant*, or *speech* when expanding lists).
* **Child-Friendly UX:** Keep touch targets large (`min-h` / generous padding), maintain the pastel visual palette, and preserve the **Test Mode** toggle (`showSoundButtons`) so parents can hide dots and dashes once the child gains confidence.
