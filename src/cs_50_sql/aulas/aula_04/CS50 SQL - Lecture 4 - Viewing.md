# CS50 SQL - Lecture 4 - Viewing

TABLE OF CONTENTS

- 00:00:00 - Introduction
- 00:00:17 - Views
- 00:06:18 - Simplifying
- 00:21:15 - Aggregating
- 00:32:58 - Temporary Views
- 00:38:49 - Common Table Expressions
- 00:44:28 - Partitioning
- 00:53:10 - Securing
- 01:00:22 - Triggers with Views

## View

- A view is a virtual table defined by a query.
- Say we wrote a query to join three tables, as in the previous example, and then select the relevant columns. The new table created by this query can be saved as a view, to be further queried later on
- Views are useful for:
    - simplifying: putting together data from different tables to be queried more simply,
    - aggregating: running aggregate functions, like finding the sum, and storing the results,
    - partitioning: dividing data into logical pieces,
    - securing: hiding columns that should be kept secure. While there are other ways in which views can be useful, in this lecture we will focus on the above four.

## Common Table Expression (CTE)

- A regular view exists forever in our database schema. A temporary view exists for the duration of our connection with the database. A CTE is a view that exists for a single query alone.

## Partitioning

- Views can be used to partition data, or to break it into smaller pieces that will be useful to us or an application. For example, the website for the International Booker Prize has a page of longlisted books for each year the prize was awarded. However, our database stores all the longlisted books in a single table. For the sake of creating the website, or a different purpose, it might be useful to have a different table (or view) of books for each year.