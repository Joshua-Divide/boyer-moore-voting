# Boyer-Moore Majority Voting (`K = 2, 3, 4` & General `K`)

Interactive visual study lab for **Boyer-Moore Majority Voting** and its **Misra-Gries Heavy Hitters** generalization (**LeetCode 169**, **LeetCode 229**, **Quarter Majority `> 25%`**, and **Arbitrary `K`**), featuring synchronized Java code, live 3-Rule Priority Gate diagnostics, an annihilated `K`-tuple cancellation vault, and crisp 1:1 frequency threshold charts.

---

## 1. Problem Definition & Core Rules

Given an integer array `nums` of length $N$ and an integer divisor $K \ge 2$, find **all elements** that appear **strictly more than** $\lfloor N / K \rfloor$ times:

$$\text{freq}(x) > \left\lfloor \frac{N}{K} \right\rfloor \quad \Longleftrightarrow \quad \text{freq}(x) \ge \left\lfloor \frac{N}{K} \right\rfloor + 1$$

| Mode | Threshold | Percentage | Max Winners (`K - 1`) | LeetCode / Reference |
| :--- | :--- | :--- | :--- | :--- |
| **`K = 2`** | $> \lfloor N / 2 \rfloor$ | Strictly $> 50\%$ | At most **1** (`1` slot) | LC 169: Majority Element |
| **`K = 3`** | $> \lfloor N / 3 \rfloor$ | Strictly $> 33.3\%$ | At most **2** (`2` slots) | LC 229: Majority Element II |
| **`K = 4`** | $> \lfloor N / 4 \rfloor$ | Strictly $> 25\%$ | At most **3** (`3` slots) | Quarter Majority (Unsorted) |
| **`General K`** | $> \lfloor N / K \rfloor$ | Strictly $> \frac{100}{K}\%$ | At most **`K - 1`** (`K - 1` slots) | Misra-Gries (1982) |

### The 4 Fundamental Rules & Regulations

1. **Pigeonhole Limit Rule ($\le K - 1$ Winners):**
   Suppose $K$ distinct elements each occurred strictly more than $\lfloor N / K \rfloor$ times (at least $\lfloor N / K \rfloor + 1$ times each). Their combined count would be:
   $$K \cdot \left(\left\lfloor \frac{N}{K} \right\rfloor + 1\right) > K \cdot \frac{N}{K} = N$$
   That contradicts the array having only $N$ elements. Thus, **at most $K - 1$ winners** can exist, so **$K - 1$ candidate slots** always suffice.

   > **Strict `>` vs. Inclusive `≥` Boundary Rule:** If a problem asks for *at least* $50\%$ ($\ge N/2$) or *at least* $25\%$ ($\ge N/4$), up to **$K$** distinct elements can tie (e.g., `[1, 2]` has two $50\%$ elements; `[1, 2, 3, 4]` has four $25\%$ elements). Inclusive $\ge N/K$ requires **$K$ slots** ($K+1$-way cancellation) instead of $K - 1$.

2. **The $K$-Way Cancellation Conservation Theorem:**
   Whenever all $K - 1$ candidate slots are occupied and a new element $x$ matches none of them, we hold **$K$ mutually distinct elements** `(cand[0], …, cand[K-2], x)`. Decrementing all $K - 1$ counters and discarding $x$ removes one $K$-tuple of distinct items.
   - Because each cancellation consumes $K$ elements, total cancellations satisfy $\text{cancels} \le \lfloor N / K \rfloor$.
   - Any true majority element $w$ appears $\ge \lfloor N / K \rfloor + 1$ times and loses **at most 1 copy** per cancellation:
     $$\text{remaining}(w) \ge \text{freq}(w) - \text{cancels} \ge \left(\left\lfloor \frac{N}{K} \right\rfloor + 1\right) - \left\lfloor \frac{N}{K} \right\rfloor = 1$$
   - Therefore, **every true $> \lfloor N/K \rfloor$ winner is guaranteed to survive Pass 1 inside one of the $K - 1$ slots**.

3. **Strict Priority Order Rule (`Match → Empty → Cancel`):**
   When processing `x` in Pass 1, you **must** check rules in this exact order:
   1. **Match first:** Does `x` match an active slot (`cnt[j] > 0 && cand[j] == x`)? Increment `cnt[j]++` and stop.
   2. **Claim empty second:** Only if no active slot matched, find a vacant slot (`cnt[j] == 0`), set `cand[j] = x; cnt[j] = 1`, and stop.
   3. **$K$-way cancel third:** Only if all $K - 1$ slots are full and distinct from `x`, decrement every `cnt[j]--`.

   *Why?* Checking `cnt[j] == 0` before checking all active matches allows the same value to occupy **two slots simultaneously**, destroying the $K$-distinct cancellation invariant.

