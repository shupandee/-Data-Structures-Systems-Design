# Data Structures & Systems Design — SE Intern Assessment

**Problems:** LRU Cache, Event Scheduler  
**Language:** Python 3.10+

---

## Table of Contents

1. [Problem 1 — LRU Cache](#problem-1--lru-cache)
   - [Approach](#approach)
   - [Implementation](#implementation)
   - [Test Cases](#test-cases)
2. [Problem 2 — Event Scheduler](#problem-2--event-scheduler)
   - [Approach](#approach-1)
   - [Implementation](#implementation-1)
   - [Test Cases](#test-cases-1)
3. [Analysis](#analysis)
   - [Time & Space Complexity](#time--space-complexity)
   - [Trade-offs: HashMap + Doubly Linked List](#trade-offs-hashmap--doubly-linked-list)
   - [Future-Proofing: Room Assignment](#future-proofing-room-assignment)
   - [Concurrency: Thread-Safe LRU Cache](#concurrency-thread-safe-lru-cache)

---

## Problem 1 — LRU Cache

### Approach

To get O(1) for both `get` and `put`, I used a hash map and a doubly linked list together.

The hash map stores `key -> node`, giving instant lookup. The doubly linked list maintains usage order — the node closest to the tail is the most recently used, and the one closest to the head is the least recently used. Because each node holds direct pointers to its previous and next neighbours, moving or removing any node is O(1) without any traversal.

I added two dummy sentinel nodes at either end (`head` and `tail`) to avoid writing boundary checks every time something is inserted or removed.

```
[head] <-> [LRU] <-> ... <-> [MRU] <-> [tail]
   ^                                      ^
evict from here                    insert here
```

### Implementation

```python
class Node:
    def __init__(self, key=0, value=0):
        self.key   = key
        self.value = value
        self.prev  = None
        self.next  = None


class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache    = {}       # key -> Node

        # sentinel nodes so inserts/removes never need null checks
        self.head      = Node()
        self.tail      = Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: Node) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def _insert_at_tail(self, node: Node) -> None:
        node.prev           = self.tail.prev
        node.next           = self.tail
        self.tail.prev.next = node
        self.tail.prev      = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._insert_at_tail(node)
        return node.value

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])

        node            = Node(key, value)
        self.cache[key] = node
        self._insert_at_tail(node)

        if len(self.cache) > self.capacity:
            lru = self.head.next
            self._remove(lru)
            del self.cache[lru.key]
```

### Test Cases

```python
if __name__ == "__main__":
    cache = LRUCache(2)

    cache.put(1, 1)
    cache.put(2, 2)
    print(cache.get(1))     # 1   -- key 1 is now MRU
    cache.put(3, 3)         # evicts key 2
    print(cache.get(2))     # -1  -- evicted
    cache.put(4, 4)         # evicts key 1
    print(cache.get(1))     # -1  -- evicted
    print(cache.get(3))     # 3
    print(cache.get(4))     # 4

    c1 = LRUCache(1)
    c1.put(1, 10)
    c1.put(2, 20)           # evicts key 1
    print(c1.get(1))        # -1
    print(c1.get(2))        # 20
```

Expected output:
```
1
-1
-1
3
4
-1
20
```

---

## Problem 2 — Event Scheduler

### Approach

**`can_attend_all`**

Sort events by start time, then do one pass comparing each event's start against the previous event's end. If any start is strictly less than the previous end, there is a conflict. Adjacent events where end equals start are fine.

**`min_rooms_required`**

The core observation is that you only need to know how many events are running at the same time, not which event is in which room.

I split the input into two sorted arrays: start times and end times. Then I walk through the start times with one pointer while tracking the earliest ending meeting with another. If a new meeting starts before the earliest current meeting ends, a new room is needed. If a meeting has already finished by the time the next one starts, that room gets reused. The peak value of rooms in use at any point is the answer.

Walkthrough with `[(9,11), (10,12), (11,13)]`:

```
starts = [9, 10, 11]
ends   = [11, 12, 13]

start=9,  ends[0]=11  ->  9 < 11, rooms=1
start=10, ends[0]=11  -> 10 < 11, rooms=2
start=11, ends[0]=11  -> 11 = 11, reuse room (advance end ptr), rooms=2

Answer: 2
```

### Implementation

```python
def can_attend_all(events: list[tuple[int, int]]) -> bool:
    """
    Returns True if all events can be attended with no overlaps.
    Adjacent events (end == next start) are allowed.

    Time:  O(n log n)
    Space: O(n)
    """
    if not events:
        return True

    sorted_events = sorted(events, key=lambda e: e[0])

    for i in range(1, len(sorted_events)):
        if sorted_events[i][0] < sorted_events[i - 1][1]:
            return False

    return True


def min_rooms_required(events: list[tuple[int, int]]) -> int:
    """
    Returns the minimum number of rooms to hold all events concurrently.

    Time:  O(n log n)
    Space: O(n)
    """
    if not events:
        return 0

    starts = sorted(e[0] for e in events)
    ends   = sorted(e[1] for e in events)

    rooms     = 0
    max_rooms = 0
    e         = 0

    for s in range(len(starts)):
        if starts[s] < ends[e]:
            rooms += 1
        else:
            e += 1
        max_rooms = max(max_rooms, rooms)

    return max_rooms
```

### Test Cases

```python
if __name__ == "__main__":
    e1 = [(9, 10), (10, 11), (11, 12)]
    e2 = [(9, 11), (10, 12)]
    e3 = [(9, 10), (10, 11), (9, 11)]

    print(can_attend_all(e1))        # True
    print(can_attend_all(e2))        # False
    print(can_attend_all(e3))        # False
    print(can_attend_all([]))        # True

    print(min_rooms_required(e1))    # 1
    print(min_rooms_required(e2))    # 2
    print(min_rooms_required(e3))    # 2
    print(min_rooms_required([]))    # 0

    print(min_rooms_required([(5, 10)]))                   # 1
    print(min_rooms_required([(1, 5), (1, 5), (1, 5)]))    # 3
```

Expected output:
```
True
False
False
True
1
2
2
0
1
3
```

---

## Analysis

### Time & Space Complexity

| Function | Time | Space |
|---|---|---|
| `LRUCache.get` | O(1) | O(1) |
| `LRUCache.put` | O(1) | O(1) |
| `LRUCache` total storage | — | O(capacity) |
| `can_attend_all` | O(n log n) | O(n) |
| `min_rooms_required` | O(n log n) | O(n) |

---

### Trade-offs: HashMap + Doubly Linked List

Each structure covers the weakness of the other.

A hash map alone is O(1) to look up a key but has no concept of order, so finding the LRU item would require scanning everything. A singly linked list preserves order but removing an arbitrary node takes O(n) because you have to walk to find its predecessor. A doubly linked list solves that — each node already knows its predecessor, so any removal is O(1) given just the node pointer. The hash map is what gives us that pointer instantly.

The main cost is memory: every node stores two extra pointers (`prev`, `next`) on top of the key and value. For most use cases this is fine.

The sentinel nodes (`head`, `tail`) are a small convenience. They mean every insert and remove follows the same code path with no special cases for empty lists or boundary positions.

Worth noting: Python's `collections.OrderedDict` is essentially this pattern implemented in C. The from-scratch version here is to show the mechanics clearly.

---

### Future-Proofing: Room Assignment

The two-pointer approach only counts rooms, it does not name them. To assign specific room names, the approach shifts to a min-heap of `(end_time, room_name)` plus a list of free rooms:

```python
import heapq

def assign_rooms(
    events: list[tuple[int, int]],
    room_names: list[str]
) -> dict[tuple[int, int], str]:
    """
    Assigns a named room to each event.
    Precondition: len(room_names) >= min_rooms_required(events)

    Time:  O(n log n)
    Space: O(n)
    """
    if not events:
        return {}

    sorted_events = sorted(events, key=lambda e: e[0])
    free_rooms    = list(room_names)
    active        = []               # min-heap: (end_time, room_name)
    assignment    = {}

    for start, end in sorted_events:
        while active and active[0][0] <= start:
            _, freed = heapq.heappop(active)
            free_rooms.append(freed)

        room = free_rooms.pop()
        assignment[(start, end)] = room
        heapq.heappush(active, (end, room))

    return assignment


# Example:
events = [(9, 10), (9, 11), (10, 12)]
rooms  = ["Room A", "Room B", "Room C"]
print(assign_rooms(events, rooms))
# {(9, 10): 'Room C', (9, 11): 'Room B', (10, 12): 'Room C'}
# Room C finishes at 10 and gets reused for the (10, 12) slot
```

The heap keeps the soonest-to-free room at the top, so rooms get reclaimed as early as possible.

---

### Concurrency: Thread-Safe LRU Cache

Without synchronisation, two threads calling `put` at the same time could both see `len(cache) == capacity`, both trigger eviction, and end up corrupting the linked list. Three ways to handle this:

**Option A — Single lock**

Wrap `get` and `put` with a `threading.Lock`. Only one thread accesses the cache at a time. Simple and correct, but all operations are serialised.

```python
import threading

class ThreadSafeLRUCache(LRUCache):
    def __init__(self, capacity: int):
        super().__init__(capacity)
        self._lock = threading.Lock()

    def get(self, key: int) -> int:
        with self._lock:
            return super().get(key)

    def put(self, key: int, value: int) -> None:
        with self._lock:
            return super().put(key, value)
```

**Option B — Read/write lock**

In theory, concurrent reads are safe since they do not modify state. A `RWLock` allows multiple simultaneous readers but blocks writers. In practice, `get` in an LRU cache does mutate state (it promotes the accessed node to MRU), so this only works cleanly if the lookup and the promotion are split into two separate steps.

**Option C — Sharded cache**

Split the key space across N independent sub-caches, each with its own lock. Threads hitting different shards never block each other. The trade-off is that capacity per shard is approximate — uneven key distribution means some shards may fill up and evict earlier than others.

```python
class ShardedLRUCache:
    def __init__(self, total_capacity: int, num_shards: int = 8):
        cap          = max(1, total_capacity // num_shards)
        self._shards = [ThreadSafeLRUCache(cap) for _ in range(num_shards)]
        self._n      = num_shards

    def _shard(self, key: int) -> ThreadSafeLRUCache:
        return self._shards[hash(key) % self._n]

    def get(self, key: int) -> int:
        return self._shard(key).get(key)

    def put(self, key: int, value: int) -> None:
        self._shard(key).put(key, value)
```

Option A is the right starting point. Options B and C are only worth the added complexity if profiling shows lock contention is actually a bottleneck.

---

## Running the Code

No external dependencies — standard Python 3.10+ only.

```bash
python lru_cache.py
python event_scheduler.py
```
