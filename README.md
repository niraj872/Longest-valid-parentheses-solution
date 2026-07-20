# Longest Valid Parentheses Solution

## Problem Statement
Given a string containing only the characters '(' and ')', return the length of the longest valid (well-formed) parentheses substring.

## Approach
This solution uses a stack-based approach to efficiently find the longest valid parentheses substring.

- Initialize the stack with `-1` as the base index.
- Push the index of every opening parenthesis `'('`.
- For every closing parenthesis `')'`, pop the stack.
- If the stack becomes empty, push the current index.
- Otherwise, calculate the current valid substring length using:
  `current_index - stack.top()`
- Keep track of the maximum valid length.

## Time Complexity
- O(n)

## Space Complexity
- O(n)

## File
- `solution.cpp` – C++ implementation of the solution.

## Example

### Input
```
(() 
```

### Output
```
2
```

### Input
```
)()())
```

### Output
```
4
```

### Input
```

```

### Output
```
0
```