4. **Mandatory Pass 2 Verification Rule (False-Positive Trap) & Active Guard:**
   - Surviving Pass 1 is **necessary, not sufficient** (e.g., for $K=2$ on `[1, 2, 3]`, `3` survives with count `1` even though $1 \le \lfloor 3/2 \rfloor = 1$).
   - Pass 2 can **only** be skipped when a majority is explicitly guaranteed (e.g., LC 169 for $K = 2$). For $K \ge 3$ and unguaranteed inputs, Pass 2 is **mandatory**.
   - Guard candidate comparisons with `cnt[j] > 0` instead of magic sentinel values (`0` or `Integer.MIN_VALUE`) so valid inputs containing `0` or `Integer.MIN_VALUE` never corrupt voting or get tallied from vacant slots.

---

## 2. Optimal Java Solutions (Minimal Constant Factors)

### Method 1: `K = 2` (`> 50%`, LC 169 + Safe Verification) — $\Theta(N)$ Time, $O(1)$ Space
```java
class Solution {
    public List<Integer> majorityElementK2(int[] nums) {
        int c1 = 0, n1 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1) {
                n1++;
            } else if (n1 == 0) {
                c1 = x;
                n1 = 1;
            } else {
                n1--;
            }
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

### Method 2: `K = 3` (`> 33.3%`, LC 229) — $\Theta(N)$ Time, $O(1)$ Space
```java
class Solution {
    public List<Integer> majorityElement(int[] nums) {
        int c1 = 0, n1 = 0;
        int c2 = 0, n2 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1)      n1++;
            else if (n2 > 0 && x == c2) n2++;
            else if (n1 == 0)           { c1 = x; n1 = 1; }
            else if (n2 == 0)           { c2 = x; n2 = 1; }
            else                        { n1--; n2--; }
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

### Method 3: `K = 4` (`> 25%`, Quarter Majority) — $\Theta(N)$ Time, $O(1)$ Space
```java
class Solution {
    public List<Integer> majorityElementK4(int[] nums) {
        int c1 = 0, n1 = 0, c2 = 0, n2 = 0, c3 = 0, n3 = 0;
        for (int x : nums) {
            if (n1 > 0 && x == c1)      n1++;
            else if (n2 > 0 && x == c2) n2++;
            else if (n3 > 0 && x == c3) n3++;
            else if (n1 == 0)           { c1 = x; n1 = 1; }
            else if (n2 == 0)           { c2 = x; n2 = 1; }
            else if (n3 == 0)           { c3 = x; n3 = 1; }
            else                        { n1--; n2--; n3--; }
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

### Method 4: `General K` (Misra-Gries `> N/K`) — $O(N \cdot K)$ Time, $O(K)$ Space
```java
class Solution {
    public List<Integer> majorityElementK(int[] nums, int k) {
        int slots = k - 1;
        int[] cand = new int[slots];
        int[] cnt  = new int[slots];
        for (int x : nums) {
            int match = -1, empty = -1;
            for (int j = 0; j < slots; j++) {
                if (cnt[j] > 0 && cand[j] == x) { match = j; break; }
                if (cnt[j] == 0 && empty == -1) empty = j;
            }
            if (match != -1)       cnt[match]++;
            else if (empty != -1)  { cand[empty] = x; cnt[empty] = 1; }
            else                   for (int j = 0; j < slots; j++) cnt[j]--;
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

## 3. Mathematical Profile & Constant-Factor Analysis

| Method | Best Time | Average Time | Worst Time | Aux Space | Constant-Factor Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Boyer-Moore `K = 2`** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(N)$ | $O(1)$ | 2 scalar CPU registers; 1 pass if guaranteed (LC 169), 2 passes otherwise |
| **Boyer-Moore `K = 3`** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(N)$ | $O(1)$ | 4 scalar registers; zero heap allocation; sequential L1 streaming |
| **Boyer-Moore `K = 4`** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(N)$ | $O(1)$ | 6 scalar registers; avoids array bounds checks & boxing |
| **Misra-Gries `General K`** | $\Theta(N)$ | $O(N \cdot K)$ | $O(N \cdot K)$ | $O(K)$ | Primitive `int[K-1]` fits in 1 L1 cache line for $K \le 17$; beats `HashMap` 5–10× |
| **HashMap Frequency** | $\Theta(N)$ | $\Theta(N)$ | $O(N^2)$ hash | $O(U)$ | High constant factor: `Integer` autoboxing, hash collisions, GC pressure |
| **Sort + Run Scan** | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $O(\log N)$ | Mutates input array; breaks streaming use cases |

---

## 4. Keyboard Shortcuts & Local Execution

### Keyboard Shortcuts
- `Space`: Play / Pause animation
- `←` / `→`: Step backward / forward
- `R`: Reset to step 1
- `End`: Jump to final verdict step
- `S`: Open Input Array & `K` Studio modal (custom arrays, curated rule traps, random generator)
- `N`: Open Algorithm Notes, Proofs & Live Telemetry modal
- `Esc`: Close open modals

### Local Launch
No build tools or dependencies required — open `index.html` directly in any modern browser:

```bash
git clone https://github.com/Joshua-Divide/boyer-moore-voting.git
cd boyer-moore-voting
# Open index.html in your browser
```
