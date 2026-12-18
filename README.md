# University Basics — Coursework Lab Exercises

A consolidated collection of early coursework exercises from my **B.Sc. in Computer Engineering at Khayyam University** (Mashhad, Iran) and other foundational labs.

These are small, self-contained lab assignments covering web fundamentals, OOP, and theory of computation. They are not production projects — they're kept here as a historical portfolio of learning.

## Four exercises to try

| Area | Source and sample input | Expected result |
| --- | --- | --- |
| HTML and CSS | Open the [static board](web-basics/trello-clone/index.html) with its adjacent stylesheet. | The right-to-left page contains three lists with two cards each. The list headings are separate from the six cards. |
| PHP conditionals | Give the [branching exercise](php-basics/if.php) the synthetic POST values `username=demo` and `password=sample`. | The final branch prints `Yo are not admin` followed by `demo` in a yellow span. The spelling matches the source. |
| TypeScript OOP | Start a [BankAccount](typescript-basics/bank-account-oop/src/index.ts) at 100, deposit 25, withdraw 40, then try withdrawing 90. | The balance reaches 85. The last withdrawal throws `Insufficient funds` and leaves 85 in the account. |
| Computation theory | Run the [Java simulator](theory-of-computation/turing-machine/Main.java) with its built-in tape `10010`. | It prints `Accepted !` and traces states `q0 → q1 → q2 → q1 → q0 → q0 → q3`. The final transition reads the blank marker `#`. |

### Reproduce the examples

Run each snippet from the repository root. The PHP example uses the CLI to supply fixed inputs locally. The exercise echoes input directly and uses hard-coded comparisons, so keep it isolated from real login flows.

```sh
php -r '$_POST = ["username" => "demo", "password" => "sample"]; require "php-basics/if.php";'
```

With Node.js 24, the TypeScript class runs directly. The assertions check both the error and the balance after the failed withdrawal.

```sh
node --input-type=module <<'JS'
import assert from 'node:assert/strict'
import BankAccount from './typescript-basics/bank-account-oop/src/index.ts'
const account = new BankAccount(100)
account.deposit(25)
account.withdraw(40)
assert.equal(account.balance, 85)
assert.throws(() => account.withdraw(90), /Insufficient funds/)
assert.equal(account.balance, 85)
console.log(account.balance)
JS
```

With a JDK and a POSIX shell, compile into a temporary directory so the class files stay outside the archive.

```sh
classes=$(mktemp -d)
javac -d "$classes" theory-of-computation/turing-machine/*.java
java -cp "$classes" Turing.Main
```

## Structure

### `web-basics/`

| Folder | Topic | Stack |
|--------|-------|-------|
| `resume-html/` | Personal resume page — first HTML assignment | HTML |
| `trello-clone/` | Static Trello UI clone | HTML · CSS |
| `photo-album-vue/` | Photo album SPA | Vue 2 · JavaScript |

### `php-basics/`

jQuery + PHP + Bootstrap 4 mini-project with forms, file upload, image resizing, loops, and conditionals — early backend fundamentals.

### `typescript-basics/`

| Folder | Topic |
|--------|-------|
| `bank-account-oop/` | Getter/setter OOP exercise with Jest tests |
| `generic-validation/` | Generic validation system with rules composition |

### `theory-of-computation/`

| Folder | Topic |
|--------|-------|
| `turing-machine/` | Turing Machine simulator (tape + transition function) in Java |

## Education

- **B.Sc. in Computer Engineering**, Khayyam University, Mashhad, Iran (2017–2021)
- **M.Sc. in Artificial Intelligence**, Azad University, Mashhad, Iran (2021–2024)

## Author

Hesam Hadadi — Senior Frontend Engineer · hesamhaddadi.com

---

> This repository consolidates seven previously separate lab repositories (`uni-mabahes-t1`, `php-mini-project`, `Trello-Clone`, `photoalbum`, `bank-acount-oop`, `generic-validation`, `turing-machine`) into one organized archive.
