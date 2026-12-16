# Length-of-Longest-valid-Parenthesis


## Problem Statement

Given a string containing only opening `'('` and closing `')'` parentheses, we need to find the length of the longest substring that contains valid parentheses.

A substring is considered valid if every opening parenthesis has a matching closing parenthesis in the correct order.

### Examples

**Example 1:**
```text
Input: s = "(()"
Output: 2
Explanation: The longest valid substring is "()".
```

**Example 2:**
```text
Input: s = ")()())"
Output: 4
Explanation: The longest valid substring is "()()".
```

**Example 3:**
```text
Input: s = ""
Output: 0
```

### Constraints

- `0 <= s.length <= 3 * 10^4`
- The string contains only `'('` and `')'`.

---

## Approach 1: Using Stack

### How I approached the problem

My first thought was to use a stack because parentheses matching is a common application of stacks.

Instead of storing the actual parentheses, I decided to store their indices. This makes it easier to calculate the length of a valid substring.

I initialized the stack with `-1`, which acts as a starting point for calculating substring lengths.

While traversing the string:
- If I encounter `'('`, I push its index into the stack.
- If I encounter `')'`, I pop the top element because I am trying to match the closing parenthesis.
- If the stack becomes empty, I push the current index as a new starting point.
- Otherwise, I calculate the valid substring length using the current index minus the index at the top of the stack.

I keep updating the maximum length whenever I find a longer valid substring.

### Python Solution

```python
def longestValidParentheses(s):
    stack = [-1]
    max_length = 0

    for i in range(len(s)):

        if s[i] == '(':
            stack.append(i)

        else:
            stack.pop()

            if not stack:
                stack.append(i)
            else:
                max_length = max(max_length, i - stack[-1])

    return max_length


# Test Cases
print(longestValidParentheses("(()"))      # 2
print(longestValidParentheses(")()())"))   # 4
print(longestValidParentheses(""))         # 0
```

### Understanding the Stack with an Example

Let's take:

```text
s = ")()())"
```

Here is how the stack changes while processing the string:

| Index | Character | Stack | Max Length |
|---|---|---|---|
| Initial | - | [-1] | 0 |
| 0 | ) | [0] | 0 |
| 1 | ( | [0, 1] | 0 |
| 2 | ) | [0] | 2 |
| 3 | ( | [0, 3] | 2 |
| 4 | ) | [0] | 4 |
| 5 | ) | [5] | 4 |

The longest valid substring we find is `"()()"`, whose length is **4**.

### Why did I initialize the stack with -1?

This is an important part of the solution.

The `-1` acts as a boundary index. It helps us calculate the length correctly when a valid substring starts from index `0`.

For example, consider `"()"`:

- Initially, the stack contains `[-1]`.
- At index `0`, we encounter `'('`, so we push `0`.
- At index `1`, we encounter `')'`, so we pop `0`.
- Now the stack contains `[-1]`.
- The length is calculated as `1 - (-1) = 2`.

Without `-1`, calculating the length of substrings starting from the beginning would become difficult.

### Complexity Analysis

- **Time Complexity:** O(n) – We traverse the string once, and each index is pushed and popped at most once.
- **Space Complexity:** O(n) – In the worst case, the stack can store all the indices.

---

## Approach 2: Using Dynamic Programming

### How this approach works

Another way to solve this problem is through Dynamic Programming.

Instead of maintaining a stack, I use a DP array to keep track of the length of the longest valid parentheses substring ending at each index.

Here, `dp[i]` represents the length of the longest valid parentheses substring ending at position `i`.

We mainly focus on positions where the current character is `')'`, because a valid parentheses substring must end with a closing parenthesis.

There are two cases to consider:

**Case 1: The previous character is `'('`**

If the current character is `')'` and the previous character is `'('`, we have found a direct pair `"()"`.

We calculate:

```python
dp[i] = 2 + dp[i-2]
```

We also check that `i` is at least 2 before accessing `dp[i-2]`.

**Case 2: The previous character is `')'`**

If both the current and previous characters are `')'`, we check whether there is a matching opening parenthesis before the previously found valid substring.

We calculate its position using:

```python
j = i - dp[i-1] - 1
```

If `s[j]` is `'('`, we have found another valid pair. We add its length to the previously calculated valid substring.

If there is another valid substring before that opening parenthesis, we include its length as well.

### Python Solution

```python
def longestValidParentheses(s):
    n = len(s)
    dp = [0] * n
    ans = 0

    for i in range(1, n):

        if s[i] == ')':

            if s[i-1] == '(':
                dp[i] = 2 + (dp[i-2] if i >= 2 else 0)

            else:
                prev = dp[i-1]
                j = i - prev - 1

                if j >= 0 and s[j] == '(':
                    dp[i] = prev + 2

                    if j >= 1:
                        dp[i] += dp[j-1]

            ans = max(ans, dp[i])

    return ans


# Test Cases
print(longestValidParentheses("(()"))      # 2
print(longestValidParentheses(")()())"))   # 4
print(longestValidParentheses(""))         # 0
```

### Complexity Analysis

- **Time Complexity:** O(n) – We traverse the string once.
- **Space Complexity:** O(n) – We maintain a DP array of size n.

---
