# Vibe Coding 紀錄(必繳)

> 規則:可以請 AI 幫忙,但每一次「採用」AI 的程式碼,都要在這裡留下紀錄。
> 課堂上老師會隨機指一行程式請你解釋——說不出來的那一關不計分。

## 使用的 AI 工具
- 例:GitHub Copilot / ChatGPT / Claude / Gemini

---

## 紀錄 1
- **關卡**:L1 sum_scores / average
- **我的 Prompt**:
  ```
  請完成 sum_scores(int a[], int n)：使用 for 迴圈加總陣列元素並回傳總和。
  請完成 average(int sum, int n)：n 為 0 時回傳 0.0，否則正確計算浮點數平均。
  使用標準 C，不使用數學函式庫或全域變數，保留原本函式名稱與參數。
  並說明兩個函式、for 迴圈的三個部分，以及 sum / n 和 (double)sum / n 的差異，
  再提供至少三組測試案例，包含 n = 0。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有再修改 AI 提供的程式；`sum_scores` 初始化總和為 0，再用 for 迴圈逐一加上陣列元素。`average` 先處理 n 為 0 的情況，避免除以 0，再將 sum 轉成 double 後計算平均。
- **我用自己的話解釋這段程式**: `sum_scores` 的 for 迴圈從索引 0 開始，只要索引小於 n 就繼續，每次執行後索引加 1；迴圈中把目前元素加到 sum，最後回傳總和。`average` 在 n 是 0 時回傳 0.0，否則用 `(double)sum / n` 計算平均。若直接寫 `sum / n`，兩個整數會做整數除法，例如 7 / 2 得到 3；先轉成 double 後才會得到 3.5。

---

## 紀錄 2
- **關卡**:L2 grade_letter
- **我的 Prompt**:
  ```
  請完成 char grade_letter(int score)，依照分數回傳等第：90–100 為 A、80–89 為 B、
  70–79 為 C、60–69 為 D、0–59 為 F，其他分數回傳 '?'。
  必須使用 if / else if，不使用 switch 或陣列，保留原本函式名稱與參數。
  請解釋條件判斷順序、>=、<=、&&、char 字元的單引號，以及 return 的作用，
  並提供 59、60、89、90、100、101 等邊界測試。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有再修改 AI 提供的程式；使用 if / else if 依序檢查各個分數範圍，無效分數則回傳 '?'。
- **我用自己的話解釋這段程式**: 條件由上往下依序判斷，第一個成立的分支就會執行並回傳等第，不會再檢查後面的條件。`>=` 是大於或等於，`<=` 是小於或等於，`&&` 表示左右兩個條件都成立。回傳的 A、B 等是單一字元，所以用單引號；`return` 會立刻結束函式並把結果交回呼叫處。分數 59、60、89、90、100 分別回傳 F、D、B、A、A；101 超出有效範圍，回傳 '?'。

---

## 紀錄 3
- **關卡**:L3 count_pass / min_max
- **我的 Prompt**:
  ```
  請完成 count_pass(int a[], int n)，用 for 和 if 計算陣列中大於或等於 60 的元素數量並回傳。
  請完成 min_max(int a[], int n, int *min, int *max)，以陣列第一個元素初始化最小值和最大值，
  再用迴圈更新，並處理 n <= 0 的情況。不可用全域變數、排序或額外陣列，保留原函式介面。
  請解釋 int *min 與 int min、&min_value、*min = a[0]、傳址圖示和同時修改兩個外部變數，
  並提供至少三組測試案例。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有再修改 AI 提供的程式；`count_pass` 逐一檢查元素並累計及格數。`min_max` 在 n <= 0 時直接返回，否則以第一個元素初始化，再逐一比較更新最小值和最大值。
- **我用自己的話解釋這段程式**: `int min` 是一個整數變數，函式拿到它的值；`int *min` 是指向整數的指標，裡面存放整數所在的記憶體位址。呼叫 `min_max(a, n, &min_value, &max_value)` 時，`&` 取得兩個變數的位址。`*min = a[0]` 是沿著指標找到呼叫端的變數，將第一個陣列元素寫進去；最大值同理。示意：`min_max` 的 `min` 指標 ──存著位址──> 呼叫端的 `min_value`；`max` 指標 ──存著位址──> 呼叫端的 `max_value`。因為兩個指標各自指向一個外部變數，函式可以同時修改兩個值。陣列為空或 n <= 0 時沒有可比較的元素，因此函式直接返回，輸出變數維持呼叫前的值。測試：`count_pass({78,92,55,61,88}, 5) == 4`；`count_pass({59,60,100}, 3) == 2`；`count_pass({42}, 1) == 0`；`min_max({78,92,55,61,88}, 5)` 得到 min=55、max=92；`min_max(a, 0, &min_value, &max_value)` 不讀取空陣列並保留輸出值。

---

## 紀錄 4
- **關卡**:L4 swap_by_value / swap
- **我的 Prompt**:
  ```
  保留 swap_by_value(int x, int y) 不變，並完成 swap(int *x, int *y)，
  使用指標和暫存變數交換呼叫端的兩個整數，不使用全域變數或 XOR Swap。
  請說明 Pass by Value、為什麼 swap_by_value 不會修改外部變數、
  int *x / int *y、&a 與 *x 的關係，並用記憶體示意圖比較兩種方式。
  說明 C 語言仍是 Pass by Value（傳指標時複製位址），並提供實際執行結果。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有修改原本的 `swap_by_value`；`swap` 使用區域變數 `temp` 暫存 `*x`，再透過指標所指向的位址交換兩個值。
