# CS50 SQL - Lecture 5 - Optimizing

TABLE OF CONTENTS

- 00:00:00 - Introduction
- 00:00:17 - Optimizing
- 00:12:00 - Indexes
- 00:16:59 - Query Plans
- 00:27:47 - Covering Indexes
- 00:31:52 - B-Trees
- 00:49:11 - Partial Indexes
- 00:54:00 - Vacuum
- 00:59:49 - Transactions
- 01:16:07 - Race Conditions
- 01:23:00 - Locks

## Commands

- .timer on
- .timer off

## Transactions

- To an outside observer, it should seem like the different parts of a transaction happen all at once. In database terminology, a transaction is an individual unit of work — something that cannot be broken down into smaller pieces.

- Transactions have some properties, which can be remembered using the acronym ACID:
    - **atomicity**: can’t be broken down into smaller pieces,
    - **consistency**: should not violate a database constraint,
    - **isolation**: if multiple users access a database, their transactions cannot interfere with each other,
    - **durability**: in case of any failure within the database, all data changed by transactions will remain.

## Race Conditions

- Transactions can help guard against race conditions.
- A race condition occurs when multiple entities simultaneously access and make decisions based on a shared value, potentially causing inconsistencies in the database. Unresolved race conditions can be exploited by hackers to manipulate the database.
- In the lecture, an example of a race condition is discussed wherein two users working together can exploit momentary inconsistencies in the database to rob the bank.
- However, transactions are processed in isolation to avoid the inconsistencies in the first place. Each transaction dealing with similar data from our database will be processed sequentially. This helps prevent the inconsistencies that an adversarial attack can exploit.
- To make transactions sequential, SQLite and other database management systems use locks on databases. A table in a database could be in a few different states:
    - **UNLOCKED**: this is the default state when no user is accessing the database,
    - **SHARED**: when a transaction is reading data from the database, it obtains shared lock that allows other transactions to read simultaneously from the database,
    - **EXCLUSIVE**: if a transaction needs to write or update data, it obtains an exclusive lock on the database that does not allow other transactions to occur at the same time (not even a read)