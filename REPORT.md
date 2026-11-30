# BloodRoute: Technical Report

**Course:** BIC2214 Data Structures & Algorithms
**Project:** BloodRoute, an emergency blood donor matching and routing system for Bangladesh
**Language:** Java (JDK 17+), no external libraries
**Team:** _[Name 1 – ID]_, _[Name 2 – ID]_, _[Name 3 – ID]_, _[Name 4 – ID]_

---

## 1. Problem Statement

When a patient needs blood urgently, hospital staff usually phone donors one by one from a list, without knowing who is closest or who can actually give to that patient. Time is lost calling donors with the wrong blood group or who live far away.

BloodRoute solves this. Given the hospital and the patient's blood group, it:

1. finds every registered donor whose blood is **compatible** with the patient (ABO/Rh rules), and
2. ranks them by **shortest road distance** to the hospital over a road network of Bangladesh,

so staff can call the nearest suitable donor first.

**Scope.** 88 locations (hospitals and highway junctions) across all 8 divisions of Bangladesh, 128 two-way road segments, and 50 pre-loaded donors. Users can add and remove donors. Data is held in memory for the session.

---

## 2. Functional Requirements

| # | Requirement | Input | Output |
|---|---|---|---|
| FR1 | Load the road network | Built-in locations and road segments | Graph with 88 vertices and 128 two-way edges |
| FR2 | Display the road network | Menu option 1 | Every location with its connected roads and distances (adjacency list) |
| FR3 | Display all donors | Menu option 2 | Table of ID, name, blood group, area, phone and status |
| FR4 | Search a donor by ID | Donor ID, e.g. `D-101` | Donor details, or "not found" |
| FR5 | Search donors by name | Part of a name | All donors whose name contains it |
| FR6 | Emergency blood request | Hospital node ID and patient blood group | Compatible available donors ranked nearest-first, with distance, travel time and route |
| FR7 | Show the route | A matched donor | Ordered list of locations from hospital to donor (path), drawn on the map |
| FR8 | Register a donor (insert) | ID, name, blood group, location, phone, address | Donor added; duplicates and bad input rejected |
| FR9 | Remove a donor (delete) | Donor ID | Donor removed, or "not found" |
| FR10 | Show the algorithm step by step | Toggle in the web UI | Animated trace of Dijkstra visiting locations and checking roads |
| FR11 | Run the test suite | Menu option 8 or `test.bat` | Pass/fail for 33 test cases |

The same features are available in two interfaces: a **console menu** (`Main.java`) and a **web map** (`http://localhost:8080`, served by the built-in Java HTTP server).

---

## 3. Data Structure Design (maximum 3)

All three data structures are written by the team from scratch in `src/bloodroute/ds/`. None of them wraps `java.util` collections.

### DS 1: Graph (weighted adjacency list), `Graph.java`

- **Stores:** the road network. Each vertex is a `LocationNode` (hospital or junction, with GPS coordinates). Each edge is a road with its length in km.
- **Layout:** an array of vertices `LocationNode[]` plus, for every vertex, a `CustomLinkedList<Edge>` of its outgoing roads.
- **Operations:** `addVertex`, `addEdge` (rejects negative distances), `getNeighbors`, `getNode` (bounds-checked).

### DS 2: Min-Heap Priority Queue, `CustomMinHeap.java`

- **Stores:** `(vertexId, distance)` pairs. The pair with the smallest distance is always at the root.
- **Layout:** a binary heap in a resizable array. Children of index `i` are at `2i+1` and `2i+2`.
- **Operations:** `insert` (sift up), `extractMin` (sift down), `peek`, `isEmpty`, `size`. Empty `extractMin`/`peek` throws `NoSuchElementException`.
- **Used for:** (a) choosing the next closest location in Dijkstra; (b) ranking matched donors nearest-first.

### DS 3: Singly Linked List, `CustomLinkedList.java`

- **Stores:** the donor registry, each vertex's edge list, the reconstructed route path, and result lists.
- **Layout:** generic `Node<E>` chain with `head` and `tail` pointers, and a custom `Iterator` so it works with for-each loops.
- **Operations:** `addLast` (insert), `addFirst`, `remove` (delete head, middle or tail), `get`, `size`, `isEmpty`, `clear`, and traversal.

