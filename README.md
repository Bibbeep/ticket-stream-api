> This project specification is based on [roadmap.sh](https://roadmap.sh/projects/movie-reservation-system).

# Ticket Stream API

A backend system for a movie reservation service. The service allows users to sign up, log in, browse movies, reserve seats for specific showtimes, and manage their reservations. The system features user authentication, movie and showtime management, seat reservation functionality, and reporting on reservations.

## Requirements

### User Authentication and Authorization

- Users should be able to sign up and log in.

- Roles for users, such as admin and regular user. Admins should be able to manage movies and showtimes.

- Regular users should be able to reserve seats for a showtime.

> Create the initial admin using seed data. Only admins should be able to promote other users to admin and be able to do things related to movie management, reporting, etc.

### Movie Management

- Admins should be able to add, update, and delete movies.

- Each movie should have a title, description, and poster image.

- Movies should be categorized by genre.

- Movies should have showtimes.

### Reservation Management

- Users should be able to get the movies and their show times for a specific date.

- Users should be able to reserve seats for a showtime, see the available seats, and select the seats they want.

- Users should be able to see their reservations and cancel them (only upcoming ones).

- Admins should be able to see all reservations, capacity, and revenue.

### Implementation Considerations

- Think about the data model and relationships between entities.

- Think about how to avoid overbooking, and how to handle seat reservations.

- Think about how to handle the scheduling of showtimes.

- Think about how to handle the reporting of reservations.

- Think about how to handle the authentication and authorization of users.

> Note from Roadmap.sh: This project is quite complex and will require you to think about the design and implementation of the system. You can use any programming language and database of your choice. I would recommend using a relational database such as MySQL or PostgreSQL. Once you have finished this project, you will have a good understanding of how to implement complex business logic, think about the data model and relationships, and complex queries. You can also extend this project by adding more features such as payment processing, email notifications, etc.
