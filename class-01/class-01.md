---
marp: true
theme: default
paginate: true
style: |
  h1 {
    border-bottom: 2px solid #4a90d9;
    padding-bottom: 6px;
    color: #1a1a2e;
  }
  blockquote {
    border-left: 4px solid #4a90d9;
    padding-left: 16px;
    color: #444;
    background: none;
  }
  table {
    font-size: 20px;
  }
  pre {
    font-size: 20px;
  }
  section.lead h1 {
    border-bottom: none;
    font-size: 48px;
    color: #1a1a2e;
  }
  section img {
    display: block;
    margin: 0 auto;
  }
---

<!-- _class: lead -->

# 編譯器設計
## Compiler Design — Class 1

政大資碩 115-2　陳家宏

---

# 陳家宏 / Laurence Chen

- IT 顧問、政大兼任助理教授
- Clojure/Datomic 使用者
- 《從試算表到資料平台》作者

---

# 今天三堂課

| 時段 | 內容 |
|---|---|
| 第 1 堂 | 這學期做什麼、怎麼考、怎麼用 AI；Lisp 語言初步 |
| 第 2 堂 | EoC 用到的 Racket；EOC Ch1.1–1.4：AST、文法、pattern matching、遞迴函式（pp. 1–7） |
| 第 3 堂 | EOC Ch1.5–1.6：直譯器、partial evaluator（pp. 6–11）；開發環境 |

<!--
講者備註（不投影）
第 1 堂：概念 14 個｜停下來想 1 處（投影片「龍書與 EoC…」）｜約 50 分鐘
第 2 堂：概念 13 個｜停下來想 5 處｜約 48 分鐘
第 3 堂：概念 9 個｜停下來想 4 處｜約 43 分鐘
-->

---

<!-- _class: lead -->

# 第 1 堂
## 這學期做什麼

<!--
講者備註：概念 14 個（incremental approach、龍書與 EoC 的章節對照、nanopass、直譯器當 oracle；Lisp 初步 10 個）
停下來想 2 處；估計 50 分鐘（Part A 約 30 分、Lisp 語言初步約 20 分）
-->

---

# 上學期與這學期的產出

| | 上學期（EOPL） | 這學期（EOC） |
|---|---|---|
| 交出的程式 | 直譯器 `value-of` | compiler：把程式翻成 x86-64 組語 |
| 輸入 | 一支 LET / PROC / … 程式 | 一支 Racket 子集的程式 |
| 輸出 | 這支程式的**值** | **另一支程式**（`.s` 檔） |
| 實作語言 | `#lang eopl` | `#lang racket` |

---

<style scoped>pre { font-size: 16px; }</style>

# `(+ 10 32)` 的兩條路

```
直譯器：  (+ 10 32) ──interp──▶ 42

compiler：(+ 10 32) ──compile──▶ .s 檔 ──gcc──▶ 執行檔 ──執行──▶ 42
```

compiler 產出的程式長這樣（課本 Figure 2.7，p. 19）：

```
.globl main
main:
    movq $10, %rax
    addq $32, %rax
    retq
```

`%rax` 是一個**暫存器**（register）：CPU 裡少數幾個速度最快的儲存位置，x86-64 有 16 個通用暫存器（p. 19）。

我在 x86-64 Linux 上用 `gcc fig27.s -o fig27 && ./fig27; echo $?` 跑過，得到 42：這本書把程式的結果當成 exit code 回傳（p. 19）。

<!--
講者備註：逐行念（依課本 pp. 18–19）
- .globl main：讓 main 這個程序對外可見，作業系統才呼叫得到它
- main:：一個 label，標出 main 從哪一行開始
- movq $10, %rax：把常數 10 放進暫存器 rax（$10 = immediate value；q = quadword，64 bits）
- addq $32, %rax：rax 加上 32，結果 42 寫回 rax
- retq：從 main 返回，rax 裡的值交給作業系統，當成 exit code
x86 指令下週（Ch2.2）正式教，今天只要看得懂「放進去、加、回傳」三步。
-->

---

# 序言怎麼介紹這本書？

課本 p. xi：

- 高階語言寫的程式，最後在只會搬動 bit 的機器上執行，中間靠的是 **compiler**
- 這本書帶讀者做出一支自己的 compiler，對象是一個小而完整的語言
- 寫給兩類讀者：
  - 想做 compiler 這一行的人：當成通往 JIT、程式分析、最佳化的墊腳石
  - 想設計語言的人：看語言設計的選擇，怎麼影響 compiler 與產生的程式碼

---

<style scoped>table { font-size: 16px; } p { font-size: 22px; }</style>

# 龍書與 EoC：章節怎麼排？

| | Compilers: Principles, Techniques, and Tools (Aho, Lam, Sethi, Ullman，2nd ed., 2006) | EoC（Siek，2023） |
|---|---|---|
| 章節的切法 | 依 phase 由前往後：lexical analysis（Ch3）→ syntax analysis（Ch4）→ syntax-directed translation（Ch5）→ intermediate code（Ch6）→ run-time environments（Ch7）→ code generation（Ch8）→ optimization（Ch9） | 依語言特性：每章加一個特性，做出一支完整的 compiler（p. xi） |
| parsing | Ch3–4，pp. 109–302 | 不教 |
| 產生目標機器碼 | Ch8 | Ch2 就產生 x86 |
| pass 的粒度 | EoC p. 23：傳統做法把 `remove_complex_operands` 和 `explicate_control` 合成一步（引 Aho et al. 2006） | 拆成兩個 pass（nanopass） |

EoC 序言 p. xi 批評「一章講一個 pass」的寫法：看不出語言特性怎麼驅動 compiler 的設計。
我的解讀：Aho et al. 這本書就是這種依 phase 排章的寫法。

**停下來想**：上學期 EOPL 的 LET → PROC → LETREC，比較像哪一邊？

<!--
講者備註：台灣編譯器課的現況（不投影）
- 東海資工「編譯器」課綱指定 Compilers: Principles, Techniques, and Tools（course.thu.edu.tw/view/113/2/1015）
- 台科大資工「編譯器設計」課綱：簡介、掃瞄與有限狀態機、文法與剖析器、上至下剖析（LL）、下至上剖析（LR／SLR／LALR）、語意分析、執行環境、碼產生器
  ——8 項裡有 5 項在前端（www.csie.ntust.edu.tw 新開課程計畫書，95 學年）
