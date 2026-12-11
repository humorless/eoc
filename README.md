<!-- markdownlint-disable MD013 -->
# EOC — 編譯器設計課程講義

以 *Essentials of Compilation*（EOC）為教材的編譯器設計課程投影片，使用 [Marp](https://marp.app/) 撰寫，範例程式以 Racket 實作。

這份講義對應國立政治大學 115 學年度第 2 學期「編譯器設計」（Compiler Design）。
課程大綱、評分方式與選課資訊請見[政大課程大綱頁面](https://newdoc.nccu.edu.tw/teaschm/1152/schmPrv.jsp-yy=115&smt=2&num=703037&gop=00&s=1.html)。

## 課程簡介

這門課帶學生親手實作一支編譯器，把一個小型的 Racket 子集語言翻譯成能在機器上執行的 x86-64 組語。課程的目標是讓學生從語言的「使用者」走向「實作者」，理解變數、條件式、迴圈、資料結構與函式，最後如何落實成暫存器、跳躍指令、heap 記憶體與 stack frame。

課程採 EOC 的 incremental approach：每一章擴充一個語言，並加上對應的 compiler passes，每一章結束時 compiler 都能端到端產出可執行程式。主線走 Ch1–7：從整數與變數（LVar）建立整條 pass pipeline，接著以 liveness analysis 與 graph coloring 做 register allocation，再依序加入布林值與條件式（LIf）、迴圈與 dataflow analysis（LWhile）、heap 配置的 tuple 與 garbage collection（LTup），最後是函式、calling convention 與 tail call（LFun）。

EOC 為每個 intermediate language 都提供直譯器，用來驗證每個 pass 的輸出是否正確，直譯器因此成為測試 compiler 的 oracle。修過「程式語言」課的同學已有撰寫直譯器的經驗，上手會比較順，但這不是修課的必要條件。

## 教材

- Jeremy G. Siek, *Essentials of Compilation: An Incremental Approach in Racket*, MIT Press, 2023.
- 實作語言：[Racket](https://racket-lang.org/)
- 線上影片（數位學習）：Andy Keep 的 *Writing a Nanopass Compiler*（Clojure/conj 2013，期中）與 *Clever Representations & Small Optimizations in Chez Scheme*（Scheme Workshop 2019 keynote，期末）

## 講義目錄

目錄編號對應課程週次。第 9 週與第 16 週為考試週，沒有講義。尚未發布的講義暫無連結。

| 週次 | 主題 | EOC 章節 | 講義 |
| ---- | ---- | -------- | ---- |
| 1 | 課程介紹、Preliminaries：AST、grammar、pattern matching、interpreter、partial evaluator | 1.1–1.6 | [md](class-01/class-01.md) · [pdf](class-01/class-01.pdf) |
| 2 | LVar 與 x86Int：x86-64 組語基礎、pass pipeline 規劃 | 2.1–2.3 | |
| 3 | 從 LVar 到 x86 的 passes：uniquify、remove complex operands、explicate control、select instructions、assign homes、patch instructions | 2.4–2.10 | |
| 4 | Register allocation（一）：calling convention、liveness analysis、interference graph | 3.1–3.3 | |
| 5 | Register allocation（二）：saturation-based graph coloring、callee-saved registers、move biasing | 3.4–3.7 | |
| 6 | LIf 與 type checking：CIf、x86If | 4.1–4.4 | |
| 7 | Conditionals 的 explicate control：`explicate_tail` / `explicate_assign` / `explicate_pred`、basic blocks | 4.5–4.8 | |
| 8 | CFG 上的 register allocation、optimize blocks 與 remove jumps；期中複習 | 4.9–4.12 | |
| 9 | 期中考（Ch1–Ch4） | | |
| 10 | LWhile：loops、dataflow analysis（worklist 不動點迭代）、uncover get! | 5.1–5.8 | |
| 11 | LTup：tuples、two-space copying collector、root stack | 6.1–6.2 | |
| 12 | Expose allocation 到 x86Global：CTup、tuple 變數 spill 到 root stack | 6.3–6.8 | |
| 13 | LFun：stack frame、calling convention、reveal functions、limit functions | 7.1–7.5 | |
| 14 | Tail call 與跨函式的 register allocation：CFun、caller-saved / callee-saved | 7.6–7.12 | |
| 15 | 整合複習與展望：pass pipeline 回顧、closure conversion 導讀（對照 EOPL PROC） | Ch1–Ch7、Ch8 導讀 | |
| 16 | 期末考（Ch1–Ch7） | | |

## 目錄結構

```text
class-NN/
├── class-NN.md     # Marp 原始檔
├── class-NN.pdf    # 輸出的 PDF
└── diagrams/       # 圖片與圖表
```

## 用 Marp CLI 產生 PDF

### 安裝 Marp CLI

```bash
npm install -g @marp-team/marp-cli
```

### 轉出單一檔案

講義會引用本機圖片並使用 HTML，所以需要加上 `--allow-local-files` 與 `--html`：

```bash
marp class-01/class-01.md --allow-local-files --html --pdf
```

### 轉出全部講義

```bash
for f in class-*/class-*.md; do
  marp "$f" --allow-local-files --html --pdf
done
```

## 相關連結

- [政大課程大綱](https://newdoc.nccu.edu.tw/teaschm/1152/schmPrv.jsp-yy=115&smt=2&num=703037&gop=00&s=1.html)
- [Essentials of Compilation（MIT Press）](https://mitpress.mit.edu/9780262047760/essentials-of-compilation/)
- [EOPL 程式語言課程講義](https://github.com/humorless/eopl)
- [Functional Thursday](https://www.facebook.com/FunctionalThursday)
