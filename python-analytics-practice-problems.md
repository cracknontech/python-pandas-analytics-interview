# 39 Python Coding & Analytics Assessment Problems

---

### 1. Base 13 Conversion
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Amazon**

**Problem:**
Given an integer `num`, convert it to its Base 13 string representation using digits `'0'-'9'` and uppercase letters `'A'`, `'B'`, `'C'` (for 10, 11, 12). Handle `0` and negative numbers (prefix with `'-'`).
Write a function `base_13_conversion(num)` returning the Base 13 string.

**Sample Input (`num`):**

| num |
| --- |
| -45 |

**Expected Output:**

| result |
| --- |
| -36 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def base_13_conversion(num):
    if num == 0:
        return "0"
    digits = "0123456789ABC"
    neg = num < 0
    n = abs(num)
    res = []
    while n > 0:
        res.append(digits[n % 13])
        n //= 13
    out = "".join(reversed(res))
    return "-" + out if neg else out
```

**Explanation:** Repeatedly divide abs(num) by 13, mapping remainders 10..12 to A..C, then reverse and prepend '-' if negative.

</details>

---
### 2. Same Stripes
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Swiggy**

**Problem:**
Given an `m x n` integer matrix representing striped tiles, return `True` if every diagonal from top-left to bottom-right contains identical values (a Toeplitz matrix), and `False` otherwise.
Write a function `same_stripes(matrix)`.

**Sample Input (`matrix`):**

| matrix |
| --- |
| 42,7,13,99,6,42,7,13,1,6,42,7 |

**Expected Output:**

| result |
| --- |
| true |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def same_stripes(matrix):
    for r in range(1, len(matrix)):
        for c in range(1, len(matrix[0])):
            if matrix[r][c] != matrix[r - 1][c - 1]:
                return False
    return True
```

**Explanation:** A matrix has uniform diagonals iff every cell matrix[r][c] (for r, c >= 1) equals its upper-left neighbor matrix[r-1][c-1].

</details>

---
### 3. Factorial Formula
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Amazon**

**Problem:**
Given a non-negative integer `n`, compute its factorial `n!` (`n * (n - 1) * ... * 1`, with `0! = 1`) iteratively.
Write a function `factorial_formula(n)` returning an integer.

**Sample Input (`n`):**

| n |
| --- |
| 7 |

**Expected Output:**

