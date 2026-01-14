# Reverse Integer (LeetCode problem)

This repository contains a C++ solution for the LeetCode problem
"Reverse Integer".

## Problem
Given a signed 32-bit integer x, return x with its digits reversed.
If reversing x causes the value to go outside the signed 32-bit integer range,
return 0.

## Approach
- Extract digits using modulo (%)
- Build the reversed number step by step
- Handle overflow before updating the result

## Complexity
- Time Complexity: O(digits)
- Space Complexity: O(1)

## Language
- C++
