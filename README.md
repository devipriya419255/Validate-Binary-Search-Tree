# Validate-Binary-Search-Tree-LeetCode

"C implementation of LeetCode #98: Validate Binary Search Tree. Uses a recursive range-bounding approach with `long long` limits to ensure $O(N)$ efficiency and edge-case safety."

## 🧩 LeetCode 98: Validate Binary Search Tree (C Solution)

A critical utility for verifying the structural integrity of Binary Search Trees, ensuring every node adheres to the strictly less-than (left) and strictly greater-than (right) properties.

## 📖 Problem Description

Given the `root` of a binary tree, determine if it is a valid binary search tree (BST). 

A valid BST requires:
- The left subtree contains only nodes with keys **strictly less** than the node's key.
- The right subtree contains only nodes with keys **strictly greater** than the node's key.
- Both subtrees must also be valid BSTs.

### Example
- **Input:** `root = [5,1,4,null,null,3,6]`
- **Output:** `false`
- **Explanation:** The root's value is 5, but its right child's value is 4, violating BST properties.

## 🛠️ Technical Approach

The solution employs **Recursive Range Validation**:
1. **Initial Bounds**: The root is allowed to take any value within the 64-bit integer range (`LLONG_MIN` to `LLONG_MAX`).
2. **Narrowing the Range**:
   - For the **left child**, the maximum allowed value becomes the parent's value.
   - For the **right child**, the minimum allowed value becomes the parent's value.
3. **Strict Comparison**: Using `long long` is essential because the problem constraints include values up to $2^{31}-1$, which equals `INT_MAX`. A direct `int` comparison against `INT_MIN/MAX` would fail to detect invalid nodes at those limits.

## 📊 Complexity Analysis

- **Time Complexity:** $O(N)$ — Every node is visited exactly once.
- **Space Complexity:** $O(H)$ — Where $H$ is the height of the tree, representing the recursion stack depth.

## 🚀 How to Run

1. Save the code as `validate_bst.c`.
2. Compile using gcc:
   ```bash
   gcc -O3 validate_bst.c -o validate_bst
