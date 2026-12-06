# DSA Patterns

## Palindrome
- Core property: symmetry
- Checking a known substring → compare ends inward
- Finding longest palindrome → expand around center
- Odd center → (i, i)
- Even center → (i, i+1)

## Binary Exponentiation / Exponentiation by Squaring
- Core idea: halve the exponent, square the base
- Instead of multiplying x by itself y times → break the power into pairs
- Even exponent → x^y = x^(y/2) * x^(y/2) = (x^(y/2))²
- Odd exponent → take one x separately, then handle the remaining even exponent
- num → keeps growing into x², x⁴, x⁸, ... by squaring
- pow → keeps shrinking by half
- result → accumulates the powers needed when pow is odd (which is 1 [base power for collection] and any other odd power that comes before )
- Each step halves the exponent → O(log y) instead of O(y)
- Often combined with % MOD to prevent huge intermediate values

## Fact about prime number
- A square of prime number will always have exactly 3 factors

## Distinct subsequences — counting instead of generating
- Recursive generation: extend every previously generated subsequence with the current character.
- If only the count is needed, we may be able to count these extensions instead of constructing them.
- Repeated characters can create duplicate resulting subsequences.
- For distinct subsequences, track/count results by their ending character to handle those duplicates.

## Rectangle Overlap
Core property:
- Treat each rectangle as an X range and a Y range.
- Rectangles overlap iff their X ranges overlap AND their Y ranges overlap and they have parallel edges to X and Y axis.
- Use strict `<` / `>` because touching edges does not count as overlap and if edges touching counts then use `>=` / `<=`.

X overlap:
`x1_max > x2_min && x1_min < x2_max`

Y overlap:
`y1_max > y2_min && y1_min < y2_max`

## Prime Factorization
- Every integer n > 1 can be expressed as a product of prime factors.
- If I repeatedly remove all allowed prime factors and something > 1 remains, that remainder contains another prime factor.

## Prefix Sum
- `Find sum of any range` A → B.
- This can let me treat a range as something to remove from / keep from the total.

## Modulo Pattern (Generated numbers based on previous state)
- When a process repeatedly generates values and we only care about their remainder % k, there are only k possible states (0 ... k-1).
- Track the remainder instead of the actual value, especially when the generated value can become huge.
- If a remainder repeats and the next state depends only on the current remainder, the process is cycling.
- Therefore, after checking k states, we know whether the target remainder (usually 0) can ever be reached.

## Regex — Lookaround
- (?=...) → positive lookahead → finds position before a pattern.
- (?<=...) → positive lookbehind → finds position after a pattern.

They check the surrounding characters without consuming them due to capturing `()`

**Example**:
/(?=\()|(?<=\))/ → split at positions before ( or after ).

## Recursion
- `Subproblem Recursion`: If someone gives me the answer for the smaller/remaining part, I know how to get the answer for the whole problem
```js
function solve(input) {
    // 1. Base case
    if (input is small enough) {
        return baseAnswer;
    }

    // 2. Take/cut one part
    let current = ...;

    // 3. Create the remaining smaller problem
    let remaining = ...;

    // 4. Solve the smaller problem
    let result = solve(remaining);

    // 5. Combine current part with recursive answer
    return combine(current, result);
}
```

## DSA — Reuse Previous Information
- **Reuse previous results** → Use what we already calculated instead of starting from scratch.
- **Find what changes** → Check which values are affected by the new input.
- **Calculate the difference** → Find how much a value changes instead of calculating it again.
- **Key question** → Can I use the previous result to calculate the next one?

## Backtracking: Take / Don't Take
- **Choices:** Take or don't take the current element.
- **Base case:** All elements processed → save the current result.
- **Branching:** Explore each choice recursively.
- **State management:** Copy the current state or make a choice, recurse, then undo it (`pop()`).
- **Complexity:** Depends on the number of choices, recursion depth, and work done at each step.

**Key idea:** Make a choice → explore → undo the choice when necessary → explore the next choice.

## Bitwise AND — Property

If

```python
a & b == k
b & c == k
```

Then

```python
a & b & c == k
```

**Why?** Every set bit in `k` must be set in all operands. AND preserves only the bits common to every operand.

**Generalization:** If every consecutive pair in a chain has AND equal to the same `k`, the AND of the entire chain is also `k`.

**Condition:** All pairwise AND results must equal the same `k`.

## Modifying prefix and suffix

When operations modify prefixes and suffixes, investigate whether the untouched middle portion must satisfy the a certain criteria (Example: Contiguous).

## Queue (FIFO — First In, First Out)
- Processes elements in order of arrival (insertion order).
- **Enqueue:** Insert element in the queue
- **Dequeue:** Remove element from the queue
- **Peek:** Access element at front or rear depending on the type.

**When to use:**
- BFS (level-order traversal in trees/graphs).
- Task scheduling and request processing.
- Buffering incoming data.

### Circular Queue

- FIFO data structure implemented using a circular arrangement.
- Reuses empty spaces created by dequeue operations.
- Uses modulo (%) to wrap front/rear around the array.
- Avoids wasted space in fixed-size queues.

**When to use:**
- CPU Round Robin Scheduling.
- Network and streaming buffers.
- Producer-Consumer problems.
- Fixed-size buffering systems.


### Deque (Double-Ended Queue)

- Allows insertion and deletion from both ends.
- Common implementation: Doubly Linked List (head + tail).
- Each node maintains prev and next pointers.

**Operations:**
- pushFront / pushBack — O(1)
- popFront / popBack — O(1)
- peekFront / peekBack — O(1)

**When to use:**
- Sliding Window Maximum/Minimum.
- Palindrome checking.
- 0-1 BFS.
- Processing elements from both ends.
