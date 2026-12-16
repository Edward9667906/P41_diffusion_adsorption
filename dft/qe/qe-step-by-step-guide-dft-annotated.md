# QE 逐步操作指南 — DFT 術語註解版

來源：`dft/qe/qe-step-by-step-guide.md`
每一段後面接上 `▶ DFT 概念`，說明這裡用到的物理與計算本質。

---

## 0. 先準備好三件事

### 0-1 確認 pw.x 找得到

```
which pw.x
pw.x -h
```

`pw.x` 是 Quantum ESPRESSO 的 plane-wave SCF 主程式，實際上在解 Kohn–Sham 方程直到電子密度自洽。`pw.x -h` 只是確認二進位檔能啟動。

▶ **DFT 概念**：Plane-wave basis（平面波基組）是 QE 的核心——波函數用一組平面波展開，晶體動量 k 點用來對 Brillouin zone 做離散採樣。`pw.x` 的 SCF 迴圈會不斷更新密度與有效電位，直到輸入輸出一致（self-consistent）。

---

### 0-2 準備贗勢（Pseudopotential / .UPF）

- 用同一套 SSSP precision library（PBE），不要中途換。
- `ATOMIC_SPECIES` 的檔名必須與 `pseudo/` 裡的 `.UPF` 一字不差。
- 不要用 LDA 偽勢配 PBE 泛函。

▶ **DFT 概念**：核心電子靠近原子核、波函數振盪劇烈，直接處理成本極高。Pseudopotential 把核心電子與核融合成一個「偽造」的較平滑電位，只明確處理價電子。`.UPF` 是 QE 的偽勢檔格式（Unified Pseudopotential Format），可裝 ultrasoft、norm-conserving 或 PAW 偽勢。不同偽勢算出的絕對總能量不可比較，所以整個專案必須鎖定同一套。

---

### 0-3 資料夾架構與核心數

- `pseudo_dir` 與 `outdir` 要對應資料夾。
- 小系統（Test 1、Test 2）用 4–8 核；大 slab 才用 32–48 核。

▶ **DFT 概念**：平面波基組與 k 點並行化是 QE 的主要加速方式。2 原子的塊材幾乎沒可並行的工作量，多核反而因通訊開銷變慢；80–150 原子的 slab 則能明顯受益於多核。

---

## 1. Test 1 — Si 塊材 SCF（最便宜的 sanity check）

目的：證明安裝、贗勢、輸入檔都對。2 個原子，已知晶格常數，算錯了馬上知道。

輸入檔：`test1-si-bulk.in`。內容是：
鑽石結構 Si，`ibrav = 2`，`celldm(1) = 10.26` Bohr（a = 5.43 Å），
2 個原子，plain PBE，`ecutwfc = 40 Ry`，`ecutrho = 320 Ry`，
8×8×8 k 點，`conv_thr = 1.0d-8` Ry。
先用 plain PBE 是刻意的：塊材 Si 的色散效應可以忽略，重點是先證明能跑；repo 要求的 PBE-D3(BJ) 留到 Test 2、Test 3 再開。

▶ **DFT 概念**：
- `ibrav = 2`：面心立方（fcc） Bravais 格，Si 鑽石結構可視為兩個 fcc 子格錯位。
- `celldm(1)`：晶格常數以 Bohr 為單位（1 Bohr = 0.529 Å）。
- `ecutwfc`：wavefunction cutoff，決定平面波基組的動能上限，單位 Rydberg（Ry）。越高，基組越完整，能量越精確，成本越高。
- `ecutrho`：charge density cutoff，通常取 `ecutwfc` 的 8–12 倍，因為密度涉及波函數平方，需要更高的基組上限。
- 8×8×8：Monkhorst–Pack k-point mesh，在 Brillouin zone 離散採樣，塊材需要比表面更密的網格。
- `conv_thr = 1.0d-8`：SCF 收斂門檻，單位 Ry，當總能量變化小於此值時判定自洽。

---

### 1-1 第一次跑

```bash
cd test1-si-bulk
mpirun -np 4 pw.x -in test1-si-bulk.in > test1-si-bulk.out
```

等它跑完。2 個原子的 SCF 應該在幾分鐘內跑完。如果超過 15 分鐘還沒結束，先停掉，檢查是不是只用 1 核在跑，或是輸入檔的 `pseudo_dir` 指錯地方。

---

### 1-2 看輸出，判斷有沒有收斂

