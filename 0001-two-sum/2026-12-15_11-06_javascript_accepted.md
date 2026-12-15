# 1. Two Sum
  
<br>**Problem:** https://leetcode.com/problems/two-sum/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table<br>
**Language:** javascript<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-15 11:06 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 61.7 MB (beats 15.8123%)


<!-- leetgit:submissionId=2217370065 codeHash=d63c1b59495fc24e5c02693c11a292dafbf81a05e5eaef1078f91c86072459c6 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function (nums, target) {
    let map = new Map()
    for(let i = 0 ; i <= nums.length; i++){
        if(map.has(target-nums[i])){
            return [i,map.get(target-nums[i])]
        }
        map.set(nums[i],i)
    }
};
```
