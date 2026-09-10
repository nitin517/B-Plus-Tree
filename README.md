# B+ Tree Implementation

A C++17 implementation of a **B+ Tree** supporting insertion, search, deletion, node splitting, and sequential traversal of leaf nodes.

## Features

* Insert key-value pairs
* Search for keys efficiently
* Delete keys from the tree
* Automatic splitting of full nodes
* Node merging and redistribution during deletion
* Linked leaf nodes for sequential traversal
* File-based storage for associated records
* Configurable internal and leaf node capacities
* Test suite for core operations and edge cases

## Tech Stack

* **C++17**
* **CMake**
* **Make**
* **Git**

## Project Structure

```text
B-Plus-Tree/
│
├── include/
│   └── bptree/
│       └── bptree.hpp
│
├── src/
│   └── bptree.cpp
│
├── tests/
│   └── test_suite.sh
│
├── examples/
│   └── ...
│
├── DBFiles/
│   └── ...
│
├── docs/
│   └── ...
│
├── CMakeLists.txt
├── Makefile
├── .gitignore
└── README.md
```

## How B+ Tree Works

A B+ Tree is a balanced tree data structure commonly used for indexing and storage systems.

In this implementation:

* Internal nodes store keys used for navigation.
* Leaf nodes store the actual keys and associated data pointers.
* Leaf nodes are connected using a `next` pointer.
* All leaf nodes exist at the same depth.
* Full nodes are split during insertion.
* Underflowing nodes are handled during deletion.

### Node Configuration

The tree allows separate limits for internal and leaf nodes:

```cpp
bptree::BPTree tree(4, 3);
```

Here:

* `4` → maximum internal node child capacity
* `3` → maximum leaf node key capacity

## Basic Usage

```cpp
#include <bptree/bptree.hpp>

int main() {
    bptree::BPTree tree(4, 3);

    FILE* file = fopen("DBFiles/101.txt", "w");
    fprintf(file, "Student 21 89\n");

    tree.insert(101, file);

    fclose(file);

    tree.search(101);

    tree.display(tree.getRoot());

    tree.removeKey(101);

    return 0;
}
```

## Core Operations

### Insert

```cpp
tree.insert(key, filePtr);
```

The insertion process:

1. Traverse the tree to locate the appropriate leaf.
2. Insert the key if space is available.
3. Split the leaf when it becomes full.
4. Propagate the split to the parent when required.
5. Continue splitting upward if necessary.

### Search

```cpp
tree.search(key);
```

Search first traverses the internal nodes to locate the appropriate leaf and then searches within that leaf.

### Delete

```cpp
tree.removeKey(key);
```

Deletion removes the key from the appropriate leaf and handles node underflow through the tree's deletion logic.

### Display

```cpp
tree.display(tree.getRoot());
```

Displays the hierarchical structure of the tree.

```cpp
tree.seqDisplay(tree.getRoot());
```

Traverses the linked leaf nodes sequentially.

## API

### BPTree

```cpp
BPTree();
BPTree(int degreeInternal, int degreeLeaf);

void insert(int key, FILE* filePtr);
void search(int key);
void removeKey(int key);

void display(Node* cursor);
void seqDisplay(Node* cursor);

Node* getRoot();
int getMaxIntChildLimit();
int getMaxLeafNodeLimit();
void setRoot(Node* ptr);
```

## Building the Project

### Using Make

```bash
make
```

Run the example:

```bash
./basic_usage
```

Run tests:

```bash
make test
```

Clean the build:

```bash
make clean
```

### Using CMake

```bash
mkdir build
cd build
cmake ..
cmake --build . --parallel
```

Run tests:

```bash
ctest --verbose
```

## Testing

The project includes tests covering:

* Basic insertion
* Searching
* Deletion
* Node splitting
* Tree balancing
* Edge cases
* Sequential traversal

Run:

```bash
make test
```

or:

```bash
./tests/test_suite.sh
```

## Complexity

For a balanced B+ Tree:

| Operation | Complexity |
| --------- | ---------- |
| Search    | O(log n)   |
| Insert    | O(log n)   |
| Delete    | O(log n)   |

Sequential traversal of leaf nodes takes **O(n)** for visiting `n` stored keys.

## Future Improvements

* Support generic key and value types
* Improve disk-based persistence
* Add range-query APIs
* Improve memory management and ownership
* Add benchmarking for different node capacities