```bash
grep "convergence has been achieved" test1-si-bulk.out
grep "!    total energy" test1-si-bulk.out
grep "estimated scf accuracy" test1-si-bulk.out
```

要看到的三件事：

1. 有 `convergence has been achieved` 這一行。沒有的話就是 SCF 沒收斂，不要用那個能量。
2. `!    total energy` 後面的數字，單位是 Ry。記下來，寫進 `notes.md`，格式例如：`ecut 40 Ry, 8x8x8, E = -15.8xxxx Ry / 2 atoms`。絕對值本身沒有意義，不同贗勢會差很多，重要的是下一步改變參數時它變多少。
3. `estimated scf accuracy` 應該小於 `conv_thr`（1.0d-8 Ry）的數量級。如果它一直停在很大的值，代表 SCF 在震盪，見第 1-5 節的故障排除。

▶ **DFT 概念**：`estimated scf accuracy` 是 QE 對 SCF 殘差的估計，代表目前密度與自洽密度的偏差。如果這個數不降下來，代表電子密度在震盪，不能相信輸出的總能量。

---

### 1-3 Cutoff 收斂掃描

把 `test1-si-bulk.in` 複製四份，只改 `ecutwfc` 和 `ecutrho`，其他完全不要動：

| 檔名 | ecutwfc | ecutrho |
|------|---------|---------|
| ecut30 | 30 Ry | 240 Ry |
| ecut40 | 40 Ry | 320 Ry |
| ecut50 | 50 Ry | 400 Ry |
| ecut60 | 60 Ry | 480 Ry |

`ecutrho` 每次都取 `ecutwfc` 的 8 倍。repo 的 500–600 eV 大約是 37–44 Ry，所以這個掃描剛好包住 repo 的範圍。

每份各跑一次，記下總能量，算每原子的能量差。
換算：1 Ry = 13.6057 eV，1 meV = 0.0000735 Ry。
通過標準：連續兩步之間，每原子能量變化小於約 1 meV，也就是 2 個原子的總能量變化小於約 0.000147 Ry。

例如（數字只是示意，不是標準答案）：

- 30 → 40 Ry 差了 5 meV/atom：還沒收斂，繼續往上。
- 40 → 50 Ry 差了 0.8 meV/atom：差不多了。
- 50 → 60 Ry 差了 0.2 meV/atom：收斂了，選 50 Ry 當之後的 cutoff。

如果 60 Ry 還差很多，繼續試 70 Ry，不要硬用 40 Ry 去算 slab。

▶ **DFT 概念**：這是 **basis set convergence test**。有限平面波基組會造成能量上的人工誤差（basis set incompleteness error）。當 cutoff 足夠高，能量不再隨著基組擴大而變化，我們就說達到了 basis set limit（在此精度內）。

---

### 1-4 k 點收斂掃描

在上面選定的 cutoff 下（假設是 50 Ry），只改 `K_POINTS`：

- 6 6 6
- 8 8 8
- 10 10 10

各跑一次，記總能量。通過標準一樣：連續兩步每原子能量變化小於約 1 meV。如果 8×8×8 和 10×10×10 差不到 1 meV/atom，選 8×8×8，之後的計算就用這個密度。

▶ **DFT 概念**：這是 **k-point convergence test**。Brillouin zone 積分用有限個 k 點近似，網格越密，積分誤差越小。表面計算通常只需要稀疏網格（如 3×3×1 或 Gamma），因為表面垂直方向有真空，不需要 k_z 採樣。

---

### 1-5 晶格常數掃描（選做，但建議做）

把 `celldm(1)` 從 10.26 Bohr 前後各取幾個值，例如 10.00、10.13、10.26、10.39、10.52 Bohr，各跑一次 SCF，畫總能量對晶格常數的圖，最低點就是這個贗勢＋泛函下的平衡晶格常數，應該落在 5.43 Å 附近（10.26 Bohr）。如果最低點偏得很遠（例如差 0.2 Å 以上），先檢查贗勢和 `ibrav` 是不是設錯，不要直接跳去算 slab。

▶ **DFT 概念**：這是 **geometry optimization / equation of state**。在固定電子結構下，原子位置與晶格常數會調整到總能量最小，該幾何即為平衡結構。如果最低點偏離已知 Si 晶格常數太遠，通常意味著偽勢或泛函選擇有問題。

---

### 1-6 跑不動時，先查這三個地方

