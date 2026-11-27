# Simple Cookie Demo

## API Endpoints

All endpoints return `text/plain` responses with a `200 OK` status code.

| Method | Endpoint | Description | Example Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Checks if the `logged_in` cookie is present. | `Logged in: false` (or `true`) |
| `GET` | `/login` | Sets the `logged_in` cookie to `true`. | `Login cookie set` |
| `GET` | `/logout` | Clears all cookies for the current session. | `Cookie destroyed` |

## Usage Examples (Web Browser)

1. Navigate to `http://localhost:3000/` — You will see `Logged in: false`.
2. Navigate to `http://localhost:3000/login` — You will see `Login cookie set`.
3. Return to `http://localhost:3000/` — You will now see `Logged in: true`.
4. Navigate to `http://localhost:3000/logout` — You will see `Cookie destroyed`.
5. Return to `http://localhost:3000/` — You will see `Logged in: false` again.