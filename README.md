# Algorithm Solutions README

## Problem1: Sum of Distinct Elemnts

### DESCRIPTION

Given two sets of elements, find the sum of all distinct elements from the set. In other words, find the sum of all elements which are present in either of the given set.

### Example

Example:
Set 1 : [3, 1, 7, 9], Set 2: [2, 4, 1, 9, 3]
Output: 13 (distinct elements 4, 7, 2 )
Give a solutions to this problem, using arrays


### Algorithm Approach

1.	Initialize sum = 0
2.	Compare each element of Set 1 with Set 2; if not present, add to sum
3.	Compare each element of Set 2 with Set 1; if not present, add to sum
4.	Return total sum

## Problem 2: Dot Product and orthogonal Vector

### Description

write algorithm to: 
1. Calculate the dot product of two vectors using both procedure and function
2. Determine if n pairs of vectors are orthogonal

### Algorithm Approaches

1. Approach 1: Procedure

Uses pass-by-reference for result parameter

2. Approach 2: Function

Uses pass-by-value for input parameters
Return result directly