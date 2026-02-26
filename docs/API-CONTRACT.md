# API Contract

Version: 0.0.1

## Endpoints

| Method | URI                           | Description                            | AuthN | AuthR | Link |
| ------ | ----------------------------- | -------------------------------------- | ----- | ----- | ---- |
| POST   | /api/auth/register            | Creates a new user account             | No    | No    |      |
| POST   | /api/auth/verify-email        | Verifies email following registration  | No    | No    |      |
| POST   | /api/auth/login               | Logs in a user account                 | No    | No    |      |
| POST   | /api/auth/forgot-password     | Requests a password reset link         | No    | No    |      |
| POST   | /api/auth/reset-password      | Resets a user account's password       | No    | No    |      |
| GET    | /api/movies                   | Fetches all movies                     | Yes   | No    |      |
| GET    | /api/movies/:id               | Fetches a movie details                | Yes   | No    |      |
| POST   | /api/movies                   | Adds a movie                           | Yes   | Admin |      |
| PATCH  | /api/movies/:id               | Updates a movie details                | Yes   | Admin |      |
| DELETE | /api/movies/:id               | Deletes a movie                        | Yes   | Admin |      |
| GET    | /api/movies/:id/reviews       | Fetches all reviews of a movie         | Yes   | No    |      |
| POST   | /api/movies/:id/reviews       | Add a new movie review                 | Yes   | No    |      |
| DELETE | /api/movies/:id/reviews/:id   | Deletes a movie review                 | Yes   | Self  |      |
| PUT    | /api/movies/:id/posters       | Uploads a movie poster                 | Yes   | Admin |      |
| PUT    | /api/movies/:id/trailers      | Uploads a movie trailer                | Yes   | Admin |      |
| GET    | /api/movies/:id/showtimes     | Fetches all showtimes for a movie      | Yes   | No    |      |
| GET    | /api/movies/:id/showtimes/:id | Fetches a showtime details for a movie | Yes   | No    |      |
| POST   | /api/movies/:id/showtimes     | Adds a showtime for a movie            | Yes   | Admin |      |
| PATCH  | /api/movies/:id/showtimes/:id | Updates a showtime details for a movie | Yes   | Admin |      |
| DELETE | /api/movies/:id/showtimes/:id | Deletes a showtime for a movie         | Yes   | Admin |      |
| GET    | /api/reservations             | Fetches all reservations               | Yes   | Self  |      |
| GET    | /api/reservations/:id         | Fetches a reservation details          | Yes   | Self  |      |
| POST   | /api/reservations             | Creates a new movie reservation        | Yes   | No    |      |
| PATCH  | /api/reservations/:id         | Updates a reservation                  | Yes   | Admin |      |
| DELETE | /api/reservations/:id         | Deletes a movie reservation            | Yes   | Self  |      |
| GET    | /api/invoices                 | Fetches all invoices                   | Yes   | Self  |      |
| GET    | /api/invoices/:id             | Fetches an invoice details             | Yes   | Self  |      |
| POST   | /api/invoices/:id/payments    | Creates a new payment for an invoice   | Yes   | Self  |      |
| GET    | /api/users                    | Fetches all users                      | Yes   | Admin |      |
| GET    | /api/users/:id                | Fetches a user details                 | Yes   | Self  |      |
| POST   | /api/users                    | Creates a new user account (By Admin)  | Yes   | Admin |      |
| PATCH  | /api/users/:id                | Updates a user details                 | Yes   | Self  |      |
| DELETE | /api/users/:id                | Deletes a user                         | Yes   | Admin |      |
| GET    | /api/notifications            | Fetches all notifications              | Yes   | Self  |      |
| GET    | /api/notifications/:id        | Fetches a notification details         | Yes   | Self  |      |
