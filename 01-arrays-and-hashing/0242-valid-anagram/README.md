# Valid Anagram

- **LeetCode:** [#242](https://leetcode.com/problems/valid-anagram/) · [NeetCode](https://neetcode.io/problems/is-anagram/question?list=blind75)
- **Difficulty:** Easy
- **Topic:** Arrays & Hashing
- **Date solved:** YYYY-MM-DD
- **Attempts / time taken:**

## Problem
Given two strings `s` and `t`, return `true` if `t` is an anagram of `s` (it uses exactly the same characters, the same number of times), and `false` otherwise.

## Initial thoughts
My first instinct is that this calls for a hashmap. The problem is fundamentally about comparing the contents of two strings, and a hashmap gives constant-time lookups for what I've already seen. My initial plan is to iterate through `s` with `enumerate`, check each character against the hashmap and against `t`, and return `True` if every character is accounted for and `False` otherwise. I'm not yet confident this is complete, though. I need to think about what the hashmap should actually store, and whether simply knowing that a character *exists* in both strings is enough to prove they're anagrams.

## Approach
The key insight / pattern, step by step.

## Complexity
- **Time:** O(?)
- **Space:** O(?)

## Solution
See [`solution.py`](solution.py)

## Edge cases
- Strings of different lengths
- Same letters, different counts (e.g. `"aab"` and `"abb"`)
- Identical strings
- Single character strings

## What I learned / how to recognise this pattern
-

## Follow-up questions

**Question?**
Answer.

## Related problems

**Same list (Blind 75, Arrays & Hashing)**
- [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) - Easy
- [1. Two Sum](https://leetcode.com/problems/two-sum/) - Easy
- [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) - Medium

**Same pattern: comparing character counts**
- [383. Ransom Note](https://leetcode.com/problems/ransom-note/) - Easy
- [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) - Medium
- [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) - Medium
