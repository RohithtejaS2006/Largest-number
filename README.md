# Largest-number
class Solution(object):     def largestNumber(self, nums):         from functools import cmp_to_key         nums=list(map(str,nums))         nums.sort(key=cmp_to_key(lambda a,b: 1 if a+b&lt;b+a else -1))         return str(int(''.join(nums)))
