# Third Maximum Distinct Number in List in Java

#### Problem Statement
[https://codezym.com/question/306-third-max-in-list](https://codezym.com/question/306-third-max-in-list)

Keep the three largest **distinct** values seen so far in three slots, `first`, `second` and `third`. Each new value is skipped if it equals one of them, otherwise it is slotted in and the smaller ones shift down. One pass with constant work per value gives `O(n)`. The slots start as `null` (boxed `Long` values) rather than as the smallest integer, because the smallest integer itself can appear in the list.

---

## Approach 1: Sort the Distinct Values

Put the values in a set, sort them in descending order and pick the third.

```java
TreeSet<Integer> distinct = new TreeSet<>(Collections.reverseOrder());
distinct.addAll(nums);
if (distinct.size() < 3) {
    return distinct.first();
}
Iterator<Integer> it = distinct.iterator();
it.next();
it.next();
return it.next();
```

### What Is the Problem?

It is correct and short, but sorting costs `O(n log n)`, and the problem asks for `O(n)`. We only care about three values, so sorting everything is more than we need.

---

## Approach 2: Three Slots in One Pass

### Updating the Slots

For each `value`:

- If it equals `first`, `second` or `third`, skip it. Duplicates count once.
- If `first` is empty or `value > first`: shift `second` to `third`, `first` to `second`, and put `value` in `first`.
- Else if `second` is empty or `value > second`: shift `second` to `third` and put `value` in `second`.
- Else if `third` is empty or `value > third`: put `value` in `third`.

At the end, return `third` if it was filled, otherwise `first`.

### Why Not Start From the Smallest Integer?

A common trick is to start all three slots at `Integer.MIN_VALUE`. That breaks for `[1, 2, -2147483648]`: the third value really is `-2147483648`, but it would look like an empty slot and we would wrongly return `2`. Empty markers avoid that.

### Dry Run

`nums = [9, 2, 9, 6, 6, 1]`.

| Value | first | second | third |
|:---|:---|:---|:---|
| 9 | 9 | empty | empty |
| 2 | 9 | 2 | empty |
| 9 | skipped | | |
| 6 | 9 | 6 | 2 |
| 6 | skipped | | |
| 1 | 9 | 6 | 2 |

`third = 2`, so the answer is `2`.

### Java Code

```java
import java.util.*;

public class ThirdMaximumDistinctNumber {

    public ThirdMaximumDistinctNumber() {
    }

    public int thirdMax(List<Integer> nums) {
        // The three largest distinct values seen so far, null while not found yet
        Long first = null, second = null, third = null;
        for (int number : nums) {
            long value = number;
            if ((first != null && value == first) || (second != null && value == second)
                    || (third != null && value == third)) {
                continue;
            }
            if (first == null || value > first) {
                third = second;
                second = first;
                first = value;
            } else if (second == null || value > second) {
                third = second;
                second = value;
            } else if (third == null || value > third) {
                third = value;
            }
        }
        return (int) (third == null ? first : third).longValue();
    }
}
```

### Complexity

- **Time:** `O(n)`.
- **Space:** `O(1)`.