- 陽明交大「編譯器設計概論」課綱：要學 Lex 與 Yacc（coz.aa.nycu.edu.tw/course/114/1/515609）
龍書頁碼出處：Pearson 2nd ed. 目錄（Ch3 自 p. 109 起 82 頁，Ch4 自 p. 191 起 112 頁）。
-->

---

<style scoped>table { font-size: 16px; } p { font-size: 22px; margin: 0.4em 0; }</style>

# parser 在 compiler 裡佔多少？

EoC p. 22：從 LVar 到 x86 拆成好幾步，**每一步叫做一個 pass**——它會走過（traverse）一次程式的 AST。

![h:250](diagrams/fig-2.11.png)

| | 龍書 (2006) | EoC |
|---|---|---|
| parsing 的篇幅 | Ch3–4，約 190 頁（全書約 1000 頁） | 0 頁；一次 `read-program` 呼叫（A.2，p. 212） |
| parsing 之後的內容 | Ch5–9 | 上面 7 個 pass，Ch3–7 再逐章增加 |

<!--
老師的觀察（口頭說）：學過龍書的人，容易把 parser 當成 compiler 的一半——因為課程前半學期都在學 scanner 與 parser。
EoC 把 parsing 交給支援程式碼，整學期的時間都花在 parsing 之後。
-->

---

# nanopass 是什麼？

課本 p. xi：

- compiler 通常是一連串的 stage，逐步把程式翻成機器上跑的程式碼
- 這本書把它推到極端：切成**很多個 nanopass**，每個 pass 只做一件事
- 課本給的理由：每個 pass 可以**單獨測試**，也比較好理解

<br>

為什麼要在意：作業做到一半，測試失敗時，
你要能指出「是第幾個 pass 的輸出開始不對」。pass 越小，範圍越小。

---

# “the game”：用直譯器測每個 pass

```
 原始程式 ──pass 1──▶ 中間程式 1 ──pass 2──▶ 中間程式 2 ── … ──▶ x86
    │                    │                     │                  │
 interp_L            interp_L1              interp_L2          interp_x86
    │                    │                     │                  │
    ▼                    ▼                     ▼                  ▼
   42        ==         42          ==        42        ==       42
```

* 課本 p. xiv：Friedman 的點子，用直譯器測每個 pass 產生的程式碼
* 支援程式碼的 `interp-tests` 做的就是這件事（Appendix A.2，p. 211）

---

# 每章加哪個語言特性？

課本 p. xi–xii 的章節摘要（本課只走到 Ch7）：

| 章 | 語言名稱 | 新增的語言特性 | 引出的 compiler 技術 |
|---|---|---|---|
| 1–2 | LInt、LVar | 整數算術、區域變數 | AST、遞迴函式 |
| 3 | LVar（同 Ch2） | — | 用 graph coloring 把變數放進暫存器 |
| 4 | LIf | 條件式 | 把條件式翻成條件 goto 的遞迴演算法 |
| 5 | LWhile | 迴圈、可變變數 | register allocator 需要 dataflow analysis |
| 6 | LTup | heap 上的 tuple | garbage collection |
| 7 | LFun | 函式（沒有 lexical scope，類似 C） | call stack、calling convention、tail call |

命名慣例：L + 新增的特性；中間語言也一樣，例如 CVar、x86Int（我的解讀，課本沒有明講）。

<!--
講者備註：表中的 graph coloring、dataflow analysis、garbage collection、tuple、calling convention、tail call
都會在對應週次教。今天口頭說一句「這些詞之後逐章教」即可，不逐一定義。
-->

---

# 作業怎麼進行？

- 共 6 份，Ch2 到 Ch7 每章一份，**每份延伸同一支 compiler**
- 每份附上**至少 5 個自己寫的測試程式**
- 必須在課程 Docker 環境裡通過測試
- 發布後兩週截止；遲交扣該次 10%，逾 3 日不收；HW6 截止日為期末考前一天

<br>

規模參考：課本 p. 13 說，Ch2 那支 compiler 的教師解答大約 500 行。

---

# 評分

| 項目 | 比例 | 說明 |
|---|---|---|
| 作業（6 次） | 50% | 個人作業，可使用 AI agent |
| 期中考 | 20% | 筆試，Ch1–4 |
| 期末考 | 30% | 筆試，Ch1–7 |
| Functional Thursday | +3 分 | 心得 + 活動照片（需入鏡） |

---

# 考試的形式

- 2 小時 50 分
- 可攜帶一張寫滿的 A4 小抄
- 題型：選擇、填充、問答／計算
- 包含**難度不高的手寫 Racket 程式題**：寫出某個 pass 的某個 case
- 課堂上的手寫演練（手算 liveness、手寫 pass 片段）和考題同一種題型

---

# AI 怎麼用？

**作業：開放使用 AI。**

注意：你要真的懂 AI 寫的東西。期中期末就會考你有沒有搞懂。

---

# 數位學習一：Writing a Nanopass Compiler

**Andy Keep, Clojure/conj 2013（ClojureTV）**
`youtube.com/watch?v=Os7FE3J-U5Q`

- 主題：為什麼把 compiler 切成很多單一任務的 pass，每個中間語言都正式定義
- 和課本的關係：p. xiv 提到 Keep 參與了 nanopass 的基礎建設

第 1 週～第 8 週之間自行看完，**week 9 期中考會出題**。

---

# 數位學習二：Chez Scheme

**Andy Keep, *Clever Representations & Small Optimizations in Chez Scheme***
Scheme Workshop 2019 keynote　`youtube.com/watch?v=BcC3KScZ-yA`

- 主題：工業級 compiler 怎麼表示值、做哪些小最佳化
- 和課本的關係：p. xiv 說 Chez Scheme 是 Dybvig 實作的 production-quality compiler
- 可以對照 Ch6 的 tuple、Ch7 的函式

第 10 週～第 15 週之間自行看完，**week 16 期末考會出題**。

---

# 課外：Functional Thursday

- 台灣的函數式程式設計社群，每月聚會
- 參加 + 繳交一篇心得與活動照片（記得入鏡）→ **期末總分 +3**
- FB：`facebook.com/FunctionalThursday`