| 現象 | 最可能的原因 | 怎麼做 |
|------|--------------|--------|
| 一開始就報錯找不到贗勢 | `pseudo_dir` 或 `ATOMIC_SPECIES` 的檔名錯 | `ls pseudo/`，把檔名逐字對一次 |
| SCF 一直不收斂，`estimated scf accuracy` 降不下來 | 混合參數或初始猜測不好 | 把 `mixing_beta` 從 0.7 降到 0.3 試試；還是失敗就把 `electron_maxstep` 加大，不要直接換大系統 |
| 能量隨 cutoff 一直漂 | cutoff 太低，尤其之後有 I 的時候 | 照 1-3 繼續往上加 cutoff，直到能量平掉 |

▶ **DFT 概念**：`mixing_beta` 是 SCF 密度混合參數，控制新舊密度的混合比例。太大可能導致 SCF 震盪不收斂；太小則收斂緩慢。這是自洽場迴圈的數值穩定性參數，與物理無關，但影響能否算出結果。

Test 1 通過的定義：SCF 收斂、cutoff 和 k 點都通過 1 meV/atom 標準、晶格常數合理。這三個都過了，才往 Test 2 走。

---

## 2. Test 2 — SiH2I2 分子（氣相參考能量）

目的：拿到 P41 氣相分子的總能量。之後吸附能的公式是 `E_ads = E(slab+P41) - E(slab) - E(P41 gas)`，這個 `E(P41 gas)` 就是這一步的結果。如果這一步錯了，之後每一個吸附能都會錯。

輸入檔：`test2-sih2i2.in` 已經給你了，不用自己手算座標。內容是 `calculation = 'relax'`、15 Å 立方盒子、Gamma 點、5 個原子（1 Si、2 H、2 I）、PBE-D3(BJ)、`ecutwfc = 50 Ry`、`ecutrho = 400 Ry`，Si 在盒子中心，四面體 109.47°，Si–H 1.48 Å、Si–I 2.55 Å。

▶ **DFT 概念**：
- `calculation = 'relax'`：geometry optimisation，不只是算單點能量，還要讓原子位置移動直到力（force）趨近於零，得到分子的平衡幾何。
- 大盒子 + Gamma 點：孤立分子計算，避免週期鏡像間的假想相互作用（periodic image interaction）。
- PBE-D3(BJ)：PBE 泛函加 Grimme D3 色散修正與 Becke–Johnson damping。PBE 本身抓不住范德瓦力色散作用（vdW / London dispersion），D3 補上這個長程吸引力，對 physisorption 與弱鍵很重要。
- `E(P41 gas)` 會成為後續所有吸附能的參考零點。

---

### 2-1 如果要用指南裡的寫法自己建輸入檔

從 Test 1 複製一份來改，不要從頭寫：

- `calculation = 'relax'`（不是 `'scf'`），因為要讓分子自己放鬆到平衡幾何。
- 晶格：一個大立方盒子，邊長約 15 Å（約 28 Bohr），用 `ibrav = 1`（簡單立方）加 `celldm(1)`，或直接寫 `CELL_PARAMETERS`。盒子要夠大，分子和它在週期影像裡的複製品才不會互相作用。
- k 點：只要 Gamma 點，`K_POINTS gamma`。分子在這麼大的盒子裡不需要 k 點網格。
- 原子：1 個 Si、2 個 H、2 個 I，共 5 個原子。初始位置先放一個合理的四面體：Si 在中間，Si–H 約 1.5 Å，Si–I 約 2.55 Å，H–Si–H 和 I–Si–I 的夾角約 109.5 度。不用一開始就放得很準，relax 會自己調，但放得太離譜（例如兩個原子重疊）會跑不動。
- cutoff：先用 Test 1 選定的 cutoff，但 I 是這裡最重的元素，通常是決定 cutoff 的那個，所以至少再做一次 40 Ry 和 50 Ry 的比較，確認能量穩定。
- 贗勢：Si、H、I 各一個，同一套 SSSP PBE，檔名寫進 `ATOMIC_SPECIES`，並且確認檔案真的在 `pseudo/` 裡。

---

### 2-2 跑

```bash
cd test2-sih2i2
mpirun -np 4 pw.x -in test2-sih2i2.in > test2-sih2i2.out
```

分子 relax 應該在 10–30 分鐘內跑完，視起始幾何而定。跑的時候可以先看輸出檔尾端，確認它在一步步動原子。

---

### 2-3 看輸出，判斷對不對

```bash
grep "!    total energy" test2-sih2i2.out
grep -A 10 "Forces acting on atoms" test2-sih2i2.out | tail -n 20
```

