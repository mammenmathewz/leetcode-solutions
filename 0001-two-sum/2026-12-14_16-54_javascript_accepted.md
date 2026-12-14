# 1. Two Sum
  
<br>**Problem:** https://leetcode.com/problems/two-sum/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table<br>
**Language:** javascript<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-14 16:54 local time

**Runtime:** 2 ms (beats 71.84719999999999%)
**Memory:** 62.2 MB (beats 6.153500000000045%)


<!-- leetgit:submissionId=2216833731 codeHash=ba449f4f6a6084dc5148565e7fa01d7c904e3640479e7c33e411ca990d602b7d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function (nums, target) {
    let map = new Map()
    for(let i =0 ; i<nums.length;i++){
        let val = target-nums[i]
        if(map.has(val)){
            return [i,map.get(val)]
        }
        map.set(nums[i],i)
    }
};
```