- **我用自己的話解釋這段程式**: C 語言的參數都是 Pass by Value。`swap_by_value(x, y)` 會把 x、y 的值複製到函式的區域參數，交換的是複本，所以 `main` 的變數不變。`swap(&a, &b)` 傳入的是 a、b 的位址；`int *x` 和 `int *y` 是接收位址的指標，`*x`、`*y` 則是透過位址讀寫呼叫端的值。指標本身仍以值傳遞，只是複製的內容是位址。

  ```text
  傳值：main 的 x[1]  --複製數值-->  函式的 x[1]（不同變數）
        main 的 y[2]  --複製數值-->  函式的 y[2]（不同變數）

  傳址：函式的 x 指標 --保存位址--> main 的 x[1]
        函式的 y 指標 --保存位址--> main 的 y[2]
        對 *x、*y 寫入會改到 main 的 x、y
  ```

  實際測試 `x=1, y=2`：呼叫 `swap_by_value(x, y)` 後仍是 `x=1, y=2`；再呼叫 `swap(&x, &y)` 後變成 `x=2, y=1`。用主程式範例首尾分數 78 和 88 測試時，傳值後仍為 `x=78, y=88`，傳址後為 `x=88, y=78`。

---

## 紀錄 5
- **關卡**:L5 bubble_sort
- **我的 Prompt**:
  ```
  請完成 void bubble_sort(int a[], int n)，使用兩層 for 迴圈，相鄰元素若前者較大就呼叫
  swap(&a[j], &a[j + 1])，由小到大排序。不可用 qsort、排序函式庫或額外陣列。
  請解釋外層與內層迴圈、內層上限 n - 1 - i、用具體陣列展示比較和交換，
  說明 O(n^2)，並測試空陣列、單一元素、已排序和反向排序。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有再修改 AI 提供的程式；先處理 n <= 1 的情況，接著使用兩層迴圈比較相鄰元素，前者較大時呼叫 `swap` 交換。
- **我用自己的話解釋這段程式**: 外層迴圈控制排序輪數；每一輪內層迴圈從頭比較相鄰元素，若左邊較大就用 `swap` 交換。每一輪結束後，尚未排序部分中最大的值會移到最右側，因此內層只需跑到 `n - 1 - i`，不必再比較已就位的尾端元素。以 `{5,1,4,2}` 為例：第一輪比較 5 和 1 後成 `{1,5,4,2}`，比較 5 和 4 後成 `{1,4,5,2}`，比較 5 和 2 後成 `{1,4,2,5}`；第二輪比較 1 和 4 不交換，接著 4 和 2 交換成 `{1,2,4,5}`；第三輪比較 1 和 2 不交換，排序完成。最壞情況需要約 `(n-1)+(n-2)+...+1` 次比較，因此時間複雜度為 O(n²)。測試應涵蓋空陣列（不做任何存取）、單一元素（保持不變）、已排序陣列（保持順序）和反向陣列（排序成遞增）。

---

## 紀錄 6
- **關卡**:B1 curve
- **我的 Prompt**:
  ```
  請使用標準 C 完成 int curve(int score)，依 sqrt(score) * 10 計算調整分數，
  使用 math.h 的 sqrt()，最後回傳 int。請處理負數並說明設計。
  請逐行說明 sqrt() 的 double 回傳型別、int 與 double、(int) 轉型和小數如何處理，
  提供完整 main() 測試程式，並說明 GCC 如何連結數學函式庫。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有再修改 AI 提供的函式；負分時回傳 -1 作為無效輸入標記，非負分則轉成 double 計算平方根，乘以 10 後轉回 int。也在 Makefile 的主程式連結命令加上 `-lm`。
