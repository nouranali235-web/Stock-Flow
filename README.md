# StockFlow

**StockFlow** is a C++ inventory management system that runs in server mode, persists its data in SQLite, and provides a multi-view interface: Dashboard, Products / Add Product, Transactions, and Reports. It was built as a project for the *Data Structures & Algorithms* course at the Faculty of Computers and Information Technology, Innovation University, under the supervision of **Dr. Shaimaa Ayman** (December 2026).

> **Status:** `StockFlow.cpp` (the entry point and HTTP layer) is incomplete in the current snapshot, and no build file is provided. See [Prerequisites, Incomplete Parts & Next Steps](#6-prerequisites-incomplete-parts--next-steps).

---

## Table of Contents

1. [Overview & Team](#1-overview--team)
2. [Architecture & File Structure](#2-architecture--file-structure)
3. [Data Structures, Algorithms & Complexity](#3-data-structures-algorithms--complexity)
4. [Database Persistence (SQLite3)](#4-database-persistence-sqlite3)
5. [Testing & Edge Cases](#5-testing--edge-cases)
6. [Prerequisites, Incomplete Parts & Next Steps](#6-prerequisites-incomplete-parts--next-steps)
7. [Report vs. Code: Noted Differences](#7-report-vs-code-noted-differences)

---

## 1. Overview & Team

### Problem Statement

Shops and warehouses that rely on paper records or unstructured spreadsheets struggle to track real stock levels. This leads to:

- Critical items running out without warning (stockout).
- Overstocking beyond storage capacity.
- Slow searching and sorting as the product list grows.
- Difficulty auditing incoming and outgoing movements to explain quantity changes.

### Project Goals

- **Automate inventory tracking**: each product has a unique ID, a SKU, and minimum/maximum stock limits.
- **Apply data structures and algorithms in a real application**: custom structures plus Merge Sort and Quick Sort.
- **Protect data integrity**: validation rejects duplicate IDs/SKUs, negative quantities, and quantities above the maximum stock.
- **Provide a dashboard and reports**: KPIs, category distribution, and low-stock alerts to support decision-making.

### Core Modules

| Module | Responsibility |
|---|---|
| **Dashboard** | Summary KPIs (total products, total units, low-stock count, total inventory value), a stock in/out analytics chart, category distribution, recent transactions, and low-stock alerts. |
| **Products** | Product table with search (name/ID), category filter, sorting (Merge Sort or Quick Sort), and view/edit/delete actions. |
| **Add Product** | Form for name, product ID, SKU, category, price, initial quantity, and min/max stock, with validation rules. |
| **Transactions** | Log of incoming/outgoing stock operations with sequential IDs (e.g. `T-5019`), quantity, date, and notes, plus totals for incoming, outgoing, and net change. |
| **Reports** | Average product price, low-stock and out-of-stock counts, inventory value by category, and a stock-status chart. |

### Team

| # | Name | Student ID |
|---|---|---|
| 1 | Nouran Ali Ibrahim | 25030045 |
| 2 | Bolis Maher Halim | 25030219 |
| 3 | Johnathan Samer Moheb | 25030176 |
| 4 | Ahmed mostafa Mohammed | 25030125 |
| 5 | Youssef Al saaied Al beltajy Mohamed | 25030434 |

### Sample Data Shown in the Report's Screenshots

The report's screenshots show 12 products, 1,437 total units, 4 low-stock items, and a total value of $37,587. The Transactions view shows 19 transactions: 1,465 units incoming, 827 outgoing, net +638. The Reports view shows an average price of $77.33 and 0 out-of-stock items. Categories shown: Furniture, Electronics, Stationery, Accessories.

---

## 2. Architecture & File Structure

The backend is organized in layers: models → persistence → in-memory data structures → business logic → HTTP layer.

```text
StockFlow/
├── product.h             # Models: Product, Transaction
├── Database.h            # SQLite3 persistence layer
├── LinkedList.h          # Custom linked list (in-memory product storage)
├── Stack.h               # Custom stack (operation history / undo)
├── Queue.h               # Custom queue (FIFO restock requests)
├── Sorting.h             # Quick Sort & Merge Sort (see note in Section 7)
├── InventoryManager.h    # Business-logic interface
├── InventoryManager.cpp  # Business-logic implementation
└── StockFlow.cpp         # Entry point + Crow HTTP layer (INCOMPLETE)
```

| File | Role |
|---|---|
| `product.h` | Defines `Product` (`id`, `name`, `sku`, `category`, `price`, `quantity`, `minStock`, `maxStock`, `lastUpdated`) and `Transaction` (`type` = `"in"`/`"out"`, `productId`, `productName`, `sku`, `quantity`, `timestamp`, `note`). The `Product` status is derived from `quantity` and `minStock`. |
| `Database.h` | SQLite3 wrapper managing the `products` and `transactions` tables. |
| `LinkedList.h` | Custom linked list that holds products in memory. |
| `Stack.h` | Custom stack of `Operation` records, used to `undo` add / update / delete / transaction / restock actions. |
| `Queue.h` | Custom FIFO queue of `RestockRequest` items. |
| `Sorting.h` | Quick Sort and Merge Sort, by `name`, `price`, or `quantity`, ascending or descending. |
| `InventoryManager.h/.cpp` | Coordinates the in-memory structures with SQLite, protected by `std::mutex`. Provides `validate`, `getStats`, `sortedProducts`, `addTransaction`, `undo`, `requestRestock`, and `processRestock`. |
| `StockFlow.cpp` | Entry point using Crow (`crow::App`), with JSON serialization and product parsing (`readProduct`). **Incomplete**; see Section 6. |

### Stock Status Rules (from `product.h`)

| Condition | Status |
|---|---|
| `quantity <= 0` | Out of Stock |
| `quantity <= minStock` | Low Stock |
| otherwise | In Stock |

---

## 3. Data Structures, Algorithms & Complexity

### 3.1 Data Structures

| Structure | Where it is used |
|---|---|
| **Structured records** (`Product`, `Transaction`) | Group related fields so they can be passed between validation, sorting, and display code. |
| **`LinkedList`** | In-memory storage of products. |
| **`Stack`** | Records each `Operation` (`add`, `update`, `delete`, `transaction`, `restock`) so `undo` can revert the most recent one (LIFO). |
| **`Queue`** | Holds `RestockRequest`s, processed in **FIFO** order via `requestRestock` and `processRestock`. |
| **`std::vector<Product>`** | Working list passed to the sorting routines (as shown in the report's `sorting.h` listing). |

### 3.2 Sorting Algorithms

Both algorithms take a comparison function (`ProductLess`), so one implementation supports sorting by name, price, or quantity. Descending order is achieved by swapping the comparator's arguments rather than writing a second algorithm. Name comparison is case-insensitive (`lowerCopy`).

**Merge Sort** (divide and conquer)

- Recursively splits the list in half, then merges using an auxiliary buffer.
- **Stable**: an element from the right half is taken only if it is strictly smaller, so equal elements keep their original order.
- Time O(n log n) in all cases; extra space O(n).

**Quick Sort**

- Uses the **middle element as the pivot** (moved to the end), which avoids the classic worst case on already-sorted input.
- Recurses only on the **smaller partition** and loops on the larger one, keeping stack depth at O(log n).
- **Not stable**. Worst case degrades to O(n²) with many equal keys (e.g. identical prices), because the partition scheme does not special-case duplicates.

**Entry point**: `sortProducts(list, by, alg, desc, err)` where `by ∈ {name, price, quantity}` and `alg ∈ {quick, merge}`. On invalid input it returns `false` and sets `err` (e.g. `"by must be name, price or quantity."`) instead of crashing.

| | Merge Sort | Quick Sort |
|---|---|---|
| Stable | Yes | No |
| Best / Average | O(n log n) | O(n log n) |
| Worst | O(n log n) | O(n²) |
| Extra space | O(n) | O(log n) |
| Best when | Stable ordering and guaranteed performance matter | Low memory use and fast practical speed matter |

### 3.3 Validation, Filtering, Transactions & Statistics

- **Validation** (`validate`): rejects duplicate ID/SKU, negative price/quantity, empty required fields, and quantities above `maxStock`.
- **Search & filtering**: matches text against name or product ID, combined with category filtering (products) or type filtering, Incoming/Outgoing (transactions).
- **Stock transactions** (`addTransaction`), as described in the report:

```text
if delta <= 0: reject                      # invalid quantity
if type == in:
    newQty = qty + delta
    if newQty > maxStock: reject           # exceeds capacity
else (out):
    newQty = qty - delta
    if newQty < 0: reject                  # no negative balance
qty = newQty; update status; log transaction (newest first)
```

- **Statistics** (`getStats`): a single pass computes total units, total value (Σ price × quantity), average price, low-stock count, and value per category.

### 3.4 Complexity Summary (from the report)

*n* = number of products, *m* = number of logged transactions, *k* = number of items matching a filter.

| Operation | Best | Average | Worst | Space |
|---|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Lookup by ID/SKU | O(1) | O(1) | O(n) | O(n) |
| Search & filter | O(n) | O(n) | O(n) | O(k) |
| Add product with validation | O(1) | O(1) | O(n) | O(1) |
| Record transaction & update quantity | O(1) | O(1) | O(1) | O(1) |
| Dashboard / report statistics | O(n + m) | O(n + m) | O(n + m) | O(1) |

> **Caveat:** the O(1) average lookup figure in the report assumes a hash-map key index. If products are stored only in a `LinkedList`, ID/SKU lookup and duplicate checks are O(n). See Section 7.

---

## 4. Database Persistence (SQLite3)

`Database.h` uses **SQLite3** with two tables:

| Table | Contents |
|---|---|
| `products` | One row per product: `id`, `name`, `sku`, `category`, `price`, `quantity`, `minStock`, `maxStock`, `lastUpdated`. |
| `transactions` | One row per stock movement: `type` (`in`/`out`), `productId`, `productName`, `sku`, `quantity`, `timestamp`, `note`. |

*(Column names mirror the C++ model fields. Exact SQL types and constraints were not in the provided material.)*

**Supported operations**

| Method | Purpose |
|---|---|
| `loadAll` | Load products and transactions into memory at startup. |
| `insert` | Add a product. |
| `update` | Update a product. |
| `remove` | Delete a product. |
| `addTransaction` | Persist a stock movement. |
| `seedIfEmpty` / `seedSample` | Populate sample data on a fresh database. |
| `resetAll` | Clear all data. |

---

## 5. Testing & Edge Cases

Scenarios from the project report:

| ID | Type | Scenario | Expected result |
|---|---|---|---|
| TC-01 | Normal | Add a valid product with a unique ID (e.g. `P-1013`), a unique SKU, and a quantity between min and max. | Product is accepted, statistics update, and an initial transaction is recorded. |
| TC-02 | Normal | Incoming +299, then outgoing −299 on `P-1001`. | Quantity updates correctly; two consecutive transaction IDs are logged; net movement updates. |
| TC-03 | Exception | Add a product with an existing ID (e.g. `P-1001`) or SKU (e.g. `WM-001`). | Rejected with a uniqueness error; the existing product is not overwritten. |
| TC-04 | Exception | Quantity or incoming transaction that pushes stock above `maxStock`. | Save blocked with an error message. |
| TC-05 | Boundary | Withdraw until quantity ≤ `minStock` (e.g. Wireless Mouse: 1 left). | Status becomes **Low Stock** and the product appears in the dashboard's low-stock alerts. |
| TC-06 | Exception | Outgoing quantity larger than available stock, negative price/quantity, or empty required fields. | Operation stopped; no negative balance; the user is asked to correct the input. |
| TC-07 | Boundary | Search for a non-existent ID or name. | Empty result list, no runtime crash. |

> The report presents these as executed scenarios. No automated test suite or test runner was included in the provided files.

---

## 6. Prerequisites, Incomplete Parts & Next Steps

### Prerequisites

- A **C++ compiler** with C++11 or later (the sorting code uses `std::function`, lambdas, and `std::vector`; the exact standard required by the full project is not specified).
- **SQLite3** development library.
- **Crow** (C++ web framework) and its own dependencies.

### Incomplete Parts

- **`StockFlow.cpp` is incomplete.** The provided snippet ends while reading `minStock` inside `readProduct`. The rest of `readProduct`, the remaining JSON helpers, route definitions, and the server startup are missing.
- **No build file** (e.g. `CMakeLists.txt` or Makefile) was provided, so no build or run command is documented here. Add one once the project layout and dependency setup are final.
- **No HTTP endpoints are documented**, because the route definitions are not present in the provided code.

### Suggested Next Steps

**Technical improvements**

- Check the return codes of `sqlite3_prepare_v2` (and `sqlite3_step` / `sqlite3_bind_*`) in `Database.h`, and finalize statements on every path.
- Persist **restock requests** in SQLite if they must survive restarts (the FIFO `Queue` is in-memory only).
- Persist or bound the `undo` history if it should outlive a session.
- Add a build system and automated tests for validation, transactions, and sorting.

**Future features (from the report)**

- User roles (manager / warehouse staff) and an audit trail of who performed each transaction.
- CSV and PDF export of reports.
- Automatic low-stock notifications and supplier linking for reordering.
- Introsort (hybrid Quick Sort with an O(n log n) guarantee) to avoid Quick Sort's worst case.

---

## 7. Report vs. Code: Noted Differences

The codebase is treated as the source of truth. Where the report differs:

| Topic | Report | Code (per project description) | Treatment here |
|---|---|---|---|
| **Data structures** | Lists structured records, `std::vector`, a hash map / key index, and a chronological linked log. | Uses custom `LinkedList`, `Stack`, and `Queue`; no hash map was listed. | README follows the code. The report's O(1) ID/SKU lookup assumes a hash index that is not confirmed in the code. |
| **Undo & restock queue** | Not described (only restock note text appears in screenshots). | `Stack` enables `undo`; `Queue` handles FIFO restock requests. | Documented from the code. |
| **Sorting file name** | `sorting.h` (lowercase) in Appendix A. | `Sorting.h`. | Written as `Sorting.h`; the casing may matter on case-sensitive filesystems. |
| **Out-of-stock status** | Only In Stock / Low Stock are described. | Adds `Out of Stock` when `quantity <= 0`. | README follows the code. |
| **Transaction type values** | "Incoming" / "Outgoing". | `"in"` / `"out"`. | `"in"` / `"out"` for stored values; Incoming/Outgoing as UI labels. |
| **Transaction ID format** | Sequential IDs like `T-5019`. | Not visible in the provided `Transaction` fields. | Mentioned only as shown in the report's UI. |
| **Report text vs. screenshots** | Describes the UI as a "server mode" app with SQLite persistence. | Crow-based HTTP layer (incomplete). | Server mode is noted; routes are not documented. |
