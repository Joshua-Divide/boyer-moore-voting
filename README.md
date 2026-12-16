# Boyer-Moore Majority Voting (General `K`)

Interactive visual study lab for **Boyer-Moore Majority Voting** and its **Misra-Gries Heavy Hitters** generalization for **any divisor `K ≥ 2`** (`> 50%`, `> 33.3%`, `> 25%`, `> 20%`, …, `> 100 / K %`), featuring physical vote-brick Candidate Thrones, live 3-Rule Priority Gate diagnostics, an annihilated `K`-tuple cancellation vault, synchronized Java code, and crisp 1:1 frequency threshold charts.

---

## 1. Problem Definition & Core Rules

Given an integer array `nums` of length $N$ and an integer divisor $K \ge 2$, find **all elements** that appear **strictly more than** $\lfloor N / K \rfloor$ times:

$$\text{freq}(x) > \left\lfloor \frac{N}{K} \right\rfloor \quad \Longleftrightarrow \quad \text{freq}(x) \ge \left\lfloor \frac{N}{K} \right\rfloor + 1$$

| Divisor `K` | Strict Threshold | Percentage | Max Winners (`K - 1`) | Implementation |
| :--- | :--- | :--- | :--- | :--- |
| **`K = 2`** | $> \lfloor N / 2 \rfloor$ | Strictly $> 50\%$ | At most **1** (`1` slot) | 2 scalar registers (`c1, n1`) |
| **`K = 3`** | $> \lfloor N / 3 \rfloor$ | Strictly $> 33.3\%$ | At most **2** (`2` slots) | 4 scalar registers (`c1..c2, n1..n2`) |
| **`K = 4`** | $> \lfloor N / 4 \rfloor$ | Strictly $> 25\%$ | At most **3** (`3` slots) | 6 scalar registers (`c1..c3, n1..n3`) |
| **`Any K ≥ 5`** | $> \lfloor N / K \rfloor$ | Strictly $> \frac{100}{K}\%$ | At most **`K - 1`** (`K - 1` slots) | Misra-Gries primitive `int[K - 1]` |

---

## 2. Is Pass 2 Verification Always Required? (Exact Conditions & Counterexamples)

**Short Answer:** You can skip Pass 2 **ONLY** when **`K = 2` AND the input guarantees a majority element exists**. In every other case, skipping Pass 2 produces wrong answers:

1. **`K = 2` with Guaranteed Majority → Pass 2 Skippable (1 Pass):**
   Because a true $> \lfloor N / 2 \rfloor$ winner is guaranteed to survive Pass 1 and there is only `1` slot, that sole survivor must be the winner.
2. **`K = 2` on General Arrays → Pass 2 Required:**
   - **Failing counterexample:** `nums = [1, 2, 3]` (threshold $> \lfloor 3 / 2 \rfloor = 1$).
   - `1` enters slot, `2` cancels `1` (`n1 = 0`), then `3` claims the empty slot (`c1 = 3, n1 = 1`). Skipping Pass 2 blindly returns `3`, even though `3` occurs only once ($1 \le 1$) and the true answer is `[]`.
3. **`K ≥ 3` (Even When 1 Winner Is Guaranteed) → Pass 2 ALWAYS Required:**
   - **Failing counterexample (`K = 3`):** `nums = [7, 7, 7, 7, 7, 7, 9, 9]` ($N = 8$, threshold $> \lfloor 8 / 3 \rfloor = 2$).
   - `7` fills Slot 1 (`c1 = 7, n1 = 6`), while `9` fills Slot 2 (`c2 = 9, n2 = 2`). Even with `n2 = 2 > 0`, `9` only occurs $2 \le 2$ times — skipping Pass 2 falsely outputs `[7, 9]` instead of `[7]`.

---

## 3. The 4 Fundamental Rules & Proofs

1. **Pigeonhole Limit Rule ($\le K - 1$ Winners):**
   If $K$ distinct elements each occurred $\ge \lfloor N / K \rfloor + 1$ times, their sum would be $K \cdot (\lfloor N / K \rfloor + 1) > N$ — impossible. Therefore **$K - 1$ candidate slots** always suffice.
   - *Strict `>` vs. Inclusive `≥`*: Exact ties (e.g., `[1, 2]` at exact $50\%$ or `[1, 2, 3, 4]` at exact $25\%$) allow up to $K$ tied elements; inclusive $\ge N / K$ requires $K$ slots ($K + 1$-way cancellation) instead of $K - 1$.
2. **$K$-Way Cancellation Conservation Theorem:**
   Whenever all $K - 1$ thrones are occupied and an outsider `x` matches none of them, we eliminate 1 copy of each of those $K$ mutually distinct elements. Total cancellations satisfy $\text{cancels} \le \lfloor N / K \rfloor$. Any true winner loses at most 1 copy per cancellation, so at least $1$ copy must remain after Pass 1.
3. **Strict Priority Order (`Match First → Claim Empty → K-Way Cancel`):**
   Always check whether `x` matches ANY active slot (`cnt[j] > 0`) BEFORE claiming a vacant slot (`cnt[j] == 0`). Checking empty slots first puts duplicate values in two slots and breaks the $K$-distinct invariant.
4. **Active Slot Guard (`cnt[j] > 0`):**
   Guard active checks with `cnt[j] > 0` instead of magic sentinels (`0` or `Integer.MIN_VALUE`) so arrays containing `0` or negative values never corrupt voting or Pass 2 verification.

---

## 4. Optimal Java Solutions (Minimal Constant Factors)

