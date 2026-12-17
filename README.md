<div align="center">

# Data Structures

**Basic data structures in C++, built from scratch with templates and linked lists.**

A list, a stack, a queue and a priority queue, each in its own header, plus a small test program.

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

</div>

---

## Overview

Every structure is a class template (`template<class T>`) backed by a singly linked list of heap-allocated nodes. No STL containers are used. Each class keeps a pointer to its first node and a `size` counter.

## Structures

| Header | Class | How it works | Public operations |
| --- | --- | --- | --- |
| [`list.h`](list.h) | `list<T>` | Singly linked list. | `insert(val)` appends at the tail, `insert_at_head(val)`, `remove()` deletes the tail node, `remove_at_head()`, `search(val)` returns the 0-based position of a value, `operator[]`, `top_value()` returns the head node, `getsize()`, `display()` |
| [`stack.h`](stack.h) | `stack<T>` | Linked list where new nodes go on top (LIFO). | `push(val)`, `pop()` removes and returns the top value, `operator[]` (0 is the top), `getsize()`, `display()` |
| [`queue.h`](queue.h) | `queue<T>` | Linked list; values join at the tail and leave from the front (FIFO). | `enque(val)`, `deque()` removes the front, `gettop()` returns the front value, `search(val)` returns `true`/`false`, `operator[]`, `getsize()`, `display()` |
| [`priority_queue.h`](priority_queue.h) | `pqueue<T>` | Sorted linked list. `enqueue` walks the list and inserts the value before the first larger one, so the smallest value is always at the front. | `enqueue(val)`, `deque()` removes the front (smallest), `gettop()`, `search(val)`, `operator[]`, `getsize()`, `display()` |

`display()` prints the values from front to back on one line.

## Build and run

```bash
git clone https://github.com/talha-shahzad/data-structures.git
cd data-structures
g++ test.cpp -o test
./test
```

[`test.cpp`](test.cpp) creates one object of each structure with `int` values. It pushes 0-9 onto the stack and pops them all, then inserts 0-9 into the list and removes them all, calling `display()` after each. The queue and priority queue checks are written in the file but commented out; uncomment them to try those structures.

## Using a structure in your own code

The headers do not include `<iostream>` themselves, so include it first:

```cpp
#include <iostream>
#include "stack.h"

int main() {
    stack<int> s;
    s.push(1);
    s.push(2);
    std::cout << s.pop() << std::endl;   // prints 2
}
```

## License

Released under the [MIT License](LICENSE).
