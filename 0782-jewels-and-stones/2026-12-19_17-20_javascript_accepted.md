# 782. Jewels and Stones
  
<br>**Problem:** https://leetcode.com/problems/jewels-and-stones/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, String<br>
**Language:** javascript<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-19 17:20 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 59.1 MB (beats 5.591899999999979%)


<!-- leetgit:submissionId=2220439352 codeHash=1b9182bcc77fab57bf437343f155b82ff9573cc105bd0f65772e1ac52528fbbb notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```javascript
/**
 * @param {string} jewels
 * @param {string} stones
 * @return {number}
 */
var numJewelsInStones = function (jewels, stones) {
    let outPut = 0
    for (let i = 0; i < jewels.length; i++) {
        for (let j = 0; j < stones.length; j++) {
            if (jewels[i] === stones[j]) {
                outPut ++
            }
        }
    }
    return outPut
};
```