---

<!-- _class: lead -->

# Lisp 語言初步
## 括號到底在幹嘛

<!--
講者備註：上學期修過 EOPL 的同學，這一段是複習；沒修過的同學，這一段是這門課需要的最低限度。
概念 10 個（s-expression、前綴表示法、quote、define/lambda、let、if/cond、cons/car/cdr、cons cell、遞迴、等號家族）＋ S 表達式編輯；約 20 分鐘
-->

---

# 安裝 DrRacket

1. 到 `racket-lang.org` 下載 **Racket（完整版）**，裝在自己的電腦上
2. 安裝後開啟 **DrRacket**（不是 `racket` 指令列）
3. 驗證：

```racket
#lang racket
(display "hello, racket")
```

EoC 的程式都用 `#lang racket`，不需要另外裝方言。
也可以用 VS Code + Magic Racket、Emacs + racket-mode；DrRacket 是零設定的選項。

---

# DrRacket 介面：兩個窗格

```
┌──────────────────────────────┐
│  Definitions（上）           │  ← 你的程式檔，按 Run 才生效
│  #lang racket                │
│  (define (f x) (* x x))      │
├──────────────────────────────┤
│  Interactions（下）= REPL    │  ← 互動測試
│  > (f 5)                     │
│  25                          │
└──────────────────────────────┘
```

**工作流程**：上面寫定義 → Run → 下面試 → 改 → 再 Run。

> 接下來的 Racket 範例，都可以貼進 DrRacket 自己跑一次。

---

# 一切都是 s-expression

**S-expression（符號運算式）只有兩種東西：**

1. **atom**：`42`　`x`　`"hi"`　`#t`
2. **list**：用括號把 s-expression 包起來 `(a b c)`

整個語言的語法，就是這兩條規則。

```racket
(+ 1 2)                  ; a list of 3 atoms
(+ 1 (* 2 3))            ; nested
(define (f x) (* x x))
```

---

# 前綴表示法：為什麼長這樣？

| 主流語言 | Racket |
|---|---|
| `1 + 2` | `(+ 1 2)` |
| `f(x, y)` | `(f x y)` |
| `1 + 2 + 3 + 4` | `(+ 1 2 3 4)` |
| `a && b \|\| c` | `(or (and a b) c)` |

**規則**：`(運算子 引數1 引數2 ...)`

好處：

- 沒有運算子優先順序要背
- 沒有「語句 vs 運算式」的區別
- **程式的文字結構就是語法樹**——第 2 堂的 AST 會用到這一點

---

# 程式碼即資料：quote

```racket
(+ 1 2)          ; => 3           evaluated
'(+ 1 2)         ; => '(+ 1 2)    a list of 3 elements
(car '(+ 1 2))   ; => '+
```

`'x` 是 `(quote x)` 的縮寫：**不要求值，當資料看**。

為什麼要在意：compiler 的輸入是一支程式。
支援程式碼先把程式讀成 `'(program () (+ 10 32))` 這樣的 list，再轉成 AST（第 2 堂）。

---

# define 與 lambda

```racket
;; two equivalent forms
(define square (lambda (x) (* x x)))
(define (square x) (* x x))

((lambda (x) (* x x)) 5)   ; => 25, anonymous function call
(square 5)                 ; => 25
```

- `lambda` 造出一個函式；`define` 幫它取名字
- EoC 課本多用第二種寫法，例如 Figure 1.3（p. 7）的 `(define (is_exp ast) ...)`

---

# 區域繫結：let / let*

```racket
(let ([x 5]
      [y 10])
  (+ x y))            ; => 15

(let* ([x 5]
       [y (* x 2)])   ; let* can see earlier bindings
  (+ x y))            ; => 15
```

| 主流語言 | Racket |
|---|---|
| `const x = 5;` | `(let ([x 5]) ...)` |
| 變數的作用域到區塊結束 | **作用域就是 let 的 body** |

`let` 是 Ch2 的語言 LVar 新增的特性。今天先當使用者。

---

# 條件：if / cond

```racket
(if (> x 0) 'positive 'non-positive)   ; if is an EXPRESSION

(cond
  [(> x 0) 'positive]
  [(< x 0) 'negative]
  [else    'zero])
```

`if` **回傳值**：

```racket
(+ 1 (if #t 10 20))    ; => 11
```

真假值：只有 `#f` 是假，其他值都算真，包括 `0` 和 `'()`。

```racket
(if 0 'yes 'no)        ; => 'yes
(if '() 'yes 'no)      ; => 'yes
```

---

# List 操作：cons, car, cdr

```racket
(cons 1 '(2 3))    ; => '(1 2 3)     cons
(car '(1 2 3))     ; => 1            first
(cdr '(1 2 3))     ; => '(2 3)       rest
(null? '())        ; => #t           empty?
(list 1 2 3)       ; => '(1 2 3)
```

`cadr` = `(car (cdr ...))`，`caddr` = 第三個元素。

```racket
(cadr  '(a b c))   ; => 'b
(caddr '(a b c))   ; => 'c
```

---

# cons cell：list 在記憶體裡長什麼樣？

```racket
(cons 1 '(2 3))    ; => '(1 2 3)
```

```
  ┌─────┬─────┐     ┌─────┬─────┐     ┌─────┬─────┐
  │  1  │  ●──┼────▶│  2  │  ●──┼────▶│  3  │  ●──┼────▶ '()
  └─────┴─────┘     └─────┴─────┘     └─────┴─────┘
    car   cdr
```

- 一個 **cons cell** 有兩個格子：左邊是 `car`，右邊是 `cdr`
- list 是 cons cell 串成的鏈，`'()` 是鏈的終點
- 所以 `(cons 1 '(2 3))` 得到 `'(1 2 3)`：`1` 放進 car，舊的鏈原封不動掛在 cdr

```racket
'(1 . (2 . (3 . ())))    ; => '(1 2 3)   one cell = (car . cdr)
```

---

# 用遞迴走過 list

```racket
;; sum a list of numbers
(define (list-sum lst)
  (if (null? lst)
      0                              ; base case
      (+ (car lst)                   ; first
         (list-sum (cdr lst)))))     ; rest

(list-sum '(1 2 3 4))   ; => 10
```

