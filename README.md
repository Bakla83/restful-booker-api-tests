# Restful Booker API Tests

![API tests](https://github.com/Bakla83/restful-booker-api-tests/actions/workflows/api-tests.yml/badge.svg)

Postman collection with automated tests for the [Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html) training API. Runs with Newman in GitHub Actions on every push.

## What is covered
30 assertions across 11 requests, run in order as one end-to-end flow.

### Positive flow (folder `Bookings`)
| Request | Checks |
|---|---|
| Health check — `GET /ping` | service is up (201), response text |
| Create token — `POST /auth` | 200, token is a non-empty string, no error reason; token saved to the environment |
| Create booking — `POST /booking` | 200, `bookingid` is a number, saved data matches the request; id saved to the environment |
| Get booking by id — `GET /booking/{id}` | 200, required fields, field types, date format `YYYY-MM-DD` |
| Get all bookings — `GET /booking` | 200, non-empty array, each item has a numeric `bookingid` |
| Update booking — `PUT /booking/{id}` | 200, `firstname` and `totalprice` are updated |
| Delete booking — `DELETE /booking/{id}` | 201, response text |

### Negative scenarios (folder `Negative`)
| Request | Checks |
|---|---|
| Get deleted booking | 404 — the booking is really gone after DELETE |
| Get non-existent booking (`id = 999999999`) | 404 for an id that never existed |
| Create token with wrong password | error `reason` is returned, no token |
| Update without token | 403 — the change is rejected without authorization |

## How to run

### In Postman
1. Click **Import** and select both files from the `postman/` folder.
2. In the top-right corner, select the **Restful Booker** environment.
3. Right-click the collection -> **Run** -> **Run Restful Booker API Tests**.

### With Newman (command line)
Requires [Node.js](https://nodejs.org/).

```bash
npm install -g newman newman-reporter-htmlextra
newman run postman/restful-booker.postman_collection.json \
  -e postman/restful-booker.postman_environment.json \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export reports/report.html
```

The HTML report is saved to `reports/report.html`.

### In CI (GitHub Actions)
The workflow [`api-tests.yml`](.github/workflows/api-tests.yml) runs the collection on every push and pull request.
It can also be started manually: **Actions -> API tests -> Run workflow**.
Each run uploads an HTML report as the `newman-report` artifact.

## API behaviour that differs from REST conventions

While testing, I found several places where Restful Booker does not follow common REST conventions:

| Request | Actual response | Expected by convention | Why it matters |
|---|---|---|---|
| `GET /ping` | 201 Created | 200 OK | 201 means a resource was created, but `/ping` only checks the service |
| `POST /auth` with wrong password | 200 OK + `{"reason": "Bad credentials"}` | 401 Unauthorized | a client that checks only the status code treats a failed login as success |
| `PUT` / `DELETE` without token | 403 Forbidden | 401 Unauthorized | 403 means "known user, no permission", but here the user is not identified at all |
| `PUT` / `DELETE` of a non-existent booking | 405 Method Not Allowed | 404 Not Found | `GET` of the same id returns 404, so the API is inconsistent |
| Successful `DELETE` | 201 Created | 204 No Content | nothing is created by a deletion |
| Error responses | plain text (`Forbidden`, `Not Found`) | structured JSON error | a client cannot tell error causes apart (e.g. expired token vs. no permission) |

**How the tests handle this:** the tests check the **actual** behaviour, so the pipeline stays green and catches real regressions.
Each such test notes the difference in its name, for example `Status code is 403 (API quirk, expected 401)`.
If the API is ever fixed, these tests fail, which is a signal to update this table.

Tests assert the **actual** behaviour so the pipeline stays green; the differences are documented here.

## Notes

- **Run the whole collection, starting with `Create token`.** Tokens expire quickly, and `Create booking` writes a fresh `bookingId` to the environment. Running a single request from the middle may fail with 403 (expired token) or 405 (booking already deleted).
- **The tests create their own data.** Restful Booker is a shared public sandbox: other users change and delete bookings, and the data is reset periodically. That is why ids are never hardcoded and every run creates a new booking.
- **Order of checks in the API:** authorization is checked before the booking is looked up. `Update without token` returns 403 even for a booking that no longer exists, so a client without a token cannot find out whether a booking id exists.
- **Network:** some networks block `herokuapp.com`, and requests fail with `ECONNRESET`. In that case, use the Postman web app with the Cloud Agent, or rely on the GitHub Actions run.

## Project structure

```
postman/
  restful-booker.postman_collection.json   # requests and tests
  restful-booker.postman_environment.json  # baseUrl; token and bookingId are filled during the run
.github/workflows/
  api-tests.yml                            # Newman run on every push
```