要看的三件事：

1. 最後幾步的總能量不再明顯下降，而且 SCF 有收斂。取最後一個總能量（relax 後的），不要取中間的。
2. 最後的 force 很小（每分量遠小於 0.01 Ry/Bohr 的量級，實務上看輸出裡的 force 數字是不是都接近零）。如果 force 還很大，代表 relax 還沒走完，檢查是不是 `electron_maxstep` 或 relax 步數上限到了。
3. 最後的鍵長合理：Si–H 約 1.48–1.52 Å，Si–I 約 2.50–2.60 Å。如果 Si–I 變成 3 Å 以上或 2 Å 以下，代表起始幾何或盒子設定有問題，先檢查輸入檔，不要拿那個能量去算吸附能。

記下最後的總能量，寫進 `notes.md`，標明 cutoff 和盒子大小，例如：`E(P41 gas) = -xx.xxxxx Ry, ecut 50 Ry, 15 A box, Gamma`。這個數字就是之後每一個 `E_ads` 都要扣掉的參考值。

---

## 3. Test 3 — 小 SiN slab，NH2 終端（第一個表面）

目的：第一次算表面。故意先用比 repo 小的 cell，證明收斂，再放大。不要一開始就用 repo 的 3×3 或 4×4 大 slab。

### 3-1 先想清楚 slab 的結構

- 從 β-Si3N4 塊材出發（六方，a 約 7.6 Å，c 約 2.9 Å），切出一個表面，例如 (001) 面。
- 厚度：先用薄一點的 slab，例如 4–6 層原子，之後再測厚度。
- 真空：15–20 Å。太小會讓 slab 和它的週期影像互相作用，太大會浪費計算時間。
- 終端：表面上的 N 各接 2 個 H，就是 NH2。N–H 鍵長約 1.0 Å。
- 固定底層：底下 2 層原子固定不動，模擬塊材的約束。在 QE 輸入檔裡，固定原子的寫法是在 `ATOMIC_POSITIONS` 的座標後面加 `0 0 0`（三個方向都不動），移動的原子加 `1 1 1`。例如底層 Si 寫 `Si x y z 0 0 0`，表面原子寫 `Si x y z 1 1 1`。寫錯了會看到底層原子也跟著跑，結構會垮掉。
- 檢查化學計量：slab 內部（不含表面 H）的 Si:N 比例應該接近 3:4。如果差很多，代表切面的時候切錯了。

建 slab 最省事的方法是用 ASE（Atomic Simulation Environment）或 VESTA：先拿到 β-Si3N4 的 CIF（Materials Project 或 Crystallography Open Database 都有），用 ASE 讀進來、切表面、加真空、加 H 終端，再輸出成 QE 輸入檔。手動一個一個算座標很容易算錯鍵長，不建議。

建好之後先用眼睛檢查一次：把結構畫出來或印出座標，確認沒有兩個原子靠得太近（小於約 0.8 Å 就是有問題），沒有原子飄在真空裡，表面 N 上的 H 數量是對的。

▶ **DFT 概念**：
- Slab model：用一塊有限厚度的薄膜模擬半無限表面，上下加真空層隔開週期鏡像，避免表面與鏡像表面之間的人工相互作用。
- Fixed bottom layers：底下幾層原子固定在塊材位置，模擬半無限晶體的約束，只讓表面層放鬆。
- `ATOMIC_POSITIONs` 後的 `0 0 0` / `1 1 1`：QE 的原子動力學約束標記，0 表示該方向固定，1 表示允許移動。
- k 點 3×3×1：表面計算在平面方向採樣，垂直方向（真空方向）只用 1 個 k 點。
- 真空收斂測試：15 Å vs 20 Å，總能量每原子應幾乎不變，否則表示 slab 與鏡像仍有交互作用。
- slab 厚度收斂測試：4 層 vs 6 層，能量變化應越來越小。

---

### 3-2 收斂檢查（和 Test 1 同樣的邏輯，再做一次）

- Cutoff：用 Test 1、Test 2 選定的值為起點，再試高一檔，確認每原子能量變化小於約 1 meV。
- k 點：平面方向先試 3×3×1（repo 協議的起點），再試 4×4×1，確認能量穩定。z 方向只要 1，因為有真空。
- 真空：試 15 Å 和 20 Å，總能量（每原子）應該幾乎不變。如果差很多，代表真空不夠。
- 厚度：試 4 層和 6 層，表面能或總能量每原子的變化應該越來越小。如果 4 層和 6 層差很多，代表 slab 太薄，要加厚，不要硬算。

