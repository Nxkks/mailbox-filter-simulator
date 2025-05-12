# Java Mail Server

Console-based mail server simulation written in Java 21.

## Features

- create and list users;
- send messages between users;
- view inbox, outbox, and spam folders;
- configure spam filters;
- combine multiple filters;
- validate common input errors;
- run unit tests with JUnit 5.

## Spam filters

- `SimpleSpamFilter` — detects the word `spam`;
- `KeywordsSpamFilter` — detects configured keywords;
- `RepetitionSpamFilter` — detects excessive word repetition;
- `SenderSpamFilter` — blocks a selected sender;
- `CompositeSpamFilter` — combines several filters.

## Project structure

```text
src/main/java/mailserver/   application source code
src/test/java/mailserver/   JUnit 5 tests
docs/assignment.pdf         original assignment
```

## Requirements

- Java 21
- Maven 3.9+

## Run

```bash
mvn clean compile
java -cp target/classes mailserver.Main
```

## Test

```bash
mvn test
```

## Available commands

`add`, `list`, `send`, `inbox`, `spam`, `outbox`, `setfilter`, `help`, `exit`

## Background

This project was completed as Java homework 2. The original deadline was May 12, 2025.
