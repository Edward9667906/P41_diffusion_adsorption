# Cutoff 小抄（2026-12-14 整理，2026-12-16 更新 PAW 決策）

整理自 Edward 的 cutoff 提問，並接到 Test 1 的 cutoff 掃描。
詳細步驟以 `qe-step-by-step-guide.md` 為準；專案狀態以 repo 根目錄
`PROGRESS.md` 為準。

## 一句話

`ecutwfc` = 你願意用多細的筆畫電子波函數。平面波是積木：
長波長畫大輪廓，短波長畫尖銳細節；cutoff 決定短到哪裡為止還要保留。
寫法「50/500」是簡寫：`ecutwfc = 50` Ry、`ecutrho = 500` Ry。

## 四個常見問題

1. **起伏越密集、動能越高，是 E = hν 嗎？**
   精神相同、公式不同。光子看時間頻率 ν；電子平面波看空間波長 λ，
   用 de Broglie：p = h/λ，動能 = p²/2m。波長減半，動能變 4 倍（光子只變 2 倍）。
2. **cutoff 提高、linear combination 越接近真實，所以能量到平台？**
   對。波函數是平面波的 linear combination；高頻成分的係數天生小、
   衰減快。cutoff 拉高後新放進來的波係數已接近 0，能量就平了（變分原理：
   自由度越多，能量只降不升）。注意：平台只代表平面波夠了，
   泛函、贗勢、k 點、盒子大小的誤差還要各自收斂測試。
3. **1 Ry = 13.6 eV 跟氫游離能有關嗎？**
   就是它：氫基態游離能。精確值 1 Ry = 13.6057 eV（核無限重的理想值；
   真實氫約 13.598 eV）。1 Hartree = 2 Ry。VASP 用 eV、QE 用 Ry，
   500–600 eV ≈ 37–44 Ry，不要把 500 直接填進 `ecutwfc`。
4. **`ecutrho` 是能表示電子密度的最高頻率嗎？**
   基本上是。密度 = 波函數平方，頻率相加：波函數最高 G，密度到 2G；
   頻率 2 倍 → 能量 4 倍，所以 NCPP 的 `ecutrho` = 4×`ecutwfc` 是數學上剛好。
   PAW/USPP 要 8–12 倍，是因為 augmentation charge 集中在原子附近、形狀尖。

## 本專案贗勢決策（2026-12-16 Edward 拍板）

全專案統一 PAW 全套：pslibrary 1.0.0、PBE、kjpaw。氣相分子、slab、
NEB 起終點與 images 必須用同一套 PP、泛函、cutoff，能量差的誤差才會抵消。

| 元素 | 檔名 | 建議最低 cutoff (ecutwfc/ecutrho, Ry) |
|---|---|---|
| Si | `Si.pbe-n-kjpaw_psl.1.0.0.UPF` | 44/175 |
| H | `H.pbe-kjpaw_psl.1.0.0.UPF`（注意沒有 -n） | 46/221 |
| N | `N.pbe-n-kjpaw_psl.1.0.0.UPF` | 44/320 |
| I | `I.pbe-n-kjpaw_psl.1.0.0.UPF` | 36/154 |

- 系統下限：ecutwfc ≥ 46 Ry（由 H 決定）、ecutrho ≥ 320 Ry（由 N 決定）。
  正式計算起點 50/500 Ry，仍須自己掃描確認已在平台上。
- 選 PAW 的理由：N 對 NCPP 很硬（cutoff 60–90 Ry），PAW 可避開；
  與預建 slab 輸入檔一致；NEB 多 images 時成本較低、力可靠
  （前提是 ecutrho 夠高、SCF 收緊、climbing image）。
- 注意：I 這顆 PAW 的 z_valence = 7（只有 5s/5p），4d 半核心凍結在
  core，pslibrary 沒有含半核心的版本。正式吸附能/NEB 前要用氣相小測試
  驗證：SiH2I2 的 Si–I 鍵長與解離能曲線，跟 SSSP SG15 I（z = 17，
  存在 `pseudo/obsolete/`）比較，差異小於目標精度才安心使用。
- 舊 SSSP Precision 檔（Si USPP、H ONCV NCPP、I SG15 NCPP）已移到
  `dft/qe/pseudo/obsolete/`，只作對照，不作正式計算基準。
- D3(BJ) 是另外疊加的色散修正，與 PP 種類無關；正式吸附能要補上，
  且氣相與 slab 要一致。

## 接到 Test 1（Si bulk，在工作站自查）

掃描：`ecutwfc` 30/40/50/60 Ry，`ecutrho` 用 10 倍（300/400/500/600 Ry），
其他參數不動。看每原子能量差，不是只看總能量。

- 通過：連續兩步 < 約 1 meV/atom（2 原子總能量差 < 約 0.000147 Ry）。
- 選平台起點那一檔當之後的 cutoff；60 Ry 還在漂就試 70，不要硬用低值算 slab。
- 之後在選定 cutoff 下掃 k 點 6/8/10，同樣 1 meV/atom 標準。
- Test 1 全過（SCF 收斂 + cutoff + k 點 + 晶格常數合理）才跑 Test 2。

記錄格式（摘要即可，寫進 PROGRESS.md）：日期、ecut、k 點、E/atom、pass/fail。
