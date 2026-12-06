# K-th Ancestor in a Binary Tree (C++)

A data structures course project: given a binary tree, a node value and a number k, find the node's k-th ancestor. The 1st ancestor is the parent, the 2nd is the grandparent, and so on.

## How it works

One recursive search does all the work:

1. `find()` walks down the tree looking for the target value.
2. Once the target is found, every call on the way back up counts k down by one.
3. The node where k reaches 0 is the answer.

If the value isn't in the tree, or k is larger than the node's depth, the result is `-1`. Each node is visited at most once, so it runs in O(n) time.

## Run it

```
g++ "dsa project.cpp" -o kth_ancestor
./kth_ancestor
```

The example tree built in `main()`:

```
        1
       / \
      2   3
     / \
    4   5
   / \
  8   18
```

`findk(root, 2, 18)` asks for the 2nd ancestor of 18, so the program prints `2`.