### `K = 2` (`> N / 2`, Safe 2-Pass; Skip Pass 2 Only When Guaranteed)
```java
class Solution {
    public List<Integer> majorityK2(int[] nums) {
        int c1 = 0, n1 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1) n1++;
            else if (n1 == 0) { c1 = x; n1 = 1; }
            else n1--;
        }
        List<Integer> ans = new ArrayList<>(1);
        if (n1 == 0) return ans;
        int f1 = 0;
        for (int x : nums) {
            if (x == c1) f1++;
        }
        if (f1 > nums.length / 2) ans.add(c1);
        return ans;
    }
}
```

### `K = 3` (`> N / 3`) — $\Theta(N)$ Time, $O(1)$ Space
```java
class Solution {
    public List<Integer> majorityK3(int[] nums) {
        int c1 = 0, n1 = 0, c2 = 0, n2 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1)      n1++;
            else if (n2 > 0 && x == c2) n2++;
            else if (n1 == 0)     { c1 = x; n1 = 1; }
            else if (n2 == 0)     { c2 = x; n2 = 1; }
            else                  { n1--; n2--; }
        }
        int f1 = 0, f2 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1)      f1++;
            else if (n2 > 0 && x == c2) f2++;
        }
        List<Integer> ans = new ArrayList<>(2);
        int threshold = nums.length / 3;
        if (n1 > 0 && f1 > threshold) ans.add(c1);
        if (n2 > 0 && f2 > threshold) ans.add(c2);
        return ans;
    }
}
```

### `K = 4` (`> N / 4`) — $\Theta(N)$ Time, $O(1)$ Space
```java
class Solution {
    public List<Integer> majorityK4(int[] nums) {
        int c1 = 0, n1 = 0, c2 = 0, n2 = 0, c3 = 0, n3 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1)      n1++;
            else if (n2 > 0 && x == c2) n2++;
            else if (n3 > 0 && x == c3) n3++;
            else if (n1 == 0)     { c1 = x; n1 = 1; }
            else if (n2 == 0)     { c2 = x; n2 = 1; }
            else if (n3 == 0)     { c3 = x; n3 = 1; }
            else                  { n1--; n2--; n3--; }
        }
        int f1 = 0, f2 = 0, f3 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1)      f1++;
            else if (n2 > 0 && x == c2) f2++;
            else if (n3 > 0 && x == c3) f3++;
        }
        List<Integer> ans = new ArrayList<>(3);
        int threshold = nums.length / 4;
        if (n1 > 0 && f1 > threshold) ans.add(c1);
        if (n2 > 0 && f2 > threshold) ans.add(c2);
        if (n3 > 0 && f3 > threshold) ans.add(c3);
        return ans;
    }
}
```

### `General K` (Misra-Gries `> N / K`) — $O(N \cdot K)$ Time, $O(K)$ Space
```java
class Solution {
    public List<Integer> majorityK(int[] nums, int k) {
        int slots = k - 1;
        int[] cand = new int[slots];
        int[] cnt  = new int[slots];
        for (int x : nums) {
            int match = -1, empty = -1;
            for (int j = 0; j < slots; j++) {
                if (cnt[j] > 0 && cand[j] == x) { match = j; break; }
                if (cnt[j] == 0 && empty == -1) empty = j;
            }
            if (match != -1)      cnt[match]++;
            else if (empty != -1) { cand[empty] = x; cnt[empty] = 1; }
            else for (int j = 0; j < slots; j++) cnt[j]--;
        }
        int[] freq = new int[slots];
        for (int x : nums) {
            for (int j = 0; j < slots; j++) {
                if (cnt[j] > 0 && cand[j] == x) { freq[j]++; break; }
            }
        }
        List<Integer> ans = new ArrayList<>(slots);
        int threshold = nums.length / k;
        for (int j = 0; j < slots; j++) {
            if (cnt[j] > 0 && freq[j] > threshold) ans.add(cand[j]);
        }
        return ans;
    }
}
```

---

## 5. Mathematical Profile & Constant-Factor Analysis

| Method | Best Time | Average Time | Worst Time | Aux Space | Constant Factors |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Boyer-Moore `K = 2`** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(N)$ | $O(1)$ | 2 scalar CPU registers; 1 pass if majority guaranteed, 2 otherwise |
| **Boyer-Moore `K = 3`** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(N)$ | $O(1)$ | 4 scalar registers; zero heap allocation; sequential L1 streaming |
| **Boyer-Moore `K = 4`** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(N)$ | $O(1)$ | 6 scalar registers; avoids array bounds checks & boxing |
| **Misra-Gries `General K`** | $\Theta(N)$ | $O(N \cdot K)$ | $O(N \cdot K)$ | $O(K)$ | Primitive `int[K-1]` fits in 1 L1 cache line for $K \le 17$; beats `HashMap` 5–10× |
| **HashMap Frequency** | $\Theta(N)$ | $\Theta(N)$ | $O(N^2)$ hash | $O(U)$ | High overhead: `Integer` boxing, hash collisions, GC pressure |
| **Sort + Run Scan** | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $O(\log N)$ | Mutates input array; cannot stream |

---

## 6. Keyboard Shortcuts & Local Launch

- `Space`: Play / Pause
- `←` / `→`: Step backward / forward
- `R`: Reset to step 1
- `End`: Jump to final verdict
- `D`: Roll Dice for a fresh random array matching active `K`
- `S`: Open wide Input Array & `K` Scenario Studio modal
- `N`: Open wide Notes, Pass-2 Proof & Telemetry modal
- `Esc`: Close open modals

```bash
git clone https://github.com/Joshua-Divide/boyer-moore-voting.git
cd boyer-moore-voting
# Open index.html directly in any modern browser
```
