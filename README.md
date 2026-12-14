# Flanker 注意力任務 Flanker Attention Task

Single-file, zero-dependency Eriksen flanker task (zh-Hant UI), arrow and letter variants.

## Features
- Congruent / incongruent / neutral trials (40/40/20), keyboard (←/→, F/J) or touch responses.
- Flanker effect decomposed into interference (incongruent − neutral) and facilitation (neutral − congruent).
- Delta plot: Vincentized RT quintiles per condition, delta = incongruent − congruent per bin, with regression slope of delta over mean RT (conflict time-course / selective inhibition).
- Conditional accuracy functions (CAF) per condition across RT bins, exposing fast errors.
- Simulated participant (ex-Gaussian RTs, RT-dependent interference + inhibition, fast-error model) with adjustable interference/inhibition parameters.
- `window.__app` exposes core logic (`deltaPlot`, `conditionalAccuracy`, `analyze`, `simulateParticipant`, …) for automated tests.

## Disclaimer
非營利教育用途，僅供教學與自我探索；結果非診斷、非醫療或心理評估建議，不作為注意力疾患篩檢依據。所有資料僅在本機瀏覽器處理。
