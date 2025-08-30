
## 1. **Introduction**
- **Two Pointers**: Use two indices (i, j) to traverse a sequence (array/string) and exploit ordering or constraints to reduce complexity.
- **Sliding Window**: Special case of two pointers when the window is **contiguous subarray/subsequence**.
👉 **Goal**: Avoid `O(n^2)` brute force by using `O(n)` or `O(n log n)` solutions.

---

## 2. **Two Pointers Tricks**

### (A) Opposite Ends (Classic)

- Used when the array is **sorted**.
- Example:
    - Find if a pair sums to target (`nums[i] + nums[j] == k`).
- Trick: Always move the pointer that might get you closer to the condition.

**Problem Examples :**
- [Two Sum II - Input Array Is Sorted - LeetCode](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/description/)
- [3Sum - LeetCode](https://leetcode.com/problems/3sum/description/) , [4Sum - LeetCode](https://leetcode.com/problems/4sum/description/)
- [Squares of a Sorted Array - LeetCode](https://leetcode.com/problems/squares-of-a-sorted-array/description/)

---
### (B) Partitioning
- Rearranging elements with conditions using 2 pointers.
- Example:
    - Dutch national flag problem (0s, 1s, 2s).
    - Move negatives to left, positives to right.
- Trick: Use `swap` and only increment when the current element is on the right side.

**Problem Examples :**
Try to solve on: Time Complexity: O(n) , Memory: O(1)
- [Sort Array By Parity - LeetCode](https://leetcode.com/problems/sort-array-by-parity/description/) 
- [Move Zeroes - LeetCode](https://leetcode.com/problems/move-zeroes/description/) 
- [Rearrange Array Elements by Sign - LeetCode](https://leetcode.com/problems/rearrange-array-elements-by-sign/description/) 

---

### (C) Meet in the Middle
- Used when checking from both sides at once saves work.
- Example:
    - Palindrome checking.
    - Compressing a string from ends.

**Problem Examples :**
- [Valid Palindrome - LeetCode](https://leetcode.com/problems/valid-palindrome/description/)
- [Valid Palindrome II - LeetCode](https://leetcode.com/problems/valid-palindrome-ii/description/)

---

## 3. **Sliding Window Tricks**

### (A) Fixed Window
- Window size = k.
- Example:
    - Maximum sum of subarray of length k.
    - First negative in every window of size k.
- Trick: Maintain sum/frequency and update in O(1) when sliding.

**Problem Examples**
- [Maximum Average Subarray I - LeetCode](https://leetcode.com/problems/maximum-average-subarray-i/description/)
- [Maximum Number of Vowels in a Substring of Given Length - LeetCode](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/description/)
- [Permutation in String - LeetCode](https://leetcode.com/problems/permutation-in-string/description/)

---

### (B) Variable Window (Expand + Shrink)

* Expand right until condition breaks, then shrink from left.
* Example:

  * Longest substring without repeating characters.
  * Smallest subarray with sum ≥ target.
* Trick: Use `while` loop inside expansion to shrink properly.

**Problem Examples:**

* [Longest Substring Without Repeating Characters – NeetCode](https://neetcode.io/problems/longest-substring-without-duplicates?list=neetcode150)
* [Minimum Size Subarray Sum – LeetCode](https://leetcode.com/problems/minimum-size-subarray-sum/description/)
* [Max Consecutive Ones III – LeetCode](https://leetcode.com/problems/max-consecutive-ones-iii/description/)

---

### (C) Min/Max in Sliding Window

* Use deque (monotonic queue).
* Example: Sliding window maximum in O(n).
* Trick: Pop useless elements from back/front.

**Problem Examples:**

* [Sliding Window Maximum – LeetCode](https://leetcode.com/problems/sliding-window-maximum/description/)
* [Shortest Subarray with Sum at Least K – LeetCode](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/description/)

---

### (D) Counting / Frequency Maps

* Maintain counts of characters/elements.
* Example:
  * Anagram detection in string.
  * Substring with exactly k distinct characters.
* Trick: HashMap/Counter + shrink window when invalid.

**Problem Examples:**
- [Subarray Product Less Than K – LeetCode](https://leetcode.com/problems/subarray-product-less-than-k/description/)
* [Subarrays with K Different Integers – LeetCode](https://leetcode.com/problems/subarrays-with-k-different-integers/description/)

---

### (E) Sliding Window with Condition

* Window may not always expand, sometimes must shrink aggressively.
* Example:
  * Replace at most k chars to make substring valid.
  * Subarrays with product < k.
* Trick: Maintain a measure (like product, sum, max) that decides shrink/expand.

**Problem Examples:**
* [Longest Subarray of 1's After Deleting One Element – LeetCode](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/description/)
* [Longest Repeating Character Replacement – LeetCode](https://leetcode.com/problems/longest-repeating-character-replacement/description/)
* [Minimum Operations to Reduce X to Zero – LeetCode](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/description/)
---

### Same Direction (Slow/Fast)
- Both pointers move forward, one faster.
- Example:
    - Detect cycle in linked list (Floyd’s algorithm).
- Trick: Maintain invariant when moving the fast pointer; shrink with the slow pointer if condition breaks.
**Problem Examples :**
- [Linked List Cycle - LeetCode](https://leetcode.com/problems/linked-list-cycle/description/)

---

## 4. **Common Pitfalls**

1. Forgetting to shrink window when condition breaks.
2. Off-by-one errors in indexing.
3. Infinite loop when both pointers don’t move.

---

##  **Complexity**

- Usually **O(n)** because each pointer moves at most `n` times.
- Sometimes **O(n log n)** when combined with binary search or ordered sets.
