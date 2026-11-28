
# Longest Valid Parentheses

## Problem
Given a string containing only '(' and ')',
find the length of the longest valid parentheses substring.

## Approach
Stack-based approach using indices.

## Algorithm
1. Initialize a stack and push -1.
2. Traverse the string.
3. If the character is '(', push its index.
4. Otherwise, pop from the stack.
5. If the stack becomes empty, push the current index.
6. Otherwise, update the maximum valid length.

## Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(n)

## Language
Java

## Sample Input
)()())

## Sample Output
4
