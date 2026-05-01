# 🌳 Binary Search Tree (BST) in Python

A clean, object-oriented implementation of a **Binary Search Tree (BST)** in Python demonstrating insertion, search, deletion, and inorder traversal.

---

## 🚀 Overview

A **Binary Search Tree** is a hierarchical data structure where:

- Left subtree contains values **smaller** than the root
- Right subtree contains values **greater** than the root
- Each subtree is also a valid BST

This enables efficient operations with an average time complexity of **O(log n)**.

---

## ✨ Features

- ✅ Insert nodes into the BST
- ✅ Search for values efficiently
- ✅ Delete nodes — handles all 3 deletion cases
- ✅ Inorder traversal for sorted output
- ✅ Fully object-oriented and recursive implementation

**Deletion cases covered:**
- Leaf node
- Single child
- Two children (inorder successor)

---

## 📊 Time Complexity

| Operation  | Average |
|---|---|
| Insert     | O(log n) |
| Search     | O(log n) |
| Delete     | O(log n) |
| Traversal  | O(n) |

---

## 📌 Code

```python
class TreeNode:

    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None

    def __str__(self):
        return str(self.key)


class BinarySearchTree:

    def __init__(self):
        self.root = None

    def _insert(self, node, key):
        if node is None:
            return TreeNode(key)
        if key < node.key:
            node.left = self._insert(node.left, key)
        elif key > node.key:
            node.right = self._insert(node.right, key)
        return node

    def insert(self, key):
        self.root = self._insert(self.root, key)

    def _search(self, node, key):
        if node is None or node.key == key:
            return node
        if key < node.key:
            return self._search(node.left, key)
        return self._search(node.right, key)

    def search(self, key):
        return self._search(self.root, key)

    def _delete(self, node, key):
        if node is None:
            return node
        if key < node.key:
            node.left = self._delete(node.left, key)
        elif key > node.key:
            node.right = self._delete(node.right, key)
        else:
            if node.left is None:
                return node.right
            elif node.right is None:
                return node.left
            node.key = self._min_value(node.right)
            node.right = self._delete(node.right, node.key)
        return node

    def delete(self, key):
        self.root = self._delete(self.root, key)

    def _min_value(self, node):
        while node.left is not None:
            node = node.left
        return node.key

    def _inorder_traversal(self, node, result):
        if node:
            self._inorder_traversal(node.left, result)
            result.append(node.key)
            self._inorder_traversal(node.right, result)

    def inorder_traversal(self):
        result = []
        self._inorder_traversal(self.root, result)
        return result


bst = BinarySearchTree()
nodes = [50, 30, 20, 40, 70, 60, 80]

for node in nodes:
    bst.insert(node)

print("Search for 80:", bst.search(80))
print("Inorder traversal:", bst.inorder_traversal())

bst.delete(40)

print("Inorder traversal after deleting 40:", bst.inorder_traversal())
print("Search for 40:", bst.search(40))
```

---

## ▶️ How to Run

```bash
python bst.py
```

---

## 🧪 Example Output

```
Search for 80: 80
Inorder traversal: [20, 30, 40, 50, 60, 70, 80]
Inorder traversal after deleting 40: [20, 30, 50, 60, 70, 80]
Search for 40: None
```

---

## 📂 Project Structure

```
binary-search-tree-python/
├── bst.py
└── README.md
```

---

## 🧠 Skills Demonstrated

- Binary Search Tree fundamentals
- Recursive insertion, search, and deletion
- Tree traversal techniques
- Handling deletion edge cases
- Object-oriented programming in Python

---

## 🌍 Real-World Applications

Binary Search Trees are used in:

- Database indexing
- Search systems
- Sorted data storage
- File systems
- Symbol tables in compilers

---

## 🔮 Future Improvements

- [ ] AVL Tree balancing
- [ ] Red-Black Tree implementation
- [ ] BST visualization
- [ ] Interactive CLI
- [ ] Duplicate value handling

---

## 🛠️ Requirements

- Python 3.x
- No external libraries required

---

## 👨‍💻 Author

**Keshav Kumar Sharma**  
B.Tech CSE | Full Stack Development | Problem Solver | Open Source Contributor
