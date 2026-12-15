# 217. Contains Duplicate
  
<br>**Problem:** https://leetcode.com/problems/contains-duplicate/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table, Sorting<br>
**Language:** javascript<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-15 11:19 local time

**Runtime:** 32 ms (beats 41.28779999999998%)
**Memory:** 81.4 MB (beats 40.15550000000005%)


<!-- leetgit:submissionId=2217380154 codeHash=e1259d307aef62414b286416ecec1b40f2587578e85473344ca782dc3ae7434f notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```javascript
/**
 * @param {number[]} nums
 * @return {boolean}

Saved$0 */
var containsDuplicate = function(nums) {
    let map = new Map()
    for(let i = 0 ; i<= nums.length; i++){
        if(map.has(nums[i])){
            return true
        }else{
            map.set(nums[i])
        }
    }
    return false

};
```
