# Désiré Roslin Dziele

### C++ Software Engineering Student
**C++17 · Algorithms & Data Structures · Testing & Benchmarking · Summer 2027 Internships**

I’m a Computer Science student at the University of Łódź, building software engineering foundations through projects in C++, algorithms, data structures and application development.

I’m interested in understanding how software works internally: why an implementation behaves as it does, where it can fail, and which design choices make it more reliable. My project work has involved resource ownership, copy and move semantics, algorithmic complexity, automated testing and reproducible benchmarking.

I have also developed a full-stack application with Angular, TypeScript, Express.js and better-sqlite3. I value correctness, clear explanations and understanding the trade-offs behind a solution.

**Current direction:** C++ software development, systems-oriented engineering, algorithms and performance measurement. Linux systems, embedded software and performance engineering are areas I want to explore further—not specialisations I claim already.

**Seeking a paid Summer 2027 software engineering internship**, particularly in C++ or systems-oriented development.

[Portfolio](https://roslindesiredziele-hash.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/roslindesiredziele/) · [Email](mailto:roslindesiredziele@gmail.com)

---

## Selected projects

The cards below mirror the project previews on my portfolio. Each image links to the repository; the descriptions focus on implementation evidence and known scope.

<table>
  <tr>
    <td width="48%">
      <a href="https://github.com/roslindesiredziele-hash/Custom-Linear-Containers">
        <img src="https://raw.githubusercontent.com/roslindesiredziele-hash/Portfolio/master/assets/projects/custom-linear-containers.svg" alt="Custom Linear Containers project preview" width="100%">
      </a>
    </td>
    <td>
      <h3><a href="https://github.com/roslindesiredziele-hash/Custom-Linear-Containers">Custom Linear Containers</a></h3>
      <p><strong>C++17 · CMake · Catch2 · CTest · GitHub Actions</strong></p>
      <p>Implemented an integer-based dynamic array (<code>Vec</code>) and singly linked list, focusing on manual memory management and ownership.</p>
      <ul>
        <li>Rule of Five, deep-copy and move semantics, exception-safety guarantees.</li>
        <li>Searching, reversal, rotation, range erasure and custom iteration.</li>
        <li>78 test cases and 241 assertions; Windows and Ubuntu CI.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="48%">
      <a href="https://github.com/roslindesiredziele-hash/Tree-Museum">
        <img src="https://raw.githubusercontent.com/roslindesiredziele-hash/Portfolio/master/assets/projects/tree-museum.svg" alt="Tree Museum project preview" width="100%">
      </a>
    </td>
    <td>
      <h3><a href="https://github.com/roslindesiredziele-hash/Tree-Museum">Tree Museum</a></h3>
      <p><strong>C++17 · Data Structures · CMake · Benchmarking</strong></p>
      <p>Implemented binary search trees, AVL trees and ternary trees, with experiments comparing selected operations and tree height against <code>std::set</code>.</p>
      <ul>
        <li>Rule of Five ownership and AVL rotations.</li>
        <li>Structural invariant checks and reproducible benchmark configurations.</li>
        <li>Ternary-tree deletion is not implemented; balanced construction requires the complete key set.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="48%">
      <a href="https://github.com/roslindesiredziele-hash/sorting-benchmark-suite">
        <img src="https://raw.githubusercontent.com/roslindesiredziele-hash/Portfolio/master/assets/projects/sorting-benchmark-suite.svg" alt="Sorting Benchmark Suite project preview" width="100%">
      </a>
    </td>
    <td>
      <h3><a href="https://github.com/roslindesiredziele-hash/sorting-benchmark-suite">Sorting Benchmark Suite</a></h3>
      <p><strong>C++17 · Python · Matplotlib · CMake</strong></p>
      <p>Compared Bubble, Insertion, Merge, Quick, Heap and Shell Sort against <code>std::sort</code>.</p>
      <ul>
        <li>Five input distributions, fixed seeds, warm-ups and rotated execution order.</li>
        <li>CSV results with medians and interquartile ranges.</li>
        <li>Correctness tests and CI; full performance runs are kept out of CI.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="48%">
      <a href="https://github.com/roslindesiredziele-hash/credit-card-record-matching">
        <img src="https://raw.githubusercontent.com/roslindesiredziele-hash/Portfolio/master/assets/projects/credit-card-record-matching.svg" alt="Credit Card Record Matching project preview" width="100%">
      </a>
    </td>
    <td>
      <h3><a href="https://github.com/roslindesiredziele-hash/credit-card-record-matching">Credit Card Record Matching</a></h3>
      <p><strong>C++17 · Merge Sort · Counting Sort · CMake</strong></p>
      <p>Reconstructed records from two partial dumps using a composite expiry-date/PIN key.</p>
      <ul>
        <li>Compared Merge Sort with a Counting Sort path over a fixed key range.</li>
        <li>Validated duplicate keys, input constraints and matching equivalence.</li>
        <li>Course datasets are not included in the public repository.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="48%">
      <a href="https://github.com/roslindesiredziele-hash/person-management-system/tree/master">
        <img src="https://raw.githubusercontent.com/roslindesiredziele-hash/Portfolio/master/assets/projects/person-management-system.svg" alt="Person Management System project preview" width="100%">
      </a>
    </td>
    <td>
      <h3><a href="https://github.com/roslindesiredziele-hash/person-management-system/tree/master">Person Management System</a></h3>
      <p><strong>Angular · TypeScript · Express.js · better-sqlite3 · Vitest · Supertest</strong></p>
      <p>Full-stack people-and-pets management application with account-scoped records, per-record ownership, household roles, care workflows and private document handling.</p>
      <ul>
        <li>HttpOnly SameSite session cookies, CSRF protection, optional TOTP MFA and hashed one-time recovery codes.</li>
        <li>Persistent SQLite-backed authentication rate limiting, security audit events, account export and deletion.</li>
        <li>Pet household owner/editor/viewer permissions, medication records, care history and private document uploads.</li>
        <li>Latest successful master CI (1 January 2027): 148 backend tests across 23 files and 50 frontend tests across 15 files passed; backend and frontend builds passed.</li>
      </ul>
    </td>
  </tr>
</table>

## Technical skills

- **Languages:** C++17, Python, TypeScript, JavaScript, SQL
- **C++ and computer science:** object-oriented programming, data structures, algorithms, complexity analysis, RAII, Rule of Five, copy and move semantics, memory and resource ownership
- **Build and testing:** CMake, CTest, Catch2, Vitest, Supertest, automated testing, GitHub Actions
- **Application development:** Angular, Express.js, Node.js, REST APIs, SQLite
- **Other tools:** Git, Linux (WSL), GDB, Matplotlib

## How I approach engineering

**Understand → Implement → Test → Measure → Improve.**

I aim to understand the problem and its failure modes, make deliberate implementation decisions, test edge cases, and use measurements where they help explain behaviour. I value correctness, reproducibility, clear documentation and solutions that remain understandable.

## In progress

- [Kanban Board](https://github.com/roslindesiredziele-hash/Kanban-Board) — foundational Express.js and SQLite coursework backend; the MVP and frontend are still in progress.
- [CVRPTW](https://github.com/roslindesiredziele-hash/cvrptw) — early prototype for a planned bachelor's thesis on vehicle routing with time windows; the solver and benchmark work remain planned.
