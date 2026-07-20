# Longest Valid Parentheses - Complete Submission

## Problem Statement

Given a string containing only '(' and ')', return the length of the
longest valid (well-formed) parentheses substring.

------------------------------------------------------------------------

## C++ Solution

``` cpp
#include <iostream>
#include <stack>
using namespace std;

int longestValidParentheses(string s) {
    stack<int> st;
    st.push(-1);
    int maxLen = 0;

    for (int i = 0; i < s.length(); i++) {
        if (s[i] == '(') {
            st.push(i);
        } else {
            st.pop();
            if (st.empty()) {
                st.push(i);
            } else {
                maxLen = max(maxLen, i - st.top());
            }
        }
    }
    return maxLen;
}

int main() {
    string s;
    cin >> s;
    cout << longestValidParentheses(s);
    return 0;
}
```

------------------------------------------------------------------------

## Approach

-   Use a stack to store indices.
-   Push `-1` initially as the base index.
-   Push the index of every `'('`.
-   On encountering `')'`, pop the stack.
-   If the stack becomes empty, push the current index.
-   Otherwise, calculate the current valid substring length as:
    `current index - stack.top()`.
-   Track the maximum valid length.

------------------------------------------------------------------------

## Complexity

-   Time Complexity: **O(n)**
-   Space Complexity: **O(n)**

------------------------------------------------------------------------

## Example 1

Input:

    (()

Output:

    2

## Example 2

Input:

    )()())

Output:

    4

## Example 3

Input:

Output:

    0
