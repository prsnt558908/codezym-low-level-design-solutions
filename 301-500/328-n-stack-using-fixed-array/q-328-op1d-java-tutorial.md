# Design N-Stack Using a Fixed-Size Array in Java

#### Problem Statement
[https://codezym.com/question/328-n-stack-using-fixed-array](https://codezym.com/question/328-n-stack-using-fixed-array)

Do not give each stack its own part of the array. Instead, treat every array slot as a node of a linked list.

Each stack is a linked list of slots, from its top down to its bottom. All the empty slots form one more linked list, called the **free list**. `push` takes a slot from the free list and puts it on top of a stack. `pop` takes the top slot of a stack and gives it back to the free list. Both run in `O(1)`, and no stack ever wastes space another stack could use.

---

## A Word on Design Patterns

It is tempting to bring in a **Strategy** pattern for "how space is allocated" or a **Factory** that builds stack objects. Neither helps here. There is only one allocation rule and one kind of stack, so those patterns only add classes.

The idea that does fit is the one behind an **object pool**: slots are never created or destroyed, they are handed out and taken back. A free list is exactly that pool, kept inside plain arrays.

---

## Approach 1: Split the Array Into Equal Parts

Give each stack its own block of `capacity / numberOfStacks` slots.

```java
int blockSize = capacity / numberOfStacks;
// stack s owns slots [(s - 1) * blockSize, s * blockSize)
int[] size = new int[numberOfStacks + 1];

public boolean push(int value, int stackNumber) {
    if (size[stackNumber] == blockSize) {
        return false; // full, even if other blocks are empty
    }
    values[(stackNumber - 1) * blockSize + size[stackNumber]++] = value;
    return true;
}
```

### What Is the Problem?

The problem says empty space left by one stack must stay available to the other stacks. With fixed blocks it does not.

In Example 2 we have 2 stacks and capacity 3. Stack 2 gets only one slot, so pushing `9` and then `11` onto it fails, even though the array still has free room.

Another idea is to keep each stack in one solid block and **shift** the blocks to the right when one of them grows. That respects the sharing rule, but a single push may move up to `capacity` values. With a million calls and a million slots, that is far too slow.

---

## Approach 2: Linked Stacks Inside the Array With a Free List

### Key Observation

A stack only ever touches its top. It never needs its values to sit next to each other in memory. It only needs to know, for each value, **which value is below it**.

So we keep three arrays:

- `values[i]`: the number stored in slot `i`.
- `next[i]`: for a used slot, the slot just below it in the same stack. For a free slot, the next free slot. `-1` means "nothing".
- `top[s]`: the slot holding the top of stack `s`, or `-1` if stack `s` is empty.

And one number, `freeHead`, the first slot of the free list. At the start every slot is free and linked in order: `0 → 1 → 2 → ... → capacity - 1`.

### Push

1. If `freeHead == -1`, the array is full. Return `false`.
2. Take `slot = freeHead` and move `freeHead` to `next[slot]`.
3. Store the value, link `next[slot]` to the old top of the stack, and make `slot` the new top.

### Pop

1. If `top[s] == -1`, the stack is empty. Return `-1`.
2. Take `slot = top[s]` and move the top down to `next[slot]`.
3. Put `slot` back at the front of the free list and return its value.

A slot freed by one stack goes straight back to the shared free list, so any stack can use it next. And no value ever moves, so the order inside every other stack stays the same.

### Dry Run

Example 2: `NStack(2, 3)`. At the start the free list is `0 → 1 → 2`.

| Call | Slot used | top[1] | top[2] | freeHead | Returns |
|:---|:---:|:---:|:---:|:---:|:---:|
| push(7, 1) | 0 | 0 | -1 | 1 | true |
| push(9, 2) | 1 | 0 | 1 | 2 | true |
| push(11, 2) | 2 | 0 | 2 (then 1 below) | -1 | true |
| push(13, 1) | none | 0 | 2 | -1 | false |
| pop(2) | 2 | 0 | 1 | 2 | 11 |
| push(13, 1) | 2 | 2 (then 0 below) | 1 | -1 | true |

Slot `2` was used by stack 2, freed by `pop`, and then used by stack 1.

### Java Code

```java
public class NStack {

    int[] values;   // the one shared array
    int[] next;     // used slot: slot just below it. free slot: next free slot. -1 = none
    int[] top;      // top[s] = slot holding the top of stack s, -1 if empty
    int freeHead;   // first free slot, -1 when the array is full

    public NStack(int numberOfStacks, int capacity) {
        values = new int[capacity];
        next = new int[capacity];
        top = new int[numberOfStacks + 1]; // stacks are numbered from 1
        for (int s = 0; s <= numberOfStacks; s++) {
            top[s] = -1;
        }

        // at the start every slot is free: 0 -> 1 -> 2 -> ... -> capacity - 1
        for (int i = 0; i < capacity - 1; i++) {
            next[i] = i + 1;
        }
        next[capacity - 1] = -1;
        freeHead = 0;
    }

    public boolean push(int value, int stackNumber) {
        if (freeHead == -1) {
            return false; // no free slot anywhere in the array
        }
        // take the first free slot
        int slot = freeHead;
        freeHead = next[slot];

        // place it on top of the chosen stack
        values[slot] = value;
        next[slot] = top[stackNumber];
        top[stackNumber] = slot;
        return true;
    }

    public int pop(int stackNumber) {
        int slot = top[stackNumber];
        if (slot == -1) {
            return -1; // this stack is empty
        }
        // the slot below becomes the new top
        top[stackNumber] = next[slot];

        // give the slot back to the free list
        next[slot] = freeHead;
        freeHead = slot;
        return values[slot];
    }
}
```

We use plain `int` arrays and no node objects. With up to a million slots, creating an object per value would cost much more memory and time.

### Complexity

- **Time:** `O(1)` for every `push` and `pop`. Building the free list in the constructor is `O(capacity + numberOfStacks)`.
- **Space:** `O(capacity + numberOfStacks)` for the three arrays.
