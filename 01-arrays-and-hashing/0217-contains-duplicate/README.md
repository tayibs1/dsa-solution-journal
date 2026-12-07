# Contains Duplicate

- **LeetCode:** [#217](https://leetcode.com/problems/contains-duplicate/) · [NeetCode](https://neetcode.io/problems/duplicate-integer/question?list=blind75)
- **Difficulty:** Easy
- **Topic:** Arrays & Hashing
- **Date solved:** 02/12/2026
- **Attempts / time taken:** 1 attempt, less than 5 minutes

## Problem
Given an integer array `nums`, return `true` if any value appears more than once, and `false` if every element is distinct.

## Initial thoughts
Initially i could see there was an array and it involved moving through the array and keeping check of what youre seeing to ensure there are no duplicates so a hashmap is ideal for this and very similiar to the 2sum problem so wed enumerate through the array and if the number youd be on currently is inside the hashmap then we return True as it came up more than once otherwise you would add that number and its index into the hashmap and continue the enumeration and if after going through the whole array there is no duplicate return false.

## Approach
1. Create an empty hashmap, `prevMap = {}`, to keep track of the numbers already seen.
2. Move through the array with `enumerate(nums)`, which gives the index `i` and the number `n` together.
3. Check whether the current number `n` is already in the hashmap.
4. If it is, return `True`, because the number has come up more than once.
5. If it isn't, add it to the hashmap with the number as the key and its index as the value (`prevMap[n] = i`), then continue.
6. If the loop gets through the whole array without finding a repeat, return `False`.

## Complexity
- **Time:** O(n). The loop visits each of the n numbers at most once. Checking the hashmap (`n in prevMap`) and adding to it are both O(1) on average. In the best case it returns early, as soon as a duplicate is found.
- **Space:** O(n). In the worst case, when there are no duplicates (or the only one is at the very end), almost every number gets stored in the hashmap, so it grows with the size of the array.

## Solution
See [`solution.py`](solution.py)

## Edge cases
- Empty array
- Single element
- All elements the same
- Duplicate only at the very end

## What I learned / how to recognise this pattern
-

## Follow-up questions

**Question?**
Answer.

## Related problems

**Same list (Blind 75, Arrays & Hashing)**
- [1. Two Sum](https://leetcode.com/problems/two-sum/) - Easy
- [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/) - Easy
- [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) - Medium
- [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) - Medium

**Duplicate variants**
- [219. Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) - Easy
- [220. Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/) - Hard
- [287. Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) - Medium
