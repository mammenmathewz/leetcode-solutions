# 782. Jewels and Stones
  
<br>**Problem:** https://leetcode.com/problems/jewels-and-stones/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, String<br>
**Language:** javascript<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-19 17:28 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 55.7 MB (beats 61.25129999999998%)


<!-- leetgit:submissionId=2220442879 codeHash=85d628a937f811d40f4a173ea6061ea70fc957ba85f6d9fa3622c2f9fd58549d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```javascript
/**
 * @param {string} jewels
 * @param {string} stones
 * @return {number}
 */
var numJewelsInStones = function (jewels, stones) {
    let map =new Set(jewels)
    let outPut = 0
    for (let i = 0; i < stones.length; i++) {
      
      if(map.has(stones[i])){
        outPut++
      }
    }
    return outPut
};
```
