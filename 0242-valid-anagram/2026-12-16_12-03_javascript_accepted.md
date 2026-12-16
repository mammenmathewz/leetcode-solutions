# 242. Valid Anagram
  
<br>**Problem:** https://leetcode.com/problems/valid-anagram/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, String, Sorting<br>
**Language:** javascript<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-16 12:03 local time

**Runtime:** 9 ms (beats 83.38410000000002%)
**Memory:** 62.9 MB (beats 27.209500000000055%)


<!-- leetgit:submissionId=2218186591 codeHash=5664d7fe8b53dd2fc8dd3c5f35a6f3e49ae49430d6b3f488e6d9d9d31a780cbb notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```javascript
/**
 * @param {string} s
 * @param {string} t
 * @return {boolean}
 */
var isAnagram = function (s, t) {
    if (s.length !== t.length) {
        return false
    }

    let map_s = new Map()
    let map_t = new Map()

    for (let i = 0; i < s.length; i++) {

        map_s.set(s[i], (map_s.get(s[i]) || 0) + 1)
        map_t.set(t[i], (map_t.get(t[i]) || 0) + 1)

       
       
    }

     for (let [key, value] of map_s) {
            if (map_t.get(key) !== value) {
                return false
            }
        }

         return true
};
```