**Supporting Java (not counted as project data structures):** plain arrays for Dijkstra's `distances[]` and `parent[]`, and `HashMap` only inside the web server to parse HTTP query strings. No `ArrayList`, `LinkedList`, `PriorityQueue` or `TreeMap` is used for the core logic.

---

## 4. Justification for the Selected Data Structures

| Structure | Why it fits this problem | Why not the alternative |
|---|---|---|
| **Graph (adjacency list)** | A road network is naturally a graph: places are vertices, roads are weighted edges. The network is **sparse** (88 vertices, 128 roads, about 3 roads per place), so an adjacency list uses O(V + E) memory and lets Dijkstra visit only the roads that actually exist. | An adjacency **matrix** would need 88 × 88 = 7,744 cells, almost all empty, and scanning a row costs O(V) even for a place with 2 roads. |
| **Min-heap** | Dijkstra repeatedly asks "which unvisited place is closest?" A min-heap answers in O(log V). The same heap also ranks matched donors by distance. | Scanning an unsorted array for the minimum each time costs O(V), making Dijkstra O(V²). |
| **Singly linked list** | Donors are added and removed at run time and the count is not known in advance. Appending at the tail is O(1) with no resizing, and every use is a front-to-back traversal (filtering, listing, path building), which a linked list does well. | A fixed array would need a maximum size and shifting on delete. Random access by index (the array's strength) is not needed here. |

**Operations mapped to structures**

| Feature | Structure | Operation |
|---|---|---|
| Register donor | Linked List | Insert (`addLast`) |
| Remove donor | Linked List | Search, then delete (`remove`) |
| List donors / filter compatible | Linked List | Traversal |
| Load roads | Graph | `addVertex`, `addEdge` |
| Find shortest routes | Graph + Min-Heap | Traversal of neighbours, `insert`, `extractMin` |
| Rank donors nearest-first | Min-Heap | `insert` all, then `extractMin` repeatedly |
| Build route path | Linked List | `addFirst` while walking `parent[]` back to the hospital |

---

## 5. Algorithms (maximum 2)

### Algorithm 1: Dijkstra's Shortest Path, `DijkstraRouter.java`

Finds the shortest road distance from the hospital to **every** location in one run, so all donors can be compared at once.

```
DIJKSTRA(graph, source):
    for each vertex v:
        dist[v]   ← ∞
        parent[v] ← -1
    dist[source] ← 0
    heap ← empty min-heap
    heap.insert(source, 0)

    while heap is not empty:
        (u, d) ← heap.extractMin()
        if visited[u]: continue            // stale entry, skip
        visited[u] ← true

        for each road (u → v, length w) in graph.neighbours(u):
            if not visited[v] and dist[u] + w < dist[v]:
                dist[v]   ← dist[u] + w    // shorter way found ("relax")
                parent[v] ← u
                heap.insert(v, dist[v])

    return dist, parent
```

**Route reconstruction:** start at the donor's location and follow `parent[]` back to the hospital, adding each place to the front of a linked list (`addFirst`). This gives the path in hospital → donor order.

Unreachable locations keep `dist = ∞` and are reported as "not reachable".

### Algorithm 2: Linear Search, `DonorSearchEngine.java`

Used for three lookups over the donor linked list:

```
FILTER_COMPATIBLE(donors, patientType):
    result ← empty linked list
    for each donor in donors:                       // one pass, front to back
        if donor.isAvailable and donor.bloodType.canDonateTo(patientType):
            result.addLast(donor)
    return result

SEARCH_BY_ID(donors, id):
    for each donor in donors:
        if donor.id equals id: return donor
    return null

SEARCH_BY_NAME(donors, text):
    result ← empty linked list
    for each donor in donors:
        if donor.name contains text (ignoring case): result.addLast(donor)
    return result
```

Linear search fits because the registry is a linked list (no random access for binary search) and the filter has to check every donor anyway.

### Ranking: a data-structure operation, not a third algorithm

Matches are ranked by inserting each one into the `CustomMinHeap` keyed by distance and then calling `extractMin` until the heap is empty. This reuses DS 2's own operations, so the project stays within the limit of two algorithms.

### End-to-end flow of an emergency request (FR6)

1. Validate the hospital node ID.
2. **Linear Search** filters the donor list down to available, compatible donors.
3. **Dijkstra** computes the distance from the hospital to every location.
4. Each compatible donor is paired with the distance to their location, a travel-time estimate (35 km/h in cities under 30 km, 65 km/h on highways) and their route path.
5. The **min-heap** returns the matches nearest-first.

---

## 6. Complexity Analysis

V = locations (88), E = road segments (256 directed, i.e. 128 two-way), n = donors (50), k = compatible matches (k ≤ n).

| Operation | Structure / Algorithm | Time | Why |
|---|---|---|---|
| Add location | Graph | O(1) | Writes into the vertex array |
| Add road | Graph | O(1) | Appends to the tail of that vertex's edge list |
| Get neighbours | Graph | O(1) to fetch, O(deg) to iterate | Direct array index |
| Graph memory | Graph | O(V + E) | One entry per vertex plus one node per edge |
| Insert | Min-Heap | O(log n) | Sift up through at most the heap's height |
| Extract min | Min-Heap | O(log n) | Move last to root, sift down the height |
| Peek | Min-Heap | O(1) | Root is the minimum |
| Insert donor (`addLast`) | Linked List | O(1) | Tail pointer, no traversal |
| Insert at front (`addFirst`) | Linked List | O(1) | Head pointer |
| Delete donor (`remove`) | Linked List | O(n) | Must walk to find the node and its predecessor |
| Get by index | Linked List | O(n) | Walks from the head |
| Traverse / display | Linked List | O(n) | Visits each node once |
| Shortest paths | Dijkstra | O((V + E) log V) | Each road can trigger one heap insert, each costing O(log V) |
| Search by ID / name | Linear Search | O(n) | Worst case checks every donor |
| Filter compatible donors | Linear Search | O(n) | Checks every donor once, with an O(1) compatibility check |
| Rank k matches | Min-Heap | O(k log k) | k inserts and k extractMin calls |
| Rebuild route path | Linked List | O(V) | At most V parent steps |
| **Full emergency request** | All | **O(n + (V + E) log V + k log k)** | Filter + Dijkstra + ranking |

With V = 88 and E = 256, one request does roughly (88 + 256) × log₂88 ≈ 2,200 basic steps, which is effectively instant.

---

## 7. Test Cases and Results

Run with `test.bat` (or `java -cp bin test.bloodroute.BloodRouteTestSuite`).
**Result: 33 / 33 passed.**

| # | Category | Test | Expected | Result |
|---|---|---|---|---|
| 1 | Normal | Request B+ at DMCH returns matches | Non-empty list | Pass |
| 2 | Normal | Matches are in ascending distance order | Each distance ≤ the next | Pass |
| 3 | Normal | Search by ID `D-101` | Finds "Tanvir Ahmed" | Pass |
| 4 | Normal | Location 37 (Labaid) has contact data | Name and phone present | Pass |
| 5 | Normal | Search by name "Tanvir" | Finds the donor | Pass |
| 6 | Normal | Register donor `D-900` | Registry size + 1 | Pass |
| 7 | Normal | Remove donor `D-900` | Returns true | Pass |
| 8 | Normal | Search for removed donor | Not found; size back to original | Pass |
| 9 | Empty | New linked list `isEmpty()` | true | Pass |
| 10 | Empty | New linked list `size()` | 0 | Pass |
| 11 | Empty | Search an empty list | null, no crash | Pass |
| 12 | Empty | New heap `isEmpty()` | true | Pass |
| 13 | Empty | `extractMin()` on empty heap | `NoSuchElementException` | Pass |
| 14 | Empty | `peek()` on empty heap | `NoSuchElementException` | Pass |
| 15 | Invalid | Blood group "XYZ_INVALID" | Rejected (null) | Pass |
| 16 | Invalid | Road with −5 km | `IllegalArgumentException` | Pass |
| 17 | Invalid | Location 999 | `IndexOutOfBoundsException` | Pass |
| 18 | Invalid | Donor with null name | Rejected | Pass |
| 19 | Invalid | Donor with null phone | Rejected | Pass |
| 20 | Invalid | Donor with null blood group | Rejected | Pass |
| 21 | Invalid | Remove with blank ID | Rejected | Pass |
| 22 | Invalid | Remove unknown ID | false; registry unchanged | Pass |
| 23 | Duplicate | Register a second `D-101` | Rejected | Pass |
| 24 | Boundary | Route from a hospital to itself | 0.0 km | Pass |
| 25 | Boundary | Route to itself is reachable | true | Pass |
| 26 | Boundary | Disconnected location | Not reachable | Pass |
| 27 | Boundary | Distance to unreachable location | ∞ | Pass |
| 28 | Boundary | O− can give to all 8 groups | true for all | Pass |
| 29 | Boundary | AB+ can receive from all 8 groups | true for all | Pass |
| 30 | Boundary | All 64 donor/patient combinations | Rh− patients never get Rh+ blood | Pass |
| 31 | Boundary | Heap with arbitrary values | Extracted in ascending order | Pass |
| 32 | Boundary | Remove head, middle and tail of a list | All three removed correctly | Pass |
| 33 | Boundary | All 88 locations | Coordinates inside Bangladesh | Pass |

**Input validation in the running app:** wrong menu choices, unknown blood groups, non-numeric location IDs, duplicate IDs and empty fields all show an error message instead of crashing.

---

## 8. Screenshots

_Add these before submitting:_

1. Console main menu (`run.bat`)
2. Option 1: road network adjacency list
3. Option 4: emergency request results (ranked donors with distances)
4. Option 8: test suite output showing 33/33 passed
5. Web map: request form and ranked donor list
6. Web map: route drawn from hospital to the nearest donor
7. Web map: Dijkstra step-by-step animation in progress
8. Register donor form

---

## 9. How to Run

Requires a JDK (version 17 or newer).

```
run.bat     # compiles and starts the console menu + web map at http://localhost:8080
test.bat    # compiles and runs the 33 tests
```

---

## 10. Individual Contributions

| Member | Main responsibility | Key files |
|---|---|---|
| _[Name 1]_ | _e.g. Graph and road network data_ | `Graph.java`, `BloodRouteService.java` |
| _[Name 2]_ | _e.g. Min-heap and Dijkstra_ | `CustomMinHeap.java`, `DijkstraRouter.java` |
| _[Name 3]_ | _e.g. Linked list, linear search, donor management_ | `CustomLinkedList.java`, `DonorSearchEngine.java` |
| _[Name 4]_ | _e.g. Testing, console UI, web map_ | `BloodRouteTestSuite.java`, `Main.java`, `web/` |

Each member should be ready to explain their structure or algorithm, its complexity, and the key Java code (rubric item 9).

---

## 11. Viva Preparation: Likely Questions

- **Why a graph and not a list of distances?** Road distances depend on which roads connect; a graph models that, and Dijkstra uses it to find the real shortest route.
- **Why a min-heap in Dijkstra?** It returns the closest unvisited place in O(log V) instead of O(V), bringing Dijkstra from O(V²) to O((V + E) log V).
- **Why can't Dijkstra handle negative roads?** Once a place is taken from the heap it is final; a negative road could later make it shorter. That is why `addEdge` rejects negative distances.
- **Why linear search and not binary search?** The registry is a linked list (no index jumps) and is not sorted by ID; the compatibility filter must check every donor anyway.
- **Why is deleting from the linked list O(n)?** The node has to be found first, and a singly linked list must walk from the head to reach it and its predecessor.
- **How is the ranking done without a third algorithm?** Matches go into the existing min-heap and come out with `extractMin`, the same operations Dijkstra uses.
- **What does O− / AB+ mean?** O− has no A, B or Rh antigens, so anyone can receive it. AB+ has all of them, so it can receive from anyone.