**模式固定**：

1. 空的情況 → 回傳基底值
2. 非空 → 處理 `car`，遞迴處理 `cdr`

第 2 堂的 structural recursion（EoC p. 6）把這個模式推廣到 AST。

---

# 等號家族

| 函式 | 用途 |
|---|---|
| `=` | 只比數字 |
| `eqv?` | 比 symbol、數字、boolean（比身分） |
| `equal?` | 比結構（可以比 list） |

```racket
(eqv? 'a 'a)             ; => #t
(eqv? '(1 2) '(1 2))     ; => #f   different objects
(equal? '(1 2) '(1 2))   ; => #t
```

第 3 堂的 `test_pe`（p. 11）用 `equal?` 比較兩個直譯器的結果。

---

# Racket ↔ Clojure 對照

| 概念 | Racket | Clojure |
|---|---|---|
| 定義函式 | `(define (f x) ...)` | `(defn f [x] ...)` |
| 匿名函式 | `(lambda (x) ...)` | `(fn [x] ...)` / `#(...)` |
| 區域繫結 | `(let ([x 1]) ...)` | `(let [x 1] ...)` |
| 取首 / 取尾 | `car` / `cdr` | `first` / `rest` |
| 空判斷 | `(null? l)` | `(empty? l)` |
| 真假 | 只有 `#f` 為假 | `false` 與 `nil` 為假 |
| 資料型別 | 以 list 為主 | vector / map 為主 |
| 記錄型別 | `struct` | `defrecord` / map |
| pattern matching | `match`（內建於 `#lang racket`） | `core.match`（另一個函式庫） |

Clojure 練習：https://4clojure.oxal.org/

---

# 函數的命名原則

- CAR = "Contents of the Address Register"
- CDR = "Contents of the Decrement Register"
- Function Name should describe **the purpose**.
- mapcat vs flatMap

---

# S 表達式編輯 - formatting

* 正確的 formatting
* 括弧成對問題
  - 彩虹括弧
  - 括弧自動配對

![h:240px](diagrams/rainbow.png)

---

# S 表達式編輯 - IDE 輔助編輯 1

- 括弧編輯
  - 圍繞括弧、刪去括弧

---

# S 表達式編輯 - IDE 輔助編輯 2

- 在語法樹裡穿梭編輯
  - 移動元素
  - 刪除元素

---

# S 表達式編輯 - IDE 輔助編輯 3

- 交換 true/false branch

```racket
;; before
(if is-admin
    (show-dashboard)
    (show-login))

;; move the cursor to (show-dashboard), run one swap command
;; after
(if is-admin
    (show-login)
    (show-dashboard))
```

---

<!-- _class: lead -->

# 第 2 堂
## EoC 用到的 Racket；EOC Ch1.1–1.4（pp. 1–7）

<!--
講者備註：概念 13 個（Racket：struct、match、match*、quasiquote、body 內 define；
Ch1.1–1.4：concrete/abstract syntax、AST、struct 表示 AST、Prim 設計選擇、terminal/nonterminal、Program 節點、從文法寫 match、structural recursion）
停下來想 5 處（match 拆幾層、match* 順序、Prim 設計、(1.1) 是否屬於 LInt、is_Lint 第二例）
估計 48 分鐘：Racket 約 10 分 + Ch1.1–1.4 約 38 分
-->

---

# EOPL 與 EoC 的工具對照

| 用途 | EOPL（`#lang eopl`） | EoC（`#lang racket`） |
|---|---|---|
| 定義 AST 的節點 | `define-datatype` | `struct` |
| 拆解 AST | `cases` | `match` |
| concrete syntax → AST | SLLGEN 產生的 parser | `read-program`（支援程式碼） |
| 直譯器 | `value-of` | `interp_Lint`、`interp_Lvar`… |

沒修過 EOPL：只看右欄。

---

# `struct`

```racket
(struct Int (value) #:transparent)
(Int 8)                    ; => (Int 8)
(Int-value (Int 8))        ; => 8     field accessor
(Int? (Int 8))             ; => #t    predicate
```

* 一行定義，得到 constructor、accessor、predicate
* 不加 `#:transparent`，印出來只看到 `#<Int>`
* 課本的 AST struct 已定義在支援程式碼 `utilities.rkt`（p. 2 註 1）

---

<style scoped>pre { font-size: 17px; }</style>

# `match`：pattern 有哪幾種？

課本 p. 5：pattern variable、struct 名稱加欄位的 pattern、S-expression。可以巢狀，依序比對。

```racket
(struct Prim (op args) #:transparent)

(match '(+ 1 2) [(list op a b) op])          ; => '+   op is bound to '+
(match (Prim '- (list (Int 8)))
  [(Prim '- (list (Int n))) (- n)]           ; nested; n is bound to 8
  [_ 'other])                                ; => -8
```

**停下來想**：`cases` 一次只拆一層；第二個例子用 `cases` 要寫幾層？

---

# `match*`：一次比對兩個值

```racket
(define (both-int r1 r2)
  (match* (r1 r2)
    [((Int n1) (Int n2)) (+ n1 n2)]
    [(_ _)               'not-both-int]))

(both-int (Int 3) (Int 5))             ; => 8
(both-int (Int 3) (Prim 'read '()))    ; => 'not-both-int
```

第 3 堂的 `pe_add`、`pe_sub`（p. 10）就是這個寫法。

**停下來想**：兩個 clause 對調，`(both-int (Int 3) (Int 5))` 會得到什麼？

---

# quasiquote 與 body 內的 `define`

```racket
(define x 32)
`(+ 10 x)                        ; => '(+ 10 x)    same as quote
`(+ 10 ,x)                       ; => '(+ 10 32)   , plugs in a value
```

課本 p. 11 用 quasiquote 寫測試程式的輸入（第 3 堂會看到）。

```racket
(define (f e)
  (match e
    [(Prim '+ (list e1 e2))
     (define v1 (f e1))          ; define inside a clause, as in Figure 1.4 (p. 8)
     (define v2 (f e2))
     (+ v1 v2)]
    [(Int n) n]))
(f (Prim '+ (list (Int 10) (Int 32))))   ; => 42
```

---

<style scoped>pre { font-size: 16px; }</style>

