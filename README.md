# 🧪 SystemVerilog Practice — Daily Tasks & Testbenches

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-8957e5?style=flat-square)
![Vivado](https://img.shields.io/badge/Xilinx%20Vivado-2ea44f?style=flat-square)
![Testbench](https://img.shields.io/badge/Testbench%20Design-0075ca?style=flat-square)
![Clock Domain](https://img.shields.io/badge/Clock%20Domain-e36209?style=flat-square)
![Active](https://img.shields.io/badge/🚀%20Active%20Learning-2ea44f?style=flat-square)

---

### About This Repo

This repository contains my **day-to-day SystemVerilog practice** tasks, testbenches and experiments as I progress through learning SV for VLSI verification. Each folder represents a topic and each file is a small focused task.

> 🔄 New tasks added regularly as I learn!

---

### 📁 Folder Structure

```
systemverilog-practice/
├── 📁 clocking/
│     ├── 01_clock_gen_alignment.sv    ← 100/50/25 MHz clock alignment ✅
│     └── waveform_01.png              ← Simulation waveform ✅
├── 📁 data_types/
│     ├── 01_data_types.sv             ← Data types & default values ✅
│     ├── 02_static_arrays.sv          ← Static arrays ✅
│     ├── 03_dynamic_arrays.sv         ← Dynamic arrays ✅
│     └── 04_queues.sv                 ← Queues ✅
├── 📁 oops/
│     ├── 01_class_basics.sv           ← Class basics ✅
│     ├── 02_functions.sv              ← Functions ✅
│     ├── 03_tasks.sv                  ← Tasks ✅
│     ├── 04_task_pass_by_value.sv     ← Pass by value ✅
│     └── 05_pass_by_reference.sv      ← Pass by reference ✅
│     └── 06_constructor.sv      ← Constructor ✅
│     └── 07_this_keyword.sv       ← this keyword ✅
│     └── 08_nested_classes.sv     ← Nested classes ✅
│     └── 09_shallow_copy.sv       ← Shallow copy ✅
│     └── 10_deep_copy.sv          ← Deep copy ✅
│     └── 11_inheritance.sv    ← Inheritance ✅
│     └── 12_polymorphism.sv   ← Polymorphism ✅
├── 📁 randomization/
│     └── 01_rand_constraints.sv  ← rand, randc & constraints ✅
│     └── 02_advanced_constraints.sv  ← Advanced constraints ✅
│     └── 03_pre_post_randomize.sv    ← pre/post randomize ✅
│     └── 04_dist_constraints.sv      ← Distribution constraints ✅
│     └── 05_events.sv               ← Events ✅
│     └── 06_events_fork_join.sv     ← Events with fork-join ✅
│     └── 07_semaphore.sv            ← Semaphore ✅
│     └── 08_mailbox.sv        ← Mailbox ✅
│     └── 09_mailbox_transaction.sv    ← Mailbox with transaction class ✅
├── 📁 testbench/
│     └── 01_adder_class_based_tb/
│           ├── add.sv    ← 4-bit adder (DUT) ✅
│           └── tb.sv     ← Class-based testbench ✅
├── 📁 assertions/
│     └── (coming soon)
├── 📁 randomization/
│     └── (coming soon)
└── README.md
```

---

### 📝 Tasks Log

| # | Task | Topic | Status |
|---|------|-------|--------|
| 01 | Clock Generation & Edge Alignment | clocking | ✅ Done |
| 02 | Data Types & Default Values | data_types | ✅ Done |
| 03 | Static Arrays | data_types | ✅ Done |
| 04 | Dynamic Arrays | data_types | ✅ Done |
| 05 | Queues | data_types | ✅ Done |
| 06 | Class Basics | oops | ✅ Done |
| 07 | Functions | oops | ✅ Done |
| 08 | Tasks | oops | ✅ Done |
| 09 | Pass by Value | oops | ✅ Done |
| 10 | Pass by Reference | oops | ✅ Done |
| 11 | Constructor | oops | ✅ Done |
| 12 | this Keyword & Named Arguments | oops | ✅ Done |
| 13 | Nested Classes | oops | ✅ Done |
| 14 | Shallow Copy | oops | ✅ Done |
| 15 | Deep Copy | oops | ✅ Done |
| 16 | Inheritance | oops | ✅ Done |
| 17 | Polymorphism | oops | ✅ Done |
| 18 | Randomization & Constraints | randomization | ✅ Done |
| 19 | Advanced Constraints | randomization | ✅ Done |
| 20 | pre_randomize & post_randomize | randomization | ✅ Done |
| 21 | Distribution Constraints | randomization | ✅ Done |
| 22 | Events — Generator & Driver | randomization | ✅ Done |
| 23 | Events with Fork-Join | randomization | ✅ Done |
| 24 | Semaphore | randomization | ✅ Done |
| 25 | Mailbox — Generator & Driver | randomization | ✅ Done |
| 26 | Mailbox — Transaction, Generator & Driver | randomization | ✅ Done |
| 27 | Class-Based Testbench — 4-bit Adder | testbench | ✅ Done |

---

### 📌 Task 01 — Clock Generation & Edge Alignment

**File:** `clocking/01_clock_gen_alignment.sv`
**Waveform:** `clocking/waveform_01.png`

| Signal | Frequency | Period |
|--------|-----------|--------|
| clk | 100 MHz | 10 ns |
| clk50 | 50 MHz | 20 ns |
| clk25 | 25 MHz | 40 ns |

**Key Concepts:** `timescale` · `initial` block · `always` block · `$dumpfile` · `$finish`

---

### 📌 Task 02 — Data Types & Default Values

**File:** `data_types/01_data_types.sv`

| Type | Default Value | State |
|------|--------------|-------|
| reg | X (unknown) | 4-state |
| logic | X (unknown) | 4-state |
| bit | 0 | 2-state |
| byte | 0 | 2-state |
| int | 0 | 2-state |

**Key Learning:** 4-state types default to **X**, 2-state types default to **0**

---

### 📌 Task 03 — Static Arrays

**File:** `data_types/02_static_arrays.sv`

**Key Concepts:** Fixed size arrays · `'{}` initialization · `'{5{0}}` repetition · `'{default:2}` · `%0p` display

---

### 📌 Task 04 — Dynamic Arrays

**File:** `data_types/03_dynamic_arrays.sv`

**Key Concepts:** `int arr[]` declaration · `new[5]` runtime allocation · `new[15](arr)` resize with data preserve · `arr.delete()` deallocation

---

### 📌 Task 05 — Queues

**File:** `data_types/04_queues.sv`

| Method | Operation |
|--------|-----------|
| `push_front(7)` | Add at front |
| `push_back(9)` | Add at back |
| `insert(2,10)` | Insert at index |
| `pop_front()` | Remove from front |
| `pop_back()` | Remove from back |
| `delete(1)` | Delete at index |

**Key Learning:** Queue `[$]` supports both FIFO and LIFO operations

---

### 📌 Task 06 — Class Basics

**File:** `oops/01_class_basics.sv`

**Key Concepts:** `class` definition · `new()` object creation · dot operator for member access · `null` for deallocation

---

### 📌 Task 07 — Functions

**File:** `oops/02_functions.sv`

| Function | Return Type | Description |
|----------|-------------|-------------|
| `add()` | `bit [4:0]` | Returns sum of ain + bin |
| `display_ain_bin()` | `void` | Displays values only |

**Key Learning:** Functions cannot consume simulation time · `void` for display-only functions

---

### 📌 Task 08 — Tasks

**File:** `oops/03_tasks.sv`

**Key Concepts:** `task` keyword · `#` delays allowed · `@(posedge clk)` · `$urandom` · difference between task and function

---

### 📌 Task 09 — Pass by Value

**File:** `oops/04_task_pass_by_value.sv`

| | a | b |
|-|---|---|
| Before swap | 3 | 2 |
| Inside task | 2 | 3 |
| Outside task | 3 | 2 |

**Key Learning:** Pass by value sends a **copy** — original variable unchanged outside task

---

### 📌 Task 10 — Pass by Reference

**File:** `oops/05_pass_by_reference.sv`

| | a | b |
|-|---|---|
| Before swap | 1 | 2 |
| Inside task | 2 | 1 |
| Outside task | 2 | 1 |

**Key Learning:** `ref` keyword passes **original variable** — changes reflect outside · requires `task automatic`

---

### 📌 Task 11 — Constructor

**File:** `oops/06_constructor.sv`

Explored constructor (`new` function) in SystemVerilog
class — default and parameterized initialization.

| Call | Output |
|------|--------|
| `f1 = new()` | data = 0 (default value) |
| `f1 = new(23)` | data = 23 (custom value) |

**Key Learning:**
- `function new()` is the constructor in SV class
- Default argument `input int datain = 0` sets fallback value
- `new()` without argument → uses default value (0)
- `new(23)` with argument → initializes data to 23
- Constructor runs automatically when object is created

---

### 📌 Task 12 — this Keyword & Named Arguments

**File:** `oops/07_this_keyword.sv`

Explored `this` keyword for resolving name conflict between
class data members and constructor arguments, and named
argument passing in constructor call.

| Concept | Example |
|---------|---------|
| `this` keyword | `this.data1 = data1` |
| Positional args | `new(16, 254, 256, 512)` |
| Named args | `new(.data4(12), .data2(15))` |

**Key Learning:**
- `this` refers to **current object's** data member
- Resolves conflict when argument & member have same name
- Named arguments allow passing in **any order**
- Positional arguments must follow **declared order**

---

### 📌 Task 13 — Nested Classes

**File:** `oops/08_nested_classes.sv`

Explored nested classes in SystemVerilog — a class
containing an object of another class as a member.

| Concept | Example |
|---------|---------|
| Outer class | `class second` contains `first f1` |
| Inner class object | `first f1` declared inside `second` |
| Constructor chaining | `second.new()` calls `f1 = new()` |
| Nested access | `s.f1.data` — dot chaining |
| Nested task call | `s.f1.display()` |

**Key Learning:**
- A class can contain **object of another class** as member
- Inner object must be created inside outer constructor
- Members accessed via **chained dot operator** `s.f1.data`
- Inner object data can be read and modified from outside

---

### 📌 Task 14 — Shallow Copy

**File:** `oops/09_shallow_copy.sv`

Explored shallow copy in SystemVerilog using `new` to
copy one object's data into another object.

| Step | f1.data | f2.data |
|------|---------|---------|
| After `f1.data = 32` | 32 | — |
| After `f2 = new f1` | 32 | 32 |
| After `f2.data = 64` | 32 | 64 |

**Key Learning:**
- `f2 = new f1` creates a **shallow copy** of f1 into f2
- Both objects are **independent** after copying
- Changing `f2.data` does **NOT** affect `f1.data`
- Shallow copy copies only **primitive members** directly
- For nested objects use **deep copy** instead

---

### 📌 Task 15 — Deep Copy

**File:** `oops/10_deep_copy.sv`

Implemented deep copy in SystemVerilog using a custom
`copy()` function inside the class that manually copies
each member to a new object.

| Member | Value |
|--------|-------|
| data | 34 |
| temp | 8'h11 |

**Key Concepts Used:**
- Custom `copy()` function returns a new object of same class
- `copy = new()` creates fresh object inside function
- Each member copied manually — `copy.data = data`
- `f2 = f1.copy` — calls copy function on f1
- Deep copy vs Shallow copy — deep copy is safer for nested objects

**Key Learning:**
- Shallow copy `new f1` — fast but shared nested handles
- Deep copy via custom function — fully independent copy
- Deep copy is preferred in **verification environments**

---

### 📌 Task 16 — Inheritance

**File:** `oops/11_inheritance.sv`

Explored inheritance in SystemVerilog — child class
extending parent class to reuse and extend functionality.

| Class | Type | Members |
|-------|------|---------|
| `first` | Parent | `data = 32` · `display()` |
| `second` | Child | `temp = 16` · `add()` + inherits from `first` |

**Key Concepts Used:**
- `extends` keyword — child inherits parent members
- Child object `s` can access parent's `data` & `display()`
- Child adds its own member `temp` and function `add()`
- Single object accesses both parent & child members

**Key Learning:**
- `class second extends first` — inherits all members of `first`
- Child class can **use** parent members directly
- Child class can **add** new members on top of parent
- Promotes **code reuse** in verification environments

---

### 📌 Task 17 — Polymorphism

**File:** `oops/12_polymorphism.sv`

Explored polymorphism using `virtual` function — parent
handle pointing to child object calls child's version.

| Scenario | f.display() output |
|----------|--------------------|
| Without virtual | First : the value of data : 4 |
| With virtual + f = s | Second : the value of data : 4 |

**Key Concepts Used:**
- `virtual function` in parent class
- Child class **overrides** `display()` function
- `f = s` — parent handle points to child object
- `f.display()` calls **child's** display due to virtual

**Key Learning:**
- Without `virtual` → parent handle calls **parent** function
- With `virtual` → parent handle calls **child** function
- This is **runtime polymorphism** in SystemVerilog
- Critical concept in **OOP-based verification** (UVM)

---

### 📌 Task 18 — Randomization & Constraints

**File:** `randomization/01_rand_constraints.sv`

Explored randomization in SystemVerilog using `rand`,
`randc` and `constraint` block with assertion-based
randomization check.

| Concept | Description |
|---------|-------------|
| `randc` | Cyclic random — no repeat until all values used |
| `rand` | Pure random — can repeat values |
| `constraint data` | Restricts `a > 15` (only value = 15 for 4-bit) |
| `g.randomize()` | Randomizes all rand/randc members |
| `assert(g.randomize)` | Fails simulation if randomization fails |

**Key Learning:**
- `rand` → purely random values each call
- `randc` → cyclic — covers all values before repeating
- `constraint` block → restricts random value range
- `assert(g.randomize)` → better than `if(!g.randomize)`
- Randomization failure caught via `$display` + `$finish`

---

### 📌 Task 19 — Advanced Constraints

**File:** `randomization/02_advanced_constraints.sv`

Explored advanced constraint techniques in SystemVerilog
including inside operator, range constraints and negation.

| Constraint Type | Syntax | Description |
|----------------|--------|-------------|
| Range | `a inside {[0:8]}` | Value within range |
| Specific values | `a inside {10,11,15}` | Exact values only |
| Negation | `!(a inside {[3:7]})` | Skip range 3 to 7 |
| Multiple blocks | `constraint data_a` + `constraint data_b` | Separate constraints |
| Combined | `a>3; a<7; b>0` | Multiple rules in one block |

**Key Learning:**
- `inside {[min:max]}` → value within range
- `!(inside {})` → exclude/skip a range
- Multiple `constraint` blocks → all applied simultaneously
- Commented constraints show different approaches to same problem

---

### 📌 Task 20 — pre_randomize & post_randomize

**File:** `randomization/03_pre_post_randomize.sv`

Explored pre_randomize and post_randomize callback
functions — called automatically before and after
`randomize()` is invoked.

| Callback | When Called | Purpose |
|----------|-------------|---------|
| `pre_randomize()` | Before `randomize()` | Setup — set min/max values |
| `post_randomize()` | After `randomize()` | Display randomized values |

**Key Concepts Used:**
- `pre_randomize()` — sets `min` and `max` before randomization
- Dynamic constraint `a inside {[min:max]}` uses runtime values
- `post_randomize()` — auto-called after randomize to display
- `g.min = 3; g.max = 8` — set from outside before randomize

**Key Learning:**
- Both are **built-in callbacks** called automatically by `randomize()`
- No need to call them manually
- `pre_randomize` useful for **setup before** randomization
- `post_randomize` useful for **display/logging after** randomization
- Widely used in **UVM** sequence items

---

### 📌 Task 21 — Distribution Constraints

**File:** `randomization/04_dist_constraints.sv`

Explored distribution constraints using `:=` and `:/`
operators to control probability of random values.

| Operator | Meaning | Example |
|----------|---------|---------|
| `:=` | Each item gets exact weight | `0 := 30` → 30/300 probability |
| `:/` | Weight shared across range | `[1:3] :/ 90` → 90/120 shared among 1,2,3 |

**Key Concepts Used:**
- `var1 dist {0 := 30, [1:3] := 90}` → 0 gets 30/300, each of 1,2,3 gets 90/300
- `var2 dist {0 :/ 30, [1:3] :/ 90}` → 0 gets 30/120, 1,2,3 share 90/120
- `wr dist {0 := 30, 1 := 70}` → 30% chance 0, 70% chance 1
- `rd dist {0 :/ 30, 1 :/ 70}` → 30/100 and 70/100

**Key Learning:**
- `:=` → weight applies **per item** individually
- `:/` → weight **shared equally** across all items in range
- Used to bias random values toward specific scenarios
- Critical for **functional coverage** in verification

---

### 📌 Task 22 — Events

**File:** `randomization/05_events.sv`

Explored `event` in SystemVerilog for synchronization
between Generator and Driver blocks.

| Block | Role |
|-------|------|
| Generator | Sends 10 random values via `$urandom()` with `#10` delay |
| Driver | Receives data every `#10` using `forever` loop |
| Event | `-> done` triggers after all data sent |
| Wait | `wait(done.triggered)` stops simulation |

**Key Concepts Used:**
- `event done` — declares a synchronization event
- `-> done` — triggers the event
- `wait(done.triggered)` — waits until event is triggered
- `forever` loop in driver — keeps receiving data
- `$finish()` — ends simulation after event triggered

**Key Learning:**
- Events are used for **inter-process synchronization**
- `->` triggers · `wait()` waits for trigger
- Foundation for **mailbox & semaphore** concepts in UVM

---

### 📌 Task 23 — Events with Fork-Join

**File:** `randomization/05_events_fork_join.sv`

Explored event-based synchronization between Generator,
Receiver and Wait tasks running in parallel using fork-join.

| Task | Role |
|------|------|
| `generator()` | Sends 10 random values with #10 delay — waits for `next` event |
| `receiver()` | Receives data after #10 — triggers `next` event |
| `wait_event()` | Waits for `done` event → displays completion → `$finish` |

**Key Concepts Used:**
- `event done` — signals all stimulus sent
- `event next` — handshake between generator & receiver
- `-> next` — trigger next event after receiving
- `wait(next.triggered)` — generator waits for receiver ACK
- `fork...join` — all 3 tasks run in **parallel**
- Handshake mechanism — generator waits for receiver before sending next data

**Key Learning:**
- `fork-join` runs all tasks simultaneously
- `event` provides **handshake synchronization** between parallel tasks
- This is the foundation of **Driver-Monitor** communication in UVM

---

### 📌 Task 24 — Semaphore

**File:** `randomization/07_semaphore.sv`

Explored semaphore in SystemVerilog — used to control
access to a shared resource between two parallel tasks
running in fork-join.

| Component | Role |
|-----------|------|
| `semaphore sem` | Controls access — initialized with `new(1)` |
| `send_first()` | Gets semaphore → sends 10 random values (1–9) → releases |
| `send_second()` | Waits for semaphore → sends 10 random values (11–19) → releases |
| `fork-join` | Both tasks run in parallel — semaphore ensures sequential access |

**Key Concepts Used:**
- `semaphore sem = new(1)` — creates semaphore with 1 key
- `sem.get(1)` — acquires the semaphore (blocks if unavailable)
- `sem.put(1)` — releases the semaphore
- `rand int data` with `constraint` — constrained randomization
- `fork-join` — parallel execution of send_first & send_second
- Only one task accesses shared resource at a time

**Key Learning:**
- Semaphore prevents **race conditions** on shared resources
- `send_first` runs completely before `send_second` gets access
- Critical concept in **UVM** for controlling driver/monitor access
- Difference from event — semaphore **blocks** until key is available

---

### 📌 Task 25 — Mailbox

**File:** `randomization/08_mailbox.sv`

Explored the mailbox in SystemVerilog, a built-in class for passing data
between testbench components. A `generator` class puts a value into the
mailbox and a `driver` class gets it, sharing one mailbox handle.

| Component | Role |
|-----------|------|
| `mailbox mbx` | Created once in `tb` with `mbx = new()` and passed to both classes |
| `generator` | Holds `data = 16`; `run()` calls `mbx.put(data)` |
| `driver` | `run()` calls `mbx.get(datac)` and stores the value in `datac` |
| `tb` | Builds the mailbox and both objects, then calls `gen.run()` followed by `drv.run()` |

**Expected console output:**

| Output line | Printed by |
|-------------|------------|
| `[GEN] : DATA SENT : 16` | `generator.run()` |
| `[DRV] : DATA RCVD : 16` | `driver.run()` |

**Key Concepts Used:**
- `mailbox` — built-in class for passing messages between components
- `put()` — sends a value into the mailbox
- `get()` — removes and returns the next value; blocks until one is available
- `new(mailbox mbx)` with `this.mbx = mbx` — hands the same mailbox handle to both objects
- Class-based generator and driver, each with a `task run()`

**Key Learning:**
- Generator and driver never reference each other; they communicate only through the shared mailbox
- The mailbox is created without a size, so `put()` never blocks
- `gen.run()` is called before `drv.run()` in one sequential `initial` block, so the value is already in the mailbox when `get()` runs
- This is the basic generator-to-driver pattern used in class-based testbenches

---

### 📌 Task 26 — Mailbox with Transaction Class

**File:** `randomization/09_mailbox_transaction.sv`

Extended the mailbox example from Task 25 to carry whole objects. A
`generator` creates 10 randomized `transaction` objects and puts them in a
mailbox, while a `driver` running in parallel gets and prints them.

| Component | Role |
|-----------|------|
| `transaction` | Holds `rand bit [3:0] din1`, `rand bit [3:0] din2` and `bit [3:0] dout` |
| `generator` | Loops 10 times: `new()`, `randomize()`, prints `[GEN]`, `mbx.put(t)`, then `#10` |
| `driver` | `forever` loop: `mbx.get(dc)`, prints `[DRV]`, then `#10` |
| `tb` | Creates the mailbox, `generator` and `driver`, then runs `g.main()` and `d.main()` in `fork...join` |

**Expected console output:**

| Output pattern | Printed by |
|----------------|------------|
| `[GEN] : DATA SENT : din1 : X and din2 : Y` (10 lines) | `generator.main()` |
| `[DRV] : DATA RCVD : din1 : X and din2 : Y` (10 lines) | `driver.main()` |

Each `[DRV]` line shows the same `din1` and `din2` as the `[GEN]` line before it. The values are random (0–15), so they change between runs.

**Key Concepts Used:**
- `rand` class properties with `randomize()` checked by `assert`
- `mailbox` carrying class objects, not just integers
- `put()` and `get()` for generator-to-driver communication
- `fork...join` to run generator and driver in parallel
- `new(mailbox mbx)` with `this.mbx = mbx` to share one mailbox

**Key Learning:**
- A transaction class groups related signals into one object that moves between components
- `t = new()` runs every iteration, so each mailbox entry is a separate object
- `get()` blocks until `put()` supplies a transaction, which is why both sides can run in parallel
- The driver loops `forever`, so `join` never completes by itself; the run ends when no events remain
- This is the generator, transaction and driver structure used in class-based testbenches
- `dout` is declared in the transaction but not used in this test

---

### 📌 Task 27 — Class-Based Testbench for a 4-bit Adder

**Files:** `testbench/01_adder_class_based_tb/add.sv` and `testbench/01_adder_class_based_tb/tb.sv`

Built a class-based testbench for a registered 4-bit adder. A `generator`
sends randomized `transaction` objects through a typed mailbox to a
`driver`, which drives the adder through a virtual interface.

| Component | Role |
|-----------|------|
| `add` (DUT) | 4-bit inputs `a` and `b`, 5-bit registered output `sum`, updated on `posedge clk` |
| `transaction` | `randc bit [3:0] a`, `randc bit [3:0] b`, `bit [4:0] sum`, with `display()` and `copy()` functions |
| `generator` | Loops 10 times: `randomize()`, `mbx.put(t.copy)`, prints `[GEN]`, then `#20`. Triggers `done` after the loop |
| `add_if` | Interface with `a`, `b`, `sum` and `clk` |
| `driver` | `forever` loop: `mbx.get(data)`, waits for `posedge aif.clk`, drives `aif.a` and `aif.b`, prints `[DRV]` |
| `tb` | 20 ns clock, creates the mailbox, generator and driver, runs both with `fork...join_none`, waits for `done`, then calls `$finish` |

**Expected console output (10 pairs, values are random):**

| Output | Printed by |
|--------|------------|
| `[GEN] : DATA SENT TO DRIVER` then `a : X  b: Y  sum : 0` | `generator.run()` at 0, 20, ... 180 ns |
| `[DRV] : Interface Trigger` then the same `a`, `b` values | `driver.run()`, 10 ns after each `[GEN]` line |

`sum` prints 0 in both places because nothing reads `aif.sum` back into the transaction. The adder output is visible in the waveform as `aif.sum`.

**Key Concepts Used:**
- `randc` — cyclic random values, so `a` and `b` do not repeat until all 16 values have been used
- `copy()` — each mailbox entry is a new object, so the generator can reuse `t`
- `mailbox #(transaction)` — typed mailbox
- `interface` and `virtual interface` — the driver reaches the DUT pins through `aif`
- `fork...join_none`, `event done` and `wait(done.triggered)` — runs the components and ends the test
- `$dumpfile` and `$dumpvars` — waveform dump

**Key Learning:**
- Generator, driver and DUT communicate only through the mailbox and the interface
- The driver changes `a` and `b` with nonblocking assignments on the clock edge
- `join_none` lets the testbench continue while generator and driver run in the background
- The test ends at 200 ns, when the generator triggers `done`
- Checking `sum` needs a monitor that samples `aif.sum`

---

### 🎯 Learning Goals

- [x] Clock generation & edge alignment
- [x] SystemVerilog Data Types & Variables
- [x] Arrays, Queues & Associative Arrays
- [x] OOP — Classes, Inheritance, Polymorphism
- [x] Randomization & Constraints
- [ ] Clocking Blocks & Interfaces
- [ ] Assertions (SVA — SystemVerilog Assertions)
- [ ] Testbench Components — Driver, Monitor, Scoreboard

---

### 🛠 Tools Used

| Tool | Purpose |
|------|---------|
| Xilinx Vivado | Simulation & Waveform Analysis |
| SystemVerilog | Hardware Verification Language |

---

### 👨‍💻 Author

**Arshad Ansari**
M.Tech ECE (VLSI Design) — NIT Hamirpur
[![LinkedIn](https://img.shields.io/badge/LinkedIn-arshadansari04-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/arshadansari04/)
  
