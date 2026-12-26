# Primes That Stay Prime as Last Digits Are Removed in Java

#### Problem Statement
[https://codezym.com/question/512-trim-primes](https://codezym.com/question/512-trim-primes)

Checking one number is easy: keep removing its last digit and test every number that is left for primality. Listing them up to a huge limit needs the opposite direction. Remove the last digit of a trim prime with two or more digits and you get a shorter trim prime, so every trim prime is a shorter one with one digit added at the end. We start from `2, 3, 5, 7` and grow numbers one digit at a time, keeping only the primes. The growth dies out on its own after 8 digits: there are only 83 trim primes in total and the largest is `73,939,133`, so the work does not depend on how big `limit` is. These numbers are also known as right-truncatable primes.

---

## Checking One Number

Test if a number is prime with trial division. `n` is prime if no number from `2` up to `√n` divides it, and after `2` only odd divisors need to be tried. For `n` up to `10^9` that is at most about `16,000` divisions.


`isTrimPrime(n)` follows the definition. Test `n`, remove its last digit with `n / 10`, test again, and stop when nothing is left. If any number along the way is not prime, `n` is not a trim prime.

- `3797 → 379 → 37 → 3` are all prime, so `3797` is a trim prime.
- `41` is prime but `4` is not, so `41` fails.


A number up to `10^9` has at most 10 digits, so this is at most 10 prime checks.

---

## Approach 1: Test Every Number Up to `limit`

For `listTrimPrimes`, run the same check on every number from `2` to `limit`.

```java
List<Long> result = new ArrayList<>();
for (long x = 2; x <= limit; x++) {
    long rest = x;
    while (rest > 0 && isPrime(rest)) {
        rest = rest / 10;
    }
    if (rest == 0) { // every number on the way was prime
        result.add(x);
    }
}
```

### What Is the Problem?

`limit` can be `10^18`. Even at a billion numbers per second, this loop would run for more than 30 years.

---

## Approach 2: Grow Trim Primes Digit by Digit

### Every Trim Prime Has a Trim Prime Parent

Remove the last digit of a trim prime with two or more digits, and by the definition what is left is again a trim prime. So every trim prime is some shorter trim prime with one digit appended.


This means we never need to look at any other numbers. Start from the four one-digit trim primes and keep appending digits, keeping only the results that are prime.

### Only 1, 3, 7 and 9 Can Be Appended

A prime with two or more digits cannot end in an even digit, because it would be divisible by `2`, or in `5`, because it would be divisible by `5`. So from each trim prime we only try the last digits `1, 3, 7, 9`.

### Levels Stay Sorted

Group the numbers by how many digits they have, one level at a time.

- If a level is sorted, the next level built from it is sorted too. For parents `p < q`, every child of `p` is at most `10p + 9`, which is smaller than `10q + 1`, the smallest child of `q`.
- Every number on a level is bigger than every number on the levels before it, since it has more digits.


So adding levels one after another produces the answer already in ascending order, and the first number bigger than `limit` tells us we can stop.

### The Growth Ends on Its Own

The levels hold 4, 9, 14, 16, 15, 12, 8 and 5 numbers. None of the five 8-digit trim primes can be extended to a 9-digit prime, so the next level is empty and the loop ends. Even for `limit = 10^18`, only 83 numbers are ever expanded.

### Dry Run

`listTrimPrimes(300)`

| Digits | Trim primes on this level | Added to the answer |
|:---|:---|:---|
| 1 | 2, 3, 5, 7 | all 4 |
| 2 | 23, 29, 31, 37, 53, 59, 71, 73, 79 | all 9 |
| 3 | 233, 239, 293, 311, 313, 317, 373, 379, 593, 599, 719, 733, 739, 797 | 233, 239, 293, then stop at 311 |


`41` never shows up: `4` is not prime, so nothing starting with `4` is ever built. And `53` has no children, since `531`, `533`, `537` and `539` are all composite.


The answer is `[2, 3, 5, 7, 23, 29, 31, 37, 53, 59, 71, 73, 79, 233, 239, 293]`.

### Java Code

```java
import java.util.*;

public class TrimPrime {

    public TrimPrime() {
    }

    public boolean isTrimPrime(int n) {
        // n and every number left after removing last digits must be prime
        while (n > 0) {
            if (!isPrime(n)) {
                return false;
            }
            n = n / 10;
        }
        return true;
    }

    public List<Long> listTrimPrimes(long limit) {
        List<Long> result = new ArrayList<>();
        // All trim primes with the same number of digits, in ascending order
        List<Long> level = new ArrayList<>(Arrays.asList(2L, 3L, 5L, 7L));
        int[] lastDigits = {1, 3, 7, 9};
        while (!level.isEmpty()) {
            List<Long> nextLevel = new ArrayList<>();
            for (long prime : level) {
                if (prime > limit) {
                    break; // the rest of this level and every longer number are bigger
                }
                result.add(prime);
                for (int digit : lastDigits) {
                    long longer = prime * 10 + digit;
                    if (isPrime(longer)) {
                        nextLevel.add(longer);
                    }
                }
            }
            level = nextLevel;
        }
        return result;
    }

    // Trial division: try 2, then every odd divisor up to the square root
    boolean isPrime(long n) {
        if (n < 2) {
            return false;
        }
        if (n % 2 == 0) {
            return n == 2;
        }
        for (long divisor = 3; divisor * divisor <= n; divisor += 2) {
            if (n % divisor == 0) {
                return false;
            }
        }
        return true;
    }
}
```

### Complexity

- **`isTrimPrime`:** at most 10 prime checks on numbers up to `10^9`, so `O(d * √n)` for `d` digits.
- **`listTrimPrimes`:** at most 83 trim primes are expanded, each with 4 prime checks on numbers below `10^9`. That is at most 332 prime checks, however big `limit` is.
- **Space:** `O(1)` beyond the answer, which never holds more than 83 numbers.