| result |
| --- |
| 5040 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def factorial_formula(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result
```

**Explanation:** Multiply an accumulator starting at 1 across integers 2..n; returns 1 automatically when n is 0 or 1.

</details>

---
### 4. Intersection of Two Lists
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Swiggy**

**Problem:**
Given a dictionary `data` with keys `'a'` and `'b'` containing two integer lists, return a sorted list of unique integers that appear in both lists.
Write a function `intersection_of_two_lists(data)`.

**Sample Input (`lists_payload`):**

| lists_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 4,9 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def intersection_of_two_lists(data):
    set_a = set(data["a"])
    set_b = set(data["b"])
    return sorted(set_a & set_b)
```

**Explanation:** Convert both lists to sets and take their intersection with &, then sort the resulting unique elements.

</details>

---
### 5. Another One
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Amazon**

**Problem:**
A non-negative integer is represented as a non-empty list of decimal digits (most significant digit first). Increment the integer by 1 and return the resulting list of digits.
Write a function `another_one(digits)`.

**Sample Input (`digits`):**

| digits |
| --- |
| 1,9,9,9 |

**Expected Output:**

| result |
| --- |
| 2,0,0,0 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def another_one(digits):
    res = list(digits)
    for i in range(len(res) - 1, -1, -1):
        if res[i] < 9:
            res[i] += 1
            return res
        res[i] = 0
    return [1] + res
```

**Explanation:** Traverse from right to left; increment the first digit < 9 and return, setting trailing 9s to 0. If all digits were 9, prepend 1.

</details>

---
### 6. Weakest Strong Link
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Swiggy**

**Problem:**
Given an `m x n` matrix of distinct integers, find all elements that are simultaneously the minimum in their row and the maximum in their column ('weakest strong links'). Return them sorted ascending.
Write a function `weakest_strong_link(matrix)`.

**Sample Input (`matrix`):**

| matrix |
| --- |
| 3,7,8,9,11,13,15,16,17 |

**Expected Output:**

| result |
| --- |
| 15 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def weakest_strong_link(matrix):
    if not matrix or not matrix[0]:
        return []
    row_mins = [min(row) for row in matrix]
    col_maxs = [max(matrix[r][c] for r in range(len(matrix))) for c in range(len(matrix[0]))]
    links = [
        matrix[r][c]
        for r in range(len(matrix))
        for c in range(len(matrix[0]))
        if matrix[r][c] == row_mins[r] == col_maxs[c]
    ]
    return sorted(links)
```

**Explanation:** Precompute the set of row minimums and the set of column maximums; since elements are distinct, their intersection gives the answer.

</details>

---
### 7. Fizz Buzz Sum
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Amazon**

**Problem:**
Given a positive integer `target`, return the sum of all positive integers strictly less than `target` that are divisible by 3 or 5.
Write a function `fizz_buzz_sum(target)`.

**Sample Input (`target`):**

| target |
| --- |
| 20 |

**Expected Output:**

| result |
| --- |
| 78 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def fizz_buzz_sum(target):
    return sum(x for x in range(1, target) if x % 3 == 0 or x % 5 == 0)
```

**Explanation:** Iterate from 1 to target - 1 and sum values where x % 3 == 0 or x % 5 == 0 (avoiding double-counting multiples of 15).

</details>

---
### 8. Compound Interest
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Swiggy**

**Problem:**
Given a dictionary `data` with `'principal'` (float), `'rate'` (annual decimal rate, e.g. 0.08), `'compounds_per_year'` (int), and `'years'` (int), compute the final compound balance rounded to 2 decimal places: `P * (1 + r/n)^(n*t)`.
Write a function `compound_interest(data)`.

**Sample Input (`investment`):**

| investment |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 12682.42 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def compound_interest(data):
    p = data["principal"]
    r = data["rate"]
    n = data["compounds_per_year"]
    t = data["years"]
    amount = p * ((1 + r / n) ** (n * t))
    return round(amount, 2)
```

**Explanation:** Applies the standard compound interest formula P * (1 + r / n) ** (n * t) and rounds to 2 decimal places.

</details>

---
### 9. Triangular Sum
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Amazon**

**Problem:**
Given a list of digits `nums` (0–9), repeatedly replace `nums` with a shorter list where `new_nums[i] = (nums[i] + nums[i + 1]) % 10` until only one digit remains. Return that final digit.
Write a function `triangular_sum(nums)`.

**Sample Input (`nums`):**

| nums |
| --- |
| 1,2,3,4,5 |

**Expected Output:**

| result |
| --- |
| 8 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def triangular_sum(nums):
    cur = list(nums)
    while len(cur) > 1:
        cur = [(cur[i] + cur[i + 1]) % 10 for i in range(len(cur) - 1)]
    return cur[0]
```

**Explanation:** Simulates each reduction row in-place until len(cur) == 1, taking modulo 10 at every adjacent addition.

</details>

---
### 10. Contains Duplicate
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Swiggy**

**Problem:**
Given an integer list `nums`, return `True` if any value appears at least twice, and `False` if every element is distinct.
Write a function `contains_duplicate(nums)`.

**Sample Input (`nums`):**

| nums |
| --- |
| 11,25,8,19,25,3 |

**Expected Output:**

| result |
| --- |
| true |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def contains_duplicate(nums):
    seen = set()
    for x in nums:
        if x in seen:
            return True
        seen.add(x)
    return False
```

**Explanation:** Tracks seen elements in a hash set for O(N) average-time duplicate detection with early exit.

</details>

---
### 11. Roman to Integer
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Amazon**

**Problem:**
Given a valid Roman numeral string `s` (containing `'I', 'V', 'X', 'L', 'C', 'D', 'M'`), convert it to its integer value, accounting for subtractive pairs like `'IV'` (4) and `'MCMXCIV'` (1994).
Write a function `roman_to_integer(s)`.

**Sample Input (`roman_str`):**

| roman_str |
| --- |
| MCMXCIV |

**Expected Output:**

| result |
| --- |
| 1994 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def roman_to_integer(s):
    vals = {'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000}
    total = 0
    for i, ch in enumerate(s):
        if i + 1 < len(s) and vals[ch] < vals[s[i + 1]]:
            total -= vals[ch]
        else:
            total += vals[ch]
    return total
```

**Explanation:** If a symbol's value is smaller than the symbol immediately to its right, subtract it; otherwise add it.

</details>

---
### 12. Counting Letters In Numbers
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Swiggy**

**Problem:**
Given an integer `n` (`1 <= n <= 999`), return the total count of alphabetic letters used when writing out every integer from `1` to `n` in British/standard English words (ignoring spaces and hyphens; e.g. `342` -> `'three hundred and forty-two'` = 23 letters).
Write a function `counting_letters_in_numbers(n)`.

**Sample Input (`n`):**

| n |
| --- |
| 25 |

**Expected Output:**

| result |
| --- |
| 161 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def counting_letters_in_numbers(n):
    ones = ["", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine",
            "ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"]
    tens = ["", "", "twenty", "thirty", "forty", "fifty", "sixty", "seventy", "eighty", "ninety"]

    def word_len(x):
        if x < 20:
            return len(ones[x])
        if x < 100:
            return len(tens[x // 10]) + len(ones[x % 10])
        h = len(ones[x // 100]) + len("hundred")
        rem = x % 100
        if rem > 0:
            return h + len("and") + word_len(rem)
        return h

    return sum(word_len(i) for i in range(1, n + 1))
```

**Explanation:** Decomposes each number 1..n into hundreds, tens, and 1..19 units and sums exact character lengths without spaces or hyphens.

</details>

---
### 13. Is Anagram?
**Difficulty:** Easy | **Topic:** String Manipulation & Math | Company Pattern: **Amazon**

**Problem:**
Given a dictionary `data` with strings `'s'` and `'t'`, return `True` if `'t'` is an anagram of `'s'` (ignoring case and spaces), and `False` otherwise.
Write a function `is_anagram(data)`.

**Sample Input (`strings_payload`):**

| strings_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| true |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def is_anagram(data):
    from collections import Counter
    a = data["s"].replace(" ", "").lower()
    b = data["t"].replace(" ", "").lower()
    return Counter(a) == Counter(b)
```

**Explanation:** Normalizes spaces and casing, then compares character frequency maps in O(N) time.

</details>

---
### 14. Pascals Triangle
**Difficulty:** Easy | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Apple**

**Problem:**
Given an integer `num_rows`, generate the first `num_rows` of Pascal's Triangle as a list of integer lists.
Write a function `pascals_triangle(num_rows)`.

**Sample Input (`num_rows`):**

| num_rows |
| --- |
| 5 |

**Expected Output:**

| result |
| --- |
| 1,1,1,1,2,1,1,3,3,1,1,4,6,4,1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def pascals_triangle(num_rows):
    triangle = []
    for r in range(num_rows):
        row = [1] * (r + 1)
        for c in range(1, r):
            row[c] = triangle[r - 1][c - 1] + triangle[r - 1][c]
        triangle.append(row)
    return triangle
```

**Explanation:** Builds each row starting and ending with 1, with interior entries equal to the sum of the two values directly above.

</details>

---
### 15. Is Palindrome
**Difficulty:** Easy | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Meta**

**Problem:**
Given a string `s`, return `True` if it reads the same forwards and backwards after keeping only alphanumeric characters and converting to lowercase; return `False` otherwise.
Write a function `is_palindrome(s)` using two pointers.

**Sample Input (`text`):**

| text |
| --- |
| A man, a plan, a canal: Panama |

**Expected Output:**

| result |
| --- |
| true |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def is_palindrome(s):
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True
```

**Explanation:** Two inward pointers skip non-alphanumeric characters and compare lowercase characters in O(N) time and O(1) space.

</details>

---
### 16. Longest Consecutive Sequence
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Apple**

**Problem:**
Given an unsorted integer list `nums`, return the length of the longest sequence of consecutive integers (e.g., `[100, 4, 200, 1, 3, 2]` -> `4` for `[1, 2, 3, 4]`) in O(N) time.
Write a function `longest_consecutive_sequence(nums)`.

**Sample Input (`nums`):**

| nums |
| --- |
| 100,4,200,1,3,2,2 |

**Expected Output:**

| result |
| --- |
| 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def longest_consecutive_sequence(nums):
    num_set = set(nums)
    best = 0
    for x in num_set:
        if x - 1 not in num_set:
            cur = x
            while cur + 1 in num_set:
                cur += 1
            best = max(best, cur - x + 1)
    return best
```

**Explanation:** Only start counting upward from sequence heads (where x - 1 is not in the set) so each element is visited at most twice.

</details>

---
### 17. Looping Number
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Meta**

**Problem:**
A positive integer `n` is a 'looping (happy) number' if repeatedly replacing it with the sum of the squares of its digits eventually reaches `1` (instead of looping forever). Return `True` if `n` reaches `1`, else `False`.
Write a function `looping_number(n)`.

**Sample Input (`n`):**

| n |
| --- |
| 19 |

**Expected Output:**

| result |
| --- |
| true |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def looping_number(n):
    seen = set()
    while n != 1 and n not in seen:
        seen.add(n)
        n = sum(int(d) ** 2 for d in str(n))
    return n == 1
```

**Explanation:** Tracks visited sums in a set (or Floyd's slow/fast pointers) to detect cycles before returning whether n reached 1.

</details>

---
### 18. Gift Card Satisfaction
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Apple**

**Problem:**
You are given a dictionary `data` with `'expectations'` (list of minimum gift card values each friend wants) and `'cards'` (list of available gift card values). Each friend can get at most one card with `card >= expectation`. Return the maximum number of satisfied friends.
Write a function `gift_card_satisfaction(data)`.

**Sample Input (`gift_payload`):**

| gift_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def gift_card_satisfaction(data):
    exp = sorted(data["expectations"])
    cards = sorted(data["cards"])
    i = j = 0
    while i < len(exp) and j < len(cards):
        if cards[j] >= exp[i]:
            i += 1
        j += 1
    return i
```

**Explanation:** Sort both lists and greedily match the smallest sufficient card to the smallest unmet expectation using two pointers.

</details>

---
### 19. Matrix Rotation
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Meta**

**Problem:**
Given an `n x n` 2D integer matrix, rotate it 90 degrees clockwise and return the rotated matrix.
Write a function `matrix_rotation(matrix)`.

**Sample Input (`matrix`):**

| matrix |
| --- |
| 1,2,3,4,5,6,7,8,9 |

**Expected Output:**

| result |
| --- |
| 7,4,1,8,5,2,9,6,3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def matrix_rotation(matrix):
    n = len(matrix)
    res = [list(row) for row in matrix]
    for r in range(n):
        for c in range(r + 1, n):
            res[r][c], res[c][r] = res[c][r], res[r][c]
    for row in res:
        row.reverse()
    return res
```

**Explanation:** Transpose the matrix across its main diagonal, then reverse every row to achieve a 90-degree clockwise rotation.

</details>

---
### 20. Clock-wise Matrix Rotation
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Apple**

**Problem:**
Given a dictionary `data` with an `n x n` `'matrix'` and integer `'k'`, rotate the matrix clockwise by `90 * k` degrees and return the resulting matrix.
Write a function `clockwise_matrix_rotation(data)`.

**Sample Input (`rotation_payload`):**

| rotation_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 9,8,7,6,5,4,3,2,1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def clockwise_matrix_rotation(data):
    mat = [list(r) for r in data["matrix"]]
    k = data["k"] % 4
    for _ in range(k):
        n = len(mat)
        mat = [[mat[n - 1 - c][r] for c in range(n)] for r in range(n)]
    return mat
```

**Explanation:** Every 4 rotations returns to the original orientation, so only k % 4 clockwise 90-degree rotations are needed.

</details>

---
### 21. Min Amplitude
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Meta**

**Problem:**
Given an integer list `nums`, you may replace up to 3 elements with any integer values. Return the minimum possible amplitude (`max(nums) - min(nums)`) after at most 3 changes.
Write a function `min_amplitude(nums)`.

**Sample Input (`nums`):**

| nums |
| --- |
| 1,5,0,10,14 |

**Expected Output:**

| result |
| --- |
| 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def min_amplitude(nums):
    if len(nums) <= 4:
        return 0
    s = sorted(nums)
    return min(s[-4 + i] - s[i] for i in range(4))
```

**Explanation:** After sorting, removing 3 extremes means keeping a contiguous window of length n - 3. Check the 4 possible windows starting at indices 0..3.

</details>

---
### 22. Average Subarray
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Apple**

**Problem:**
Given a dictionary `data` with integer list `'nums'` and window size `'k'`, find the maximum average value among all contiguous subarrays of length `k`, rounded to 2 decimal places.
Write a function `average_subarray(data)`.

**Sample Input (`window_payload`):**

| window_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 12.75 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def average_subarray(data):
    nums, k = data["nums"], data["k"]
    cur_sum = sum(nums[:k])
    best_sum = cur_sum
    for i in range(k, len(nums)):
        cur_sum += nums[i] - nums[i - k]
        if cur_sum > best_sum:
            best_sum = cur_sum
    return round(best_sum / k, 2)
```

**Explanation:** Maintains a fixed-size sliding window sum in O(N) time by adding the incoming element and subtracting the outgoing element.

</details>

---
### 23. k-Radius Average
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Meta**

**Problem:**
Given a dictionary `data` with integer list `'nums'` and radius `'k'`, return an array `avgs` where `avgs[i]` is the integer-floored (`//`) average of elements from `i - k` to `i + k` inclusive, or `-1` if fewer than `k` elements exist before or after index `i`.
Write a function `k_radius_average(data)`.

**Sample Input (`radius_payload`):**

| radius_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| -1,-1,-1,5,4,4,-1,-1,-1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def k_radius_average(data):
    nums, k = data["nums"], data["k"]
    n = len(nums)
    res = [-1] * n
    win = 2 * k + 1
    if win > n:
        return res
    cur = sum(nums[:win])
    res[k] = cur // win
    for i in range(win, n):
        cur += nums[i] - nums[i - win]
        res[i - k] = cur // win
    return res
```

**Explanation:** Uses a sliding window of width 2k + 1 across the array in O(N) time, storing -1 at the borders.

</details>

---
### 24. Idle GPU Days
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Apple**

**Problem:**
A GPU cluster tracks reservations over days `1` through `total_days`. Given `data` with `'total_days'` (int) and `'intervals'` (list of `[start, end]` inclusive busy day ranges), return the count of completely idle days.
Write a function `idle_gpu_days(data)`.

**Sample Input (`gpu_schedule`):**

| gpu_schedule |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def idle_gpu_days(data):
    total_days = data["total_days"]
    intervals = sorted(data["intervals"])
    merged = []
    for s, e in intervals:
        if not merged or s > merged[-1][1] + 1:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    busy = sum(e - s + 1 for s, e in merged)
    return max(0, total_days - busy)
```

**Explanation:** Sort intervals by start day, merge overlapping or adjacent intervals, and subtract total busy days from total_days.

</details>

---
### 25. Hill Climbing
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Meta**

**Problem:**
You are climbing a hill of steps where `cost[i]` is the fee paid at step `i`. Once you pay `cost[i]`, you can climb 1 or 2 steps. You may start at step `0` or step `1`. Return the minimum total cost to pass the top (`len(cost)`).
Write a function `hill_climbing(cost)`.

**Sample Input (`cost`):**

| cost |
| --- |
| 1,100,1,1,1,100,1,1,100,1 |

**Expected Output:**

| result |
| --- |
| 6 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def hill_climbing(cost):
    prev2, prev1 = 0, 0
    for c in cost:
        prev2, prev1 = prev1, c + min(prev1, prev2)
    return min(prev1, prev2)
```

**Explanation:** Dynamic programming tracking the minimum cumulative cost to step on the previous two positions in O(N) time and O(1) space.

</details>

---
### 26. Video Ads Insertion
**Difficulty:** Medium | **Topic:** Two Pointers & Sliding Window | Company Pattern: **Apple**

**Problem:**
You are inserting mid-roll ads into a video. Given `data` with sorted integer `'timestamps'` of eligible cue points and `'min_gap'` (minimum seconds required between consecutive ads), return the maximum number of ads that can be inserted.
Write a function `video_ads_insertion(data)`.

**Sample Input (`ad_cues`):**

| ad_cues |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def video_ads_insertion(data):
    ts = sorted(data["timestamps"])
    gap = data["min_gap"]
    if not ts:
        return 0
    count = 1
    last = ts[0]
    for t in ts[1:]:
        if t - last >= gap:
            count += 1
            last = t
    return count
```

**Explanation:** Always pick the earliest valid timestamp (starting with ts[0]) and greedily pick each next timestamp >= last + min_gap.

</details>

---
### 27. Spiral Matrix
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Microsoft**

**Problem:**
Given an `m x n` matrix, return all elements of the matrix in clockwise spiral order as a flat list.
Write a function `spiral_matrix(matrix)`.

**Sample Input (`matrix`):**

| matrix |
| --- |
| 1,2,3,4,5,6,7,8,9,10,11,12 |

**Expected Output:**

| result |
| --- |
| 1,2,3,4,8,12,11,10,9,5,6,7 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def spiral_matrix(matrix):
    if not matrix or not matrix[0]:
        return []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1
    res = []
    while top <= bottom and left <= right:
        for c in range(left, right + 1):
            res.append(matrix[top][c])
        top += 1
        for r in range(top, bottom + 1):
            res.append(matrix[r][right])
        right -= 1
        if top <= bottom:
            for c in range(right, left - 1, -1):
                res.append(matrix[bottom][c])
            bottom -= 1
        if left <= right:
            for r in range(bottom, top - 1, -1):
                res.append(matrix[r][left])
            left += 1
    return res
```

**Explanation:** Maintains four shrinking boundaries (top, bottom, left, right) and traverses right, down, left, and up while checking boundary validity.

</details>

---
### 28. Data Conference Attendees
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Amazon**

**Problem:**
Given a list of attendee check-in/check-out intervals `[[start, end], ...]` (where an end time equal to another start time does NOT overlap), return the minimum number of conference seats/rooms required simultaneously.
Write a function `data_conference_attendees(intervals)`.

**Sample Input (`intervals`):**

| intervals |
| --- |
| 0,30,5,10,15,20,10,25 |

**Expected Output:**

| result |
| --- |
| 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def data_conference_attendees(intervals):
    events = []
    for s, e in intervals:
        events.append((s, 1))
        events.append((e, -1))
    events.sort(key=lambda x: (x[0], x[1]))
    cur = peak = 0
    for _, delta in events:
        cur += delta
        if cur > peak:
            peak = cur
    return peak
```

**Explanation:** Sweep-line algorithm: +1 at each start, -1 at each end (processing ends before starts on ties), tracking the peak active count.

</details>

---
### 29. Most Popular Integers
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Microsoft**

**Problem:**
Given a dictionary `data` with integer list `'nums'` and integer `'k'`, return the `k` most frequent integers sorted by descending frequency (breaking ties by smaller integer value).
Write a function `most_popular_integers(data)`.

**Sample Input (`freq_payload`):**

| freq_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 4,-1,2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def most_popular_integers(data):
    from collections import Counter
    counts = Counter(data["nums"])
    ordered = sorted(counts.items(), key=lambda kv: (-kv[1], kv[0]))
    return [num for num, _ in ordered[:data["k"]]]
```

**Explanation:** Counts occurrences with Counter and sorts items by (-frequency, value) before slicing the top k.

</details>

---
### 30. Factorial Trailing Zeroes
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Amazon**

**Problem:**
Given a non-negative integer `n`, return the number of trailing zeroes in `n!` in `O(log_5(n))` time without computing `n!`.
Write a function `factorial_trailing_zeroes(n)`.

**Sample Input (`n`):**

| n |
| --- |
| 100 |

**Expected Output:**

| result |
| --- |
| 24 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def factorial_trailing_zeroes(n):
    count = 0
    while n >= 5:
        n //= 5
        count += n
    return count
```

**Explanation:** Trailing zeroes come from factors of 10 = 2 * 5; since factors of 2 always outnumber 5, sum floor(n/5) + floor(n/25) + ...

</details>

---
### 31. Generate Fractions
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Microsoft**

**Problem:**
Given a positive integer `n`, generate all reduced proper fractions `p/q` (`1 <= p < q <= n` with `gcd(p, q) == 1`) sorted in strictly ascending numeric order as strings `'p/q'`.
Write a function `generate_fractions(n)`.

**Sample Input (`n`):**

| n |
| --- |
| 4 |

**Expected Output:**

| result |
| --- |
| 1/4,1/3,1/2,2/3,3/4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def generate_fractions(n):
    import math
    from fractions import Fraction
    fracs = []
    for q in range(2, n + 1):
        for p in range(1, q):
            if math.gcd(p, q) == 1:
                fracs.append((Fraction(p, q), f"{p}/{q}"))
    fracs.sort(key=lambda x: x[0])
    return [label for _, label in fracs]
```

**Explanation:** Enumerates coprime pairs (p, q) using math.gcd(p, q) == 1, sorts by numeric value p/q, and returns formatted strings.

</details>

---
### 32. Max Product of Three Numbers
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Amazon**

**Problem:**
Given an integer list `nums` (at least 3 integers, possibly negative), find three numbers whose product is maximum and return that maximum product.
Write a function `max_product_of_three(nums)`.

**Sample Input (`nums`):**

| nums |
| --- |
| -10,-8,2,3,5 |

**Expected Output:**

| result |
| --- |
| 400 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def max_product_of_three(nums):
    s = sorted(nums)
    return max(s[-1] * s[-2] * s[-3], s[0] * s[1] * s[-1])
```

**Explanation:** The maximum product is either the three largest numbers OR the two most negative numbers times the largest positive number.

</details>

---
### 33. Two Sum
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Microsoft**

**Problem:**
Given a dictionary `data` with integer list `'nums'` and integer `'target'`, return the 0-based indices `[i, j]` (`i < j`) of the two numbers that add up to `target` in O(N) time.
Write a function `two_sum(data)`.

**Sample Input (`two_sum_payload`):**

| two_sum_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 0,1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def two_sum(data):
    nums, target = data["nums"], data["target"]
    seen = {}
    for i, x in enumerate(nums):
        comp = target - x
        if comp in seen:
            return [seen[comp], i]
        seen[x] = i
    return []
```

**Explanation:** Stores value -> index in a dictionary while scanning once; checks if target - x was already seen.

</details>

---
### 34. Two Sum (Part 2)
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Amazon**

**Problem:**
Given a dictionary `data` with a **sorted** (non-decreasing) integer list `'numbers'` and `'target'`, find two numbers that add up to `'target'` and return their **1-based** indices `[i, j]` (`i < j`) using O(1) extra space two pointers.
Write a function `two_sum_part_2(data)`.

**Sample Input (`sorted_two_sum`):**

| sorted_two_sum |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 3,4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def two_sum_part_2(data):
    nums, target = data["numbers"], data["target"]
    l, r = 0, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target:
            return [l + 1, r + 1]
        if s < target:
            l += 1
        else:
            r -= 1
    return []
```

**Explanation:** Exploits sorted order with left and right pointers: move left up if sum < target, move right down if sum > target.

</details>

---
### 35. Two Sum (Part 3)
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Microsoft**

**Problem:**
Given a dictionary `data` with integer list `'nums'` and `'target'`, return the count of **unique value pairs** `(a, b)` with `a <= b` whose sum equals `'target'`.
Write a function `two_sum_part_3(data)`.

**Sample Input (`unique_pairs_payload`):**

| unique_pairs_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def two_sum_part_3(data):
    from collections import Counter
    counts = Counter(data["nums"])
    target = data["target"]
    pairs = 0
    for x in counts:
        y = target - x
        if x < y and y in counts:
            pairs += 1
        elif x == y and counts[x] >= 2:
            pairs += 1
    return pairs
```

**Explanation:** Uses a frequency Counter and counts x < y when y is present, plus x == y only when x appears at least twice.

</details>

---
### 36. Pearson Correlation Coefficient
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Amazon**

**Problem:**
Given a dictionary `data` with equal-length numeric lists `'x'` and `'y'`, compute the Pearson correlation coefficient `r` rounded to 4 decimal places (`0.0` if variance is 0).
Write a function `pearson_correlation(data)`.

**Sample Input (`vectors`):**

| vectors |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 0.993 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def pearson_correlation(data):
    import math
    xs, ys = data["x"], data["y"]
    n = len(xs)
    mx = sum(xs) / n
    my = sum(ys) / n
    num = sum((x - mx) * (y - my) for x, y in zip(xs, ys))
    den_x = sum((x - mx) ** 2 for x in xs)
    den_y = sum((y - my) ** 2 for y in ys)
    denom = math.sqrt(den_x * den_y)
    if denom == 0:
        return 0.0
    return round(num / denom, 4)
```

**Explanation:** Computes covariance divided by the product of standard deviations around the sample means, guarding against zero variance.

</details>

---
### 37. Largest Contiguous Subarray Sum
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Microsoft**

**Problem:**
Given an integer list `nums` (at least one element), find the contiguous non-empty subarray with the largest sum and return its sum (Kadane's algorithm).
Write a function `largest_contiguous_sum(nums)`.

**Sample Input (`nums`):**

| nums |
| --- |
| -2,1,-3,4,-1,2,1,-5,4 |

**Expected Output:**

| result |
| --- |
| 6 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def largest_contiguous_sum(nums):
    cur = best = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best
```

**Explanation:** Kadane's algorithm decides at each step whether to extend the running subarray or start fresh at x in O(N) time.

</details>

---
### 38. Coin Change
**Difficulty:** Medium | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Amazon**

**Problem:**
Given a dictionary `data` with coin denominations `'coins'` and target `'amount'`, return the fewest number of coins needed to make `'amount'`, or `-1` if that amount cannot be made.
Write a function `coin_change(data)`.

**Sample Input (`change_payload`):**

| change_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def coin_change(data):
    coins, amount = data["coins"], data["amount"]
    dp = [amount + 1] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a:
                dp[a] = min(dp[a], dp[a - c] + 1)
    return dp[amount] if dp[amount] <= amount else -1
```

**Explanation:** Bottom-up dynamic programming computes min coins for every amount 1..target, returning -1 if dp[amount] was never improved.

</details>

---
### 39. Word Search
**Difficulty:** Hard | **Topic:** Dynamic Programming & Matrix Search | Company Pattern: **Microsoft**

**Problem:**
Given a dictionary `data` with a 2D character grid `'board'` and string `'word'`, return `True` if `'word'` can be constructed from sequentially adjacent (horizontal or vertical) cells without reusing any cell in the same path.
Write a function `word_search(data)`.

**Sample Input (`search_payload`):**

| search_payload |
| --- |
| [object Object] |

**Expected Output:**

| result |
| --- |
| true |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def word_search(data):
    board = [list(r) for r in data["board"]]
    word = data["word"]
    rows, cols = len(board), len(board[0])

    def dfs(r, c, idx):
        if idx == len(word):
            return True
        if r < 0 or r >= rows or c < 0 or c >= cols or board[r][c] != word[idx]:
            return False
        ch = board[r][c]
        board[r][c] = "#"
        found = (
            dfs(r + 1, c, idx + 1)
            or dfs(r - 1, c, idx + 1)
            or dfs(r, c + 1, idx + 1)
            or dfs(r, c - 1, idx + 1)
        )
        board[r][c] = ch
        return found

    return any(dfs(r, c, 0) for r in range(rows) for c in range(cols))
```

**Explanation:** DFS backtracking tries starting at every matching cell, temporarily marking visited cells with '#' and restoring them on backtrack.

</details>

---
