# MovieRental

A Java desktop app for running a small movie rental shop: movies, customers and rentals in one place.

[Документация на български](README.bg.md)

## Features

- Add and view movies and customers
- Rent a movie to a customer
- Search rentals by customer and movie
- Return a movie, edit its return date or delete the rental

## How it works

The interface is built with Swing, with a separate form for each task. Data is stored in an embedded H2 database, so no database server is needed. The tables are created on first use, and rentals link to movies and customers through foreign keys. Queries use JDBC prepared statements.

**Built with:** Java 21, Swing, JDBC, H2

## Run it

1. Import the folder in Eclipse as an existing Java project.
2. Download the [H2 database](https://www.h2database.com) JAR and update its path in the project's build path.
3. Run `MainMenu` from `src/movieRental`.