- **我用自己的話解釋這段程式**: `#include <math.h>` 提供 `sqrt()` 的宣告。負數沒有實數平方根，所以函式以 -1 表示輸入無效。`sqrt()` 接收並回傳 double；`(double)score` 明確將整數轉成浮點數，讓平方根運算保留小數。計算結果乘以 `10.0` 後，`(int)` 將 double 轉成 int，會直接捨去小數部分而不是四捨五入，例如 50 分得到約 70.71，回傳 70。編譯時要把 `-lm` 放在來源檔或物件檔之後，例如 `gcc -std=c99 -Wall -Isrc -o test_curve test_curve.c src/grade.c -lm`。

  以下是完整的測試程式：

  ```c
  #include <stdio.h>
  #include "grade.h"

  int main(void)
  {
      int scores[] = {0, 25, 36, 64, 81, 100, 50, -1};
      int expected[] = {0, 50, 60, 80, 90, 100, 70, -1};
      int i;

      for (i = 0; i < 8; i++) {
          int result = curve(scores[i]);
          printf("curve(%d) = %d\n", scores[i], result);
          if (result != expected[i]) {
              return 1;
          }
      }

      return 0;
  }
  ```

---

## 紀錄 7
- **關卡**:B5 bubble_sort_count
- **我的 Prompt**:
  ```
  請使用標準 C 完成 void bubble_sort_count(int a[], int n, int *swaps)，用兩層 for 迴圈
  以 Bubble Sort 由小到大排序；a[j] > a[j + 1] 時交換並將次數加 1。
  用 *swaps 回傳次數，函式回傳型別維持 void；n <= 0 時不可存取陣列，
  並且無交換時要回傳 0 次。請逐行解釋、說明傳值和傳址、&swap_count、
  *swaps = 0、(*swaps)++，連結 Level 3 min_max 的指標用法，並提供完整 main() 測試程式。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有再修改 AI 提供的程式；先將 `*swaps` 設為 0，再處理 n <= 0，否則執行泡沫排序。每次呼叫 `swap()` 後用 `(*swaps)++` 累加。
- **我用自己的話解釋這段程式**: `int *swaps` 是指向呼叫端整數的指標。呼叫 `bubble_sort_count(a, n, &swap_count)` 時，`&swap_count` 取得變數的位址，函式因此能把統計結果寫回去。`*swaps = 0` 透過位址將呼叫端計數器初始化為 0；`(*swaps)++` 取得該整數並加 1，括號確保遞增的是所指向的數值。C 的參數仍是傳值，函式收到的是位址的複本，但透過複製的位址解參考仍能修改原變數。這和 L3 `min_max()` 用兩個指標將最小、最大值寫回呼叫端是相同的傳址概念。當 n <= 0 時先將計數設為 0 再返回，不會讀取陣列。

  以下是完整的測試程式：

  ```c
  #include <stddef.h>
  #include <stdio.h>
  #include "grade.h"

  static int check_case(int a[], int n, const int expected[],
                        int expected_swaps)
  {
      int swap_count = -1;
      int i;

      bubble_sort_count(a, n, &swap_count);
      if (swap_count != expected_swaps) {
          return 0;
      }
      for (i = 0; i < n; i++) {
          if (a[i] != expected[i]) {
              return 0;
          }
      }
      return 1;
  }

  int main(void)
  {
      int example[] = {5, 3, 8, 2};
      const int example_sorted[] = {2, 3, 5, 8};
      int sorted[] = {1, 2, 3};
      const int sorted_expected[] = {1, 2, 3};
      int reversed[] = {3, 2, 1};
      const int reversed_expected[] = {1, 2, 3};
      int one[] = {10};
      const int one_expected[] = {10};
      int *empty = NULL;
      int swap_count = -1;

      if (!check_case(example, 4, example_sorted, 4) ||
          !check_case(sorted, 3, sorted_expected, 0) ||
          !check_case(reversed, 3, reversed_expected, 3) ||
          !check_case(one, 1, one_expected, 0)) {
          return 1;
      }
      bubble_sort_count(empty, 0, &swap_count);
      if (swap_count != 0) {
          return 1;
      }
      bubble_sort_count(empty, -1, &swap_count);
      if (swap_count != 0) {
          return 1;
      }

      puts("All bubble_sort_count tests passed.");
      return 0;
  }
  ```

---

## 紀錄 8
- **關卡**:B7 bubble_sort_optimized
- **我的 Prompt**:
  ```
  請使用標準 C 完成 void bubble_sort_optimized(int a[], int n,
  int *swaps, int *rounds)，以 swapped 旗標實作遞增泡沫排序。
  每輪開始將 swapped 歸零；發生交換時呼叫 swap()、累加 swaps 並設定旗標；
  每輪結束累加 rounds，若沒有交換就 break。n <= 0 不可讀取陣列，計數器都要初始化。
  請解釋程式、旗標、break、計數器與 B5 效能差異，逐輪示範比較，並提供完整 main() 測試程式。
  ```
- **AI 給的程式有沒有直接能用?** 能
- **我修改了什麼?** 我沒有再修改 AI 提供的程式；函式開始先將交換次數和輪數設為 0，n <= 0 時直接返回。每輪重新設定 `swapped`，完成內層比較後增加輪數，若整輪沒有交換便 `break`。
- **我用自己的話解釋這段程式**: `swapped` 表示目前這一輪有沒有交換；每輪開始設為 0，避免上一輪的結果影響本輪。如果交換，就呼叫 `swap()`、增加 `(*swaps)`，並將旗標設為 1。內層迴圈完成後增加 `(*rounds)`；若旗標仍為 0，代表所有相鄰元素都符合遞增順序，所以用 `break` 結束外層排序。交換次數是實際交換的總量，輪數是外層實際完成的趟數，兩者代表不同事情。B5 在 n > 1 時固定跑 n - 1 輪；B7 在已排序陣列上只跑一輪，因此最佳情況由 O(n²) 降為 O(n)，最壞情況仍是 O(n²)。例如 `{1,3,2,4,5}` 第一輪比較相鄰值，只交換 3 和 2，變成 `{1,2,3,4,5}`，交換數為 1；第二輪沒有交換，輪數加到 2 後提早結束。已排序 `{1,2,3,4,5}` 的 B5/B7 交換數皆為 0，但 B5 跑 4 輪、B7 只跑 1 輪；反向 `{5,4,3,2,1}` 兩者都需 4 輪及 10 次交換。

  以下程式以同一組輸入分別測試 B5 和 B7，並檢查排序結果與計數：

  ```c
  #include <stdio.h>
  #include "grade.h"

  static int check_case(const char *name, const int input[], int n,
                        int expected_swaps, int expected_rounds)
  {
      int basic[MAX_N], optimized[MAX_N];
      int basic_swaps = -1, optimized_swaps = -1, rounds = -1;
      int i;

      for (i = 0; i < n; i++) {
          basic[i] = input[i];
          optimized[i] = input[i];
      }
      bubble_sort_count(basic, n, &basic_swaps);
      bubble_sort_optimized(optimized, n, &optimized_swaps, &rounds);

      if (basic_swaps != expected_swaps ||
          optimized_swaps != expected_swaps ||
          rounds != expected_rounds) {
          return 0;
      }
      for (i = 0; i < n; i++) {
          if (basic[i] != optimized[i] ||
              (i > 0 && optimized[i - 1] > optimized[i])) {
              return 0;
          }
      }

      printf("%s: B5 swaps=%d rounds=%d; B7 swaps=%d rounds=%d\n",
             name, basic_swaps, n > 1 ? n - 1 : 0,
             optimized_swaps, rounds);
      return 1;
  }

  int main(void)
  {
      const int sorted[] = {1, 2, 3, 4, 5};
      const int reversed[] = {5, 4, 3, 2, 1};
      const int partial[] = {1, 3, 2, 4, 5};
      const int one[] = {10};
      const int *empty = NULL;

      if (!check_case("sorted", sorted, 5, 0, 1) ||
          !check_case("reversed", reversed, 5, 10, 4) ||
          !check_case("partial", partial, 5, 1, 2) ||
          !check_case("one element", one, 1, 0, 0) ||
          !check_case("empty", empty, 0, 0, 0) ||
          !check_case("negative n", empty, -1, 0, 0)) {
          return 1;
      }

      return 0;
  }
  ```

---

## 反思題(全部完成後回答)
1. `average()` 裡如果寫 `sum / n`,`average(7, 2)` 會得到多少?為什麼?
   答：會得到 `3`。`sum` 和 `n` 都是整數，整數除法會捨去小數部分。
2. 網頁上「傳值交換後」與「傳址交換後」的結果有何不同?用「複本」和「地址」兩個詞解釋。
   答：傳值時函式交換的是參數的複本，所以 `main` 裡的變數不變；傳址時傳入變數的地址，函式透過地址修改原本的值，因此呼叫端看到的兩個值會交換。
3. `min_max()` 為什麼要用指標參數,而不是用 `return`?
   答：`min_max()` 要同時把最小值和最大值兩個結果交回呼叫端，而一般 `return` 一次只能直接回傳一個值。使用兩個指標參數，就能分別把結果寫入呼叫端提供的變數。
4. 泡沫排序內層迴圈的上限為什麼可以是 `n - 1 - i`?
   答：每完成一輪外層迴圈，未排序部分最大的元素就會移到目前最右端，尾端已有 `i` 個元素排好。因此內層只需比較到 `n - 1 - i`，既不會越界，也不必重複比較已排序的元素。
