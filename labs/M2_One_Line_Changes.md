# Module 2: change one line

Each task names a goal. Change **exactly one line** in the example until the program prints what the task asks for, then run its `Main` class.

Every task starts from the unchanged example. Before the next task, undo your change:

```
git restore .
```

Some tasks have more than one solution. When you have one, look for another.

## Chapter 2.1 Proxies and Aspects

Module `code/ch2_1-proxies-aspects`, package `com.example.shop.ch2_1`.

**A1** `step1_aspect/ex01_first`
The last line of the output reads `class: Checkout`. Everything else still compiles and runs.

**A2** `step1_aspect/ex01_first`
`Checkout` does not pay any more, and `main` gets `null`. Both `[log]` lines are still printed:

```
[log] before pay
[log] after pay
main got: null
```

**A3** `step3_pointcuts/ex11_star`
Two goals, each from the unchanged example:

- a) `[log]` is also printed before `Checkout: status`.
- b) `[log]` is also printed before `Stock: reserve 2`, but still not before `Checkout: status`.

**A4** `step4_proxies/ex17_jdkproxy`
In the block `--- ShopConfig`, the last line reads `getBean(CardPayment.class): works`.

## Chapter 2.2 JdbcTemplate

Module `code/ch2_2-jdbc-template`, package `com.example.shop.ch2_2`.

All four tasks use `step2_queries/ex05_shapes/Main.java`. When the program stops with an exception, read the first line of the stack trace aloud.

**B1** The program stops with an `EmptyResultDataAccessException`.

**B2** The program stops with an `IncorrectResultSizeDataAccessException`.

**B3** The line `brands` reads `[Apple, Apple, LG, Lenovo]`.

**B4** (step 4, after the exceptions) The program stops with a `BadSqlGrammarException`.

## Chapter 2.3 Transactions

Module `code/ch2_3-transactions`, package `com.example.shop.ch2_3`.

**C1** `step1_switch/ex02_declarative`
The line `after` reads `payments [1199, 1299], stock [1, 0, 5]`, as without a transaction.

**C2** `step2_rollback/ex06_checked`
The last line reads `after:   payments [], stock [2, 0, 5]`.

**C3** `step3_propagation/ex08_propagation`
The first line reads `REQUIRED:      payments [], journal [attempt 2]`.