# Ch1 的起點：從文字到 AST

| 名詞（p. 1） | 意思 |
|---|---|
| concrete syntax | 程式寫成文字的樣子 |
| abstract syntax tree（AST） | compiler 內部表示程式的方式 |
| parsing | concrete syntax → AST；課本不教，由支援程式碼的 `read-program` 處理（p. 212） |

```racket
(parse-program `(program () (+ 10 (- (+ 5 3)))))   ; S-expression form -> struct form
;; => (Program '() (Prim '+ (list (Int 10) (Prim '- (list (Prim '+ (list (Int 5) (Int 3))))))))
```


---

# 程式 (1.1) 的 AST

```
(+ (read) (- 8))

          +           ← root
        /   \
     read    -        ← read: leaf；-: internal node
             |
             8        ← leaf
```

課本 p. 2：

```racket
(struct Int (value))
(struct Prim (op args))     ; args: a list of 0, 1 or 2 children

(define ast1_1 (Prim '+ (list (Prim 'read '()) (Prim '- (list (Int 8))))))
```

---

# 一個 `Prim`，還是三個 struct？

課本 p. 2 考慮過另一種設計：`(struct Read ())`、`(struct Add (left right))`、`(struct Neg (value))`。

課本選一個 `Prim`：compiler 有很多地方對不同運算子用同一段程式碼處理，一個 struct 只要寫一次。

**停下來想**：
1. 上學期 `define-datatype` 的 `diff-exp`、`zero?-exp`，是哪一種設計？
2. 數 AST 有幾個節點：兩種設計各要寫幾個 clause？

---

# 文法：規則 (1.2)–(1.7)

課本 p. 3：這一章的語言叫 **LInt**，只有整數與算術運算。語言是程式的集合；集合無限，所以用**規則**描述。這本書用文法定義 abstract syntax。

```
exp ::= (Int int)            (1.2)
exp ::= (Prim 'read ())      (1.3)
exp ::= (Prim '- (exp))      (1.4)
exp ::= (Prim '+ (exp exp))  (1.6)
exp ::= (Prim '- (exp exp))  (1.7)
```

| 名詞 | 例子 |
|---|---|
| terminal（要原樣出現） | `Int`、`Prim`、`'read` |
| nonterminal | `exp`；`int` = −2⁶² 到 2⁶²−1 的整數 |

`int` 限 63 bits，對應 Racket 的 fixnum（p. 3）——fixnum 第 3 堂細講。

---

# 程式 (1.1) 屬於 LInt 嗎？

**停下來想**：用規則一步一步說明 `(+ (read) (- 8))` 是一個 `exp`。

<br>

課本 p. 4 的推導：

| 子樹 | 規則 |
|---|---|
| `(Int 8)` | (1.2) |
| `(Prim '- ((Int 8)))` | (1.4) |
| `(Prim 'read ())` | (1.3) |
| `(Prim '+ (… …))` | (1.6) |

`(* (read) 8)` 不在 LInt 裡：沒有規則處理 `*`（p. 4）。

---

# concrete syntax 與 abstract syntax

| | Figure 1.1：concrete | Figure 1.2：abstract |
|---|---|---|
| 整數 | `int` | `(Int int)` |
| 讀入 | `(read)` | `(Prim 'read ())` |
| 取負 | `(- exp)` | `(Prim '- (exp))` |
| 加 | `(+ exp exp)` | `(Prim '+ (exp exp))` |
| 減 | `(- exp exp)` | `(Prim '- (exp exp))` |
| 程式 | `LInt ::= exp` | `LInt ::= (Program '() exp)` |

（課本 p. 5）`Program` 的 `info` 目前是空 list，之後的章節用它存輔助資訊（p. 4）。

---

# concrete syntax 怎麼變成 abstract syntax？

兩者靠 parser 連起來：支援程式碼的 `read-program` 讀檔，parse 成 AST（p. 212）。parsing 只發生一次，之後的程式都只處理 AST。

![w:1150](diagrams/parse-pipeline.png)

| 步驟 | 誰做 | 出處 |
|---|---|---|
| 文字 → S-expression 形式的 AST | Racket 的 `read` | `utilities.rkt` 裡 `read-program` 的原始碼 |
| S-expression 形式 → struct 形式 | `parse-program` | A.2，p. 212 |

課本 p. 212 把 S-expression 形式也算作 AST 的一種表示。

<!--
圖的 Mermaid 原始碼：diagrams/parse-pipeline.mmd（用 mermaid-cli 轉成 PNG）
出處：A.2（p. 212）：read-program 把檔案 parse 成 AST；parse-program 把 S-expression 形式的 AST 轉成 struct 形式。
read-program 內部先用 Racket 的 read 讀檔，再呼叫 parse-program（utilities.rkt 原始碼，已查證）。
-->

---

<style scoped>table { font-size: 17px; } p, li { font-size: 22px; }</style>

# 從文法寫 `match`

課本 p. 6：先從文法找出要比對的是哪個 nonterminal，再確定 (1) 那個 nonterminal 的**每個 alternative 各有一個 clause**；(2) 每個 clause 的 pattern **對應該條規則的右手邊**。

`leaf` 比對的是 `exp`（Figure 1.2）。`exp` 有五個 alternative，所以 `match` 有五個 clause：

| `exp` 的右手邊 | `leaf` 的 pattern | body |
|---|---|---|
| `(Int int)` | `(Int n)` | `#t` |
| `(Prim 'read ())` | `(Prim 'read '())` | `#t` |
| `(Prim '- (exp))` | `(Prim '- (list e1))` | `#f` |
| `(Prim '+ (exp exp))` | `(Prim '+ (list e1 e2))` | `#f` |
| `(Prim '- (exp exp))` | `(Prim '- (list e1 e2))` | `#f` |

`(leaf (Int 8))` => `#t`；`(leaf (Prim '- (list (Int 8))))` => `#f`（p. 6）

從文法轉成 pattern 時，nonterminal（例如 `exp`）換成自己取名的 pattern variable（例如 `e1`、`e2`）。

---

<style scoped>pre { font-size: 16px; } p, li { font-size: 22px; }</style>

# structural recursion：`is_exp`

課本 p. 6：程式本身是遞迴的，一個 expression 常由更小的 expression 組成，所以處理整個程式最自然的方式是遞迴函式。

**定義**：一個函式如果 (1) 用一串**對應文法**的 `match` clause 定義，且 (2) 每個 clause 的 body **對每個子節點**做遞迴呼叫，就說它是用 structural recursion 定義的。

```racket
(define (is_exp ast)                       ; Figure 1.3, p. 7
  (match ast
    [(Int n) #t]
    [(Prim 'read '()) #t]
    [(Prim '- (list e)) (is_exp e)]
    [(Prim '+ (list e1 e2)) (and (is_exp e1) (is_exp e2))]
    [(Prim '- (list e1 e2)) (and (is_exp e1) (is_exp e2))]
    [else #f]))

(define (is_Lint ast)
  (match ast
    [(Program '() e) (is_exp e)]
    [else #f]))
```

課本 p. 6：一般來說，可以為文法裡的每個 nonterminal 寫一個遞迴函式來處理。

---

# 第二個例子為什麼是 `#f`？

```racket
(is_Lint (Program '() ast1_1))                        ; => #t

(is_Lint (Program '()
  (Prim '* (list (Prim 'read '())
                 (Prim '+ (list (Int 8)))))))         ; => #f
```

這個 AST 有兩個問題：`*` 沒有對應的規則；`+` 只有一個子節點。

**停下來想**：`is_exp` 是被哪一個問題擋下來的？`(Prim '+ (list (Int 8)))` 有沒有被檢查到？

---

# 第 2 堂回顧

1. AST 用 `struct` 表示；運算子共用一個 `Prim`（p. 2）
2. 文法定義 abstract syntax；屬於 LInt = 能用規則推出來（pp. 3–4）
3. 從文法寫 `match`：每個 alternative 一個 clause（p. 6）
4. structural recursion：對應文法的 `match` clause ＋ 每個 clause 對每個子節點遞迴呼叫（p. 6）

---

<!-- _class: lead -->

# 第 3 堂
## EOC Ch1.5–1.6（pp. 6–11）與開發環境

<!--
講者備註：概念 9 個（definitional interpreter、fixnum 與 bignum、fixnum 溢位、Racket BC 與 CS、unspecified vs trapped-error、read 的用途、compiler 正確性 (1.8)、partial evaluation、測試工具）
停下來想 4 處（-22、fixnum 實測、read、(+ 1 (+ (read) 1))）；估計 43 分鐘，餘裕留給 Docker 環境的現場問題
-->

---

# 語言的行為由誰定義？

課本 pp. 6–7：

- 程式的行為，由程式語言的**規格**定義（例如 Scheme 的 report、Racket 的 reference manual）
- 這本書用**直譯器**來定義每一個語言
- 被指定為語言定義的直譯器，叫做 **definitional interpreter**（Reynolds 1972）
- `interp_Lint` 是 structural recursion 的第二個例子：先 `match` 輸入的程式，再呼叫 `interp_exp`；
  `interp_exp` 對 LInt expression 的**每條文法規則各有一個 `match` clause**（p. 7）

---

<style scoped>pre { font-size: 15px; }</style>

# `interp_Lint`

課本 Figure 1.4（p. 8）：

```racket
(define (interp_exp e)
  (match e
    [(Int n) n]
    [(Prim 'read '())
     (define r (read))
     (cond [(fixnum? r) r]
           [else (error 'interp_exp "read expected an integer: ~v" r)])]
    [(Prim '- (list e))
     (define v (interp_exp e))
     (fx- 0 v)]
    [(Prim '+ (list e1 e2))
     (define v1 (interp_exp e1))
     (define v2 (interp_exp e2))
     (fx+ v1 v2)]
    [(Prim '- (list e1 e2))
     (define v1 (interp_exp e1))
     (define v2 (interp_exp e2))
     (fx- v1 v2)]))

(define (interp_Lint p)
  (match p
    [(Program '() e) (interp_exp e)]))
```

---

# `(+ 10 (- (+ 12 20)))` 等於多少？

課本 pp. 7–8：

```racket
(+ 10 32)                 ; => 42
;; concrete syntax above; the parsed abstract syntax is
;; (Program '() (Prim '+ (list (Int 10) (Int 32))))

(+ 10 (- (+ 12 20)))      ; => ?
```

**停下來想**：先手算，再到 REPL 驗證。

```racket
(interp_Lint (parse-program `(program () (+ 10 (- (+ 12 20))))))
```

<!-- 答案：-22（已實測） -->

---

# fixnum 是什麼？

**fixnum**：直接放在一個機器 word 裡、不在 heap 上配置記憶體的小整數。
超出範圍的整數叫 **bignum**，放在 heap 上，大小不限。

```racket
(fixnum? 42)              ; => #t
(fixnum? (expt 2 70))     ; => #f    a bignum
(+ (expt 2 70) 1)         ; => 1180591620717411303425   + switches to bignum
(exact-integer? (expt 2 70))  ; => #t   both are integers
```

為什麼範圍比 64 bits 小：動態型別的 runtime 要在執行期分辨「這個 word 是整數還是 pointer」，所以拿 word 最低的幾個 bit 當 **tag**，剩下的 bit 才給整數用。

| 誰 | 佔掉幾個 bit | fixnum 範圍 |
|---|---|---|
| Racket CS（你現在用的） | 3 | −2⁶⁰ ～ 2⁶⁰−1 |
| Racket BC（課本寫作時的版本） | 1 | −2⁶² ～ 2⁶²−1，即 p. 3 的 `int` 範圍 |

<!--
講者備註：其他語言的對照（學生問到時用）
- C：int64_t 沒有 tag，64 bits 全用。型別在編譯期就知道，執行期不必分辨。signed 溢位是 undefined behavior。
- Java：long 同樣 64 bits、沒有 tag；溢位依語言規格繞回（wraparound）。放進集合時包成 Long 物件，放在 heap 上，型別資訊在物件標頭。
- Clojure（JVM）：數字預設是 long。+ 溢位時丟 ArithmeticException；+' 溢位時升級成 BigInt（clojure.lang.BigInt）——和 fixnum/bignum 的分工相近，但沒有 tag bit。
- JavaScript：語言層的 number 是 IEEE double，另有 BigInt 型別。V8 引擎內部有 Smi（small integer），就是 fixnum 的同一個概念：
  64 位元上 Smi 是 32 bits；開啟 pointer compression 時是 31 bits（含正負號）。出處：v8.dev/blog/pointer-compression
判準：一個語言（或 runtime）的「小整數」上限比機器 word 少幾個 bit，那幾個 bit 就是被拿去當 tag 了。
口頭帶過：heap = 程式執行時動態配置記憶體的區域；pointer = 存著記憶體位址的值。
-->

---

<style scoped>pre { font-size: 14px; } p, li, td { font-size: 21px; }</style>

# fixnum 溢位：課本與你的 Racket

課本 p. 8：LInt 只支援 63-bit 整數，所以直譯器用 Racket 的 fixnum 運算（`fx+`、`fx-`）。
`n = 999999999999999999` 放得進 63 bits；`(+ (+ (+ n n) (+ n n)) (+ (+ n n) (+ n n)))` 會出錯。

| | 課本 p. 8 | 我的實測（Racket 8.10 CS） |
|---|---|---|
| 錯誤訊息 | `fx+: result is not a fixnum` | `fx+: fixnum overflow with arguments …` |
| 在哪一步出錯 | — | 第一個 `(+ n n)` |
| fixnum 上限 | 2⁶²−1（p. 3） | 2⁶⁰−1 |

```racket
(require racket/fixnum)
(most-positive-fixnum)                       ; => 1152921504606846975 = 2^60 - 1
(Int (- (expt 2 62) 1))                      ; => Int: contract violation, expected: fixnum?
(parse-program `(program () ,(expt 2 61)))   ; => match: no matching clause
```

`contract violation`：Racket 函式可宣告參數條件（contract）；支援程式碼規定 `Int` 的參數要是 `fixnum?`。原因見下一張。

**停下來想**：文法（p. 3）允許 2⁶²−1，直譯器和支援程式碼卻不收。依 p. 7，LInt 的定義以誰為準？

---

# Racket 的兩種實作：BC 與 CS

| | Racket BC | Racket CS |
|---|---|---|
| 名稱由來 | “before Chez”（或 “bytecode”） | 以 Chez Scheme 為核心編譯器與 runtime |
| 當預設實作的期間 | 到 7.9 版為止 | 8.0 版（2021 年 2 月）起 |
| `(system-type 'vm)` | `'racket` | `'chez-scheme` |
| 64 位元平台上的 fixnum | 63 bits | 61 bits |

```racket
(require racket/fixnum)
(system-type 'vm)                                ; => 'chez-scheme
(add1 (integer-length (most-positive-fixnum)))   ; => 61   bits, sign included
```

* 課本草稿從 2009 年起用於教學（p. xii），那時 Racket 只有 BC。
  我的解讀：p. 3 的「63 bits 對應 Racket 的 fixnum」描述的是 BC
* Chez Scheme 就是 p. xiv 提到、Dybvig 實作的 compiler，也是數位學習二的主題

<!--
出處：Racket Reference §1.5 Implementations（BC = before Chez / bytecode，到 7.9 為預設；CS 自 8.0 起為預設）；
Racket blog 2021-02-13「Racket v8.0」；Racket Reference numbers 一節：64 位元平台上 fixnum 為 61 或 63 bits，視實作而定；
system-type 文件：'vm 結果為 'racket 或 'chez-scheme。程式碼已在 Racket 8.10 CS 實測。
-->

---

# unspecified 與 trapped-error

課本 pp. 8–9 的約定：在 definitional interpreter 上執行某個程式時出錯——

| 錯誤種類 | 這個程式 | compiler 的義務 |
|---|---|---|
| trapped-error 以外的錯誤（例如 fixnum 溢位） | 意義是 unspecified | 沒有義務：可以不產生執行檔；產生了，執行檔做什麼都可以 |
| trapped-error | — | 必須產生執行檔，執行時回報錯誤：以 return code 255 結束 |

為什麼要在意：放進 `tests/` 的測試程式，直譯器要能正常算出結果。像前面第 61 張的溢位程式，直譯器自己就報錯，你的 compiler 產生的程式怎麼跑都不算錯，這個測試就判斷不了對錯。

---

# LInt 為什麼要有 `read`？

課本 p. 9：

- `read` 讓程式在執行時向使用者要一個整數
- 程式 (1.1) 輸入 50，結果是 42
- 加入 `read` 的理由：避免有人在**編譯時**直接執行直譯器，再產生只印出答案的程式
- 註 6：第一次開這門課時，真的有學生這樣做

**停下來想**：如果 LInt 沒有 `read`，最省事的「compiler」會長什麼樣？
它算不算一個正確的 compiler？

---

# compiler 正確的定義：圖 (1.8)

課本 p. 9：compiler 的工作，是把一個語言的程式翻成另一個語言的程式，而且輸出的程式行為要和輸入的程式相同。

```
          compile
   P1 ─────────────────▶ P2
    │                     │
    │ interp_L1(i)        │ interp_L2(i)
    │                     │
    └────────▶ o ◀────────┘
```

對 L1 的任何程式 P1，compiler 產生 L2 的程式 P2，
兩者在各自的直譯器上、餵相同的輸入 i，要得到相同的輸出 o。

為什麼要在意：每份作業的 `interp-tests` 檢查的就是這張圖，每個 pass 檢查一次（A.2，p. 211）。

---

# partial evaluation

課本 p. 9：1.6 的 compiler 把 LInt 翻成 LInt，輸出的程式可能比較有效率。它先把**不依賴任何輸入**的部分算掉，這叫 **partial evaluation**。

```racket
(+ (read) (- (+ 5 3)))
;; =>
(+ (read) -8)
```

Figure 1.5（下一頁）的分工（p. 10）：

| 函式 | 負責 |
|---|---|
| `pe_exp` | 對 `exp` 的 structural recursion |
| `pe_neg`、`pe_add`、`pe_sub` | 收到的是子節點 partial evaluate 後的結果：都是整數就算出來，否則建一個新的 AST 節點 |

---

<style scoped>pre { font-size: 15px; }</style>

# Figure 1.5：partial evaluator

課本 p. 10：

```racket
(define (pe_neg r)
  (match r
    [(Int n) (Int (fx- 0 n))]
    [else (Prim '- (list r))]))

(define (pe_add r1 r2)
  (match* (r1 r2)
    [((Int n1) (Int n2)) (Int (fx+ n1 n2))]
    [(_ _) (Prim '+ (list r1 r2))]))

(define (pe_sub r1 r2)
  (match* (r1 r2)
    [((Int n1) (Int n2)) (Int (fx- n1 n2))]
    [(_ _) (Prim '- (list r1 r2))]))

(define (pe_exp e)
  (match e
    [(Int n) (Int n)]
    [(Prim 'read '()) (Prim 'read '())]
    [(Prim '- (list e1)) (pe_neg (pe_exp e1))]
    [(Prim '+ (list e1 e2)) (pe_add (pe_exp e1) (pe_exp e2))]
    [(Prim '- (list e1 e2)) (pe_sub (pe_exp e1) (pe_exp e2))]))

(define (pe_Lint p)
  (match p
    [(Program '() e) (Program '() (pe_exp e))]))
```

---

<style scoped>pre { font-size: 17px; }</style>

# `(+ 1 (+ (read) 1))` 會變成什麼？

**停下來想**：用 Figure 1.5 手算 `pe_exp`。

```racket
(pe_exp (+ 1 (+ (read) 1)))      ; concrete syntax, for short
```

<br>

實測（Figure 1.5 的版本）：

```racket
;; => (Prim '+ (list (Int 1) (Prim '+ (list (Prim 'read '()) (Int 1)))))
```

| 版本 | 結果 |
|---|---|
| Figure 1.5 | `(+ 1 (+ (read) 1))`，原樣不動 |
| Exercise 2.10（p. 34，§2.11 challenge） | `(+ 2 (read))` |

challenge：課本的選做題，p. xii 說它們會指派給研究生。

---

# `test_pe`：用圖 (1.8) 測試

課本 p. 11：

```racket
(define (test_pe p)
  (assert "testing pe_Lint"
    (equal? (interp_Lint p) (interp_Lint (pe_Lint p)))))

(test_pe (parse-program `(program () (+ 10 (- (+ 5 3))))))
(test_pe (parse-program `(program () (+ 1 (+ 3 1)))))
(test_pe (parse-program `(program () (- (+ 3 (- 5))))))
```

- `parse-program`、`assert` 在 `utilities.rkt`（A.2，p. 212）
- `assert` 只在條件為假時印出訊息：三個測試都通過時，什麼都不會印
- 我用支援程式碼跑過這三個測試，都通過

---

# 支援程式碼的測試工具

Appendix A.1–A.2（pp. 211–212）：

| 工具 | 做什麼 |
|---|---|
| `interp-L*.rkt` | 每個語言的直譯器，例如 `interp-Lint.rkt`、`interp-Lvar.rkt`（A.1） |
| `interp-tests` | 執行每個 pass 與直譯器，檢查每個 pass 是否正確 |
| `compiler-tests` | 產生 `.s`、用 gcc 產生機器碼、執行，檢查輸出是否為 42 |
| `tests/` 目錄 | 檔名 = family 名稱 + `_` + 編號 + `.rkt`；有呼叫 `read` 的程式，附同名的 `.in` 檔當輸入 |

實際的 repo（`IUCompilerCourse/public-student-support-code`）：

```
tests/int_test_1.rkt   (+ (read) (- (+ 5 3)))
tests/int_test_1.in    50
tests/var_test_1.rkt   42
```

---

# 開發環境：兩部分各做什麼

| | 本機 Racket（DrRacket 或編輯器） | 課程 Docker image |
|---|---|---|
| 用途 | 寫程式、開 REPL 試東西、跑直譯器和各個 pass | 用 gcc 組譯 `.s`、連結 `runtime.c`、執行、評分 |
| 為什麼 | 純 Racket，在哪個作業系統都能跑 | System V calling convention，只有 Linux x86-64 上才可靠 |
| 什麼時候開始需要 | **第 1 週** | **第 2 週以後**（Ch2 開始產生 x86） |

兩者不是二選一：平常在本機開發，評分以 Docker 的結果為準。

---

<style scoped>p, li { font-size: 24px; }</style>

# 為什麼要用 Docker？

課本 p. xiii：

- 產生的組語依循 **System V calling convention**，在 Linux 或 macOS（Intel）上用 gcc 編譯時，能和 C 寫的 runtime 一起運作
- Windows 上的 gcc 用 Microsoft x64 calling convention，**不相容**；課本建議用 Linux 虛擬機

| 名詞 | 意思 |
|---|---|
| runtime | 支援程式碼裡的 `runtime.c`。例：x86 沒有 `read` 指令，你的 compiler 會改成呼叫裡面的 `read_int`（p. 31） |
| calling convention | 呼叫函式時的約定：參數放哪幾個暫存器、回傳值放哪裡（`rax`，p. 31）、哪些暫存器由誰保存 |

你產生的組語要呼叫 gcc 編出來的 `read_int`，雙方的約定必須一致；Windows 上的 gcc 用的是另一套。

---

<style scoped>p, li { font-size: 21px; }</style>

# 本週檢查清單與下週預告

**本週要完成：**

- [ ] 在自己的電腦裝好 Racket，DrRacket 可開啟，`#lang racket` 可執行
- [ ] 熟悉 DrRacket：在 Definitions 寫函式、按 Run、在 Interactions 試；把今天的 `interp_Lint` 與 `pe_Lint` 例子跑一次
- [ ] clone 支援程式碼：`github.com/IUCompilerCourse/public-student-support-code`
- [ ] 讀完 Ch1（pp. 1–11），Exercise 1.1 自己做一次

**下週（week 2）：Ch2.1–2.3**

- LVar：加上變數與 `let`
- x86Int 組語基礎
- 規劃從 LVar 到 x86 的 pass
- 課程 Docker image（linux/amd64）：公布名稱與啟動方式，在 Docker 裡跑一次 Figure 2.7，確認 exit code 是 42
  <!-- TODO：補上課程 Docker image 名稱與啟動指令 -->

---

<!-- _class: lead -->

# 問題時間

1. Email: laurence@replware.dev
2. Office Hour：每週五下課後（16:00 起），不用預約
3. 助教：待公布
4. 作業繳交：Moodle
