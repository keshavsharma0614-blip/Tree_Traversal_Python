🌳 Binary Search Tree (BST) in Python

A clean and well-structured implementation of a Binary Search Tree (BST) in Python.
This project demonstrates the essential BST operations including insertion, search, deletion, and inorder traversal.

✨ Features

✔️ Insert nodes into the BST
✔️ Search for any value in O(log n) average time
✔️ Delete nodes (handles all 3 cases: leaf, single child, two children)
✔️ Inorder traversal to print sorted output
✔️ Fully object-oriented and beginner-friendly

📌 Code Implementation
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

print('Search for 80:', bst.search(80))
print("Inorder traversal:", bst.inorder_traversal())

bst.delete(40)
print('Inorder traversal after deleting 40:', bst.inorder_traversal())
print("Search for 40:", bst.search(40))

🧪 Example Usage
👉 Insert Nodes

Input data:

[50, 30, 20, 40, 70, 60, 80]

👉 Search Example
Search for 80: 80

👉 Inorder Traversal
Inorder traversal: [20, 30, 40, 50, 60, 70, 80]

👉 Delete a Node

Deleting: 40

After deletion:

Inorder traversal after deleting 40: [20, 30, 50, 60, 70, 80]
Search for 40: None

📂 Project Structure
├── bst.py
├── README.md

🎯 Learning Objectives

This project helps you understand:

How Binary Search Trees work internally

Recursive insertion, search, and deletion

Tree traversal techniques

Handling edge cases in tree deletion

🛠️ Requirements

Python 3.x

No external libraries needed

📘 License

Free to use for learning or project development.
