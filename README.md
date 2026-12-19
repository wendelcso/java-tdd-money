# Java TDD Money

[![Java CI with Maven](https://github.com/wendelcso/java-tdd-money/actions/workflows/ci.yml/badge.svg)](https://github.com/wendelcso/java-tdd-money/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk)
![JUnit 5](https://img.shields.io/badge/JUnit-5.10.2-25A162?logo=junit5)
![Maven](https://img.shields.io/badge/Maven-Surefire%203.2.5-C71A36?logo=apachemaven)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

Multi-currency monetary value case study implemented incrementally in Java 17 and JUnit 5 through Red-Green-Refactor Test-Driven Development (TDD) cycles for Software Engineering II (BCC323 / UFOP), based on Kent Beck's *Test-Driven Development: By Example* (Chapters 1–11).

## 1. Problem Definition

Represent monetary amounts paired with currency codes (`USD`, `CHF`) supporting scalar multiplication and value-based equality without mutating existing instances or duplicating currency subclasses. Each commit in the repository history corresponds to an incremental Red-Green-Refactor step progressing from separate `Dollar` and `Franc` classes to a unified `Money` class.

## 2. Architecture & Directory Layout

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml                       # GitHub Actions CI (JDK 17 + mvn -B test)
├── src/
│   ├── main/java/com/tdd/money/
│   │   └── Money.java                   # Unified Money value class
│   └── test/java/com/tdd/money/
│       └── MoneyTest.java               # JUnit 5 unit test suite
├── .gitignore
├── LICENSE
├── pom.xml                              # Maven build and JUnit Jupiter 5.10.2 dependency
└── README.md
```

Execution flow:

```text
mvn -B test -> maven-surefire-plugin 3.2.5 -> JUnit Jupiter 5.10.2 -> MoneyTest -> Money
```

## 3. Technical Decisions

- **Value-Object Design (`Money.java`):** Stores `protected int amount` and `private String currency` behind static factory methods `Money.dollar(int)` (`"USD"`) and `Money.franc(int)` (`"CHF"`), decoupling callers and tests from concrete currency subclasses.
- **Immutable Multiplication:** `times(int multiplier)` returns `new Money(amount * multiplier, currency)` rather than mutating `this.amount`.
- **Currency-Aware Equality:** `equals(Object object)` compares both numeric `amount` and `currency()` string equality, preventing `5 CHF` from equaling `5 USD`.
- **Unit Test Coverage (`MoneyTest.java`):**
  - `testMultiplication`: verifies `Money.dollar(5).times(2)` equals `10 USD` and `.times(3)` equals `15 USD`.
  - `testEquality`: verifies reflexive value equality (`5 USD == 5 USD`), numeric inequality (`5 USD != 6 USD`), and cross-currency inequality (`5 CHF != 5 USD`).
  - `testCurrency`: verifies factory currency tags (`"USD"` and `"CHF"`).
- **CI Pipeline (`.github/workflows/ci.yml`):** Runs `mvn -B test` on Ubuntu with Temurin JDK 17 on pushes and pull requests targeting `main` and `develop`.

## 4. Prerequisites & Environment Variables

- **Java Development Kit (JDK):** 17 (`maven.compiler.source` and `maven.compiler.target` set to `17` in `pom.xml`)
- **Build Tool:** Apache Maven (uses `maven-surefire-plugin` `3.2.5` and `junit-jupiter` `5.10.2`)

**Environment variables:** None. No environment variables are read or required by the library, test suite, or build configuration.

## 5. Installation, Build & Run Commands

```bash
git clone https://github.com/wendelcso/java-tdd-money.git
cd java-tdd-money

# Run JUnit 5 tests in batch mode
mvn -B test

# Compile and package the JAR artifact
mvn package
```

## 6. Screenshots & Media

<!-- TODO: Capture terminal output from `mvn -B test` or a passing GitHub Actions CI run and save to `docs/media/maven-test-run.png` -->
![Maven Test Run Placeholder](docs/media/maven-test-run.png)

## 7. Limitations & Next Steps

### Current Limitations
- `Money.equals(Object)` casts `(Money) object` directly without `null` or `instanceof` guards and does not override `hashCode()`.
- `amount` is stored as a primitive `int`, which excludes fractional currency values (cents) and risks overflow on large multipliers.
- Cross-currency addition and exchange-rate reduction (`Expression`, `Sum`, and `Bank` from later chapters of Kent Beck's book) are not implemented.
- `Money` and its methods are package-private (`com.tdd.money`), limiting reuse from external packages.

### Next Steps
- Guard `equals(Object)` against `null`/non-`Money` arguments and implement a matching `hashCode()` using `Objects.hash(amount, currency)`.
- Evaluate switching `amount` to `BigDecimal` or explicit minor-unit `long` values for cent precision.
- Implement `Expression`, `Sum`, and `Bank` through incremental TDD cycles to support multi-currency addition and conversion rates.
- Expose a public API if external consumption is required, and add parameterized JUnit 5 tests covering edge cases.

## References

- Kent Beck, *Test-Driven Development: By Example* (Chapters 1–11)
- Original lab guide: [mtov/AulaPraticaTDD](https://github.com/mtov/AulaPraticaTDD) — Prof. Marco Tulio Valente
- Course adaptation (BCC323 / UFOP): [alinebrito/AulaPraticaTDD-ESII](https://github.com/alinebrito/AulaPraticaTDD-ESII) — Prof. Aline Brito

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