---

### 3-3 跑

```bash
cd test3-sin-slab-nh2
mpirun -np 16 pw.x -in test3-sin-slab-nh2.in > test3-sin-slab-nh2.out
```

30–50 個原子的 slab，一次 SCF 大約 5–15 分鐘，整個 relax 大約 1–3 小時。這是第一個值得放著跑、同時去做別的事的計算。

---

### 3-4 看輸出

- SCF 有收斂，relax 的 force 越來越小，最後接近零。
- 表面原子沒有跑進真空，也沒有不該斷的鍵斷掉。
- 記下收斂後的 cutoff、k 點、真空、厚度和總能量，這組參數就是之後放大 slab 和算吸附的起點。

Test 3 通過的定義：收斂檢查都過、表面結構合理、參數都記下來了。這一步過了，Milestone 1 才算完成。

---

## 4. 結果記錄表（每跑完一個測試就填）

`notes.md` 裡至少要留這些欄位，之後要回頭查才找得到：

| 測試 | cutoff | k 點 | 總能量 (Ry) | 原子數 | 每原子能量 (Ry) | 備註 |
|------|--------|------|-------------|--------|-----------------|------|
| Si bulk ecut30 | 30 | 8x8x8 | | 2 | | |
| Si bulk ecut40 | 40 | 8x8x8 | | 2 | | |
| Si bulk ecut50 | 50 | 8x8x8 | | 2 | | |
| Si bulk k6 | 50 | 6x6x6 | | 2 | | |
| Si bulk k8 | 50 | 8x8x8 | | 2 | | |
| Si bulk k10 | 50 | 10x10x10 | | 2 | | |
| SiH2I2 gas | 50 | Gamma | | 5 | | 鍵長 Si-H / Si-I |
| SiN slab NH2 | 50 | 3x3x1 | | | | 真空 / 厚度 |

每原子能量 = 總能量 / 原子數。收斂判斷只看「改參數前後的每原子能量差」，不要只看總能量，因為原子數不同就不能直接比。

---

## 5. 故障排除總表

| 現象 | 先檢查 | 怎麼修 |
|------|--------|--------|
| `pw.x` 找不到贗勢檔 | `pseudo_dir`、檔名拼字 | `ls pseudo/` 逐字對 |
| SCF 不收斂 | `mixing_beta`、起始幾何 | `mixing_beta` 降到 0.3；幾何先放合理一點再跑 |
| 能量隨 cutoff 一直變 | cutoff 太低 | 繼續加 cutoff，直到 1 meV/atom 標準通過 |
| relax 到一半原子亂跑 | 真空太小、底層沒固定 | 加真空到 20 Å；檢查固定原子的 `0 0 0` 有沒有寫對 |
| 跑得比預估慢很多 | 實際用了幾核 | `top` 或 `ps` 看 `pw.x` 的核數；確認 `mpirun -np` 真的有生效，不要用單核跑大 slab |
| 輸出檔裡有 `convergence NOT achieved` | SCF 步數上限 | 先在小系統上調好 `mixing_beta` 和 `conv_thr`，不要直接放大系統 |

一個原則：問題永遠先在最小的測試上修，不要在 100 個原子的 slab 上試錯，那是最貴的試錯。

---

## 6. Milestone 1 完成之後，下一步是什麼

1. 把 slab 放大到 repo 的尺寸（3×3 或 4×4），收斂檢查再做一次，確認參數在放大後仍然成立。
2. 分子吸附：P41 完整分子放在 NH2 表面上，算分子吸附能。
3. 解離吸附：P41 → SiH2I* + I*，或 SiH2* + 2I*，算解離吸附能。
4. NEB：P41 + NH2 → SiH2I–NH–Si + HI 的反應能障，這就是你要的 450°C 活化能的一部分。先做 NH2，再做 NH。NEB 用 48 核可以把核心分給不同 image，例如 6 個 image 各 8 核，第一次先用較少的 image 試跑，再加密。
5. 把 DFT 的吸附能和能障拿去驗證 LAMMPS 的 ReaxFF，驗證過了才開始算 723 K 的 sticking coefficient。

在 Test 1 通過之前，不要跳去做大 slab 或 NEB。

---

*Regenerated with DFT terminology annotations. Original guide: `dft/qe/qe-step-by-step-guide.md`*
