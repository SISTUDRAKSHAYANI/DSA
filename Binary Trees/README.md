# 🌳 Binary Trees – LeetCode

This repository contains my solutions to Binary Tree problems from LeetCode, implemented in Java, along with important concepts and notes.

## 📚 1. Binary Tree – Introduction

A **Binary Tree** is a non-linear hierarchical data structure in which each node can have at most two children:
- Left Child
- Right Child

### Basic Structure of a Binary Tree

Each node contains:
1. Data – Stores the value.
2. Left – Reference to the left child.
3. Right – Reference to the right child.

### Java Implementation

```java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode() {}

    TreeNode(int val) {
        this.val = val;
    }

    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```

## 🌱 2. Basic Terminologies

- **Root:** The topmost node of a tree.
- **Parent:** A node that has one or more children.
- **Child:** A node directly connected below another node.
- **Leaf Node:** A node that has no children.
- **Sibling:** Nodes that share the same parent.
- **Ancestor:** Any predecessor of a node on the path from the root.
- **Descendant:** Any node below a particular node.
- **Edge:** Connection between two nodes.
- **Depth:** Number of edges from the root to a node.
- **Height:** Number of edges in the longest path from a node to a leaf.
- **Subtree:** A tree formed by a node and all its descendants.
- **Level:** Nodes at the same depth.

## 🌳 3. Types of Binary Trees

1. **Full Binary Tree:** Every node has either zero or two children.
2. **Complete Binary Tree:** Every level is completely filled except possibly the last, which is filled from left to right.
3. **Perfect Binary Tree:** All internal nodes have two children, and all leaf nodes are at the same level.
4. **Balanced Binary Tree:** The height difference between the left and right subtrees is at most one for every node (in the usual height-balanced definition).
5. **Degenerate Binary Tree:** Every parent node has only one child.
6. **Skewed Binary Tree:** A degenerate tree where nodes lean entirely towards the left or right.

## 📐 4. Important Binary Tree Properties

For a binary tree with root at level 0:

- Maximum nodes at level `L` = `2^L`
- Maximum nodes in a tree of height `H` = `2^(H+1) - 1`
- Minimum nodes in a tree of height `H` = `H + 1`
- Number of edges in a tree with `N` nodes = `N - 1`
- In a full binary tree:
  - If `I` = number of internal nodes,
  - Number of leaf nodes `L = I + 1`
  - Total nodes `N = 2I + 1`

## 🔄 5. Tree Traversals

Tree traversal means visiting every node of a tree in a specific order.

### A. Depth First Search (DFS)

**1. Preorder (Root → Left → Right)**
- Visit root.
- Traverse left subtree.
- Traverse right subtree.

**2. Inorder (Left → Root → Right)**
- Traverse left subtree.
- Visit root.
- Traverse right subtree.

**3. Postorder (Left → Right → Root)**
- Traverse left subtree.
- Traverse right subtree.
- Visit root.

### B. Breadth First Search (BFS)

**Level Order Traversal**
- Visit nodes level by level.
- Uses a Queue data structure.

## ⚙️ 6. Important Operations

- Insertion
- Deletion
- Searching
- Traversal
- Finding Height
- Finding Maximum and Minimum Values

## ⏱️ 7. Time Complexity

| Operation | Time Complexity |
|---|---|
| Traversal | O(N) |
| Searching | O(N) |
| Finding Height | O(N) |
| Insertion (general tree) | Depends on position |
| Deletion (general tree) | Depends on position |

Here, `N` represents the total number of nodes.

## 💻 8. Language
- Java

## 🎯 9. Goals
- Understand Binary Tree concepts and recursion.
- Master DFS and BFS traversals.
- Improve problem-solving skills.
- Learn recursive and iterative approaches.
- Practice optimized Java solutions.


## 📈 Progress
Continuously updating this repository as I solve more Binary Tree problems.
