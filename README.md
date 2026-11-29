Automated REST API test suite for the Restful-Booker practice API, built with Playwright (API testing), TypeScript, JSON Schema validation and GitHub Actions.

Highlights
[] automated tests covering CRUD, authentication, status codes and response data
Negative and boundary tests (missing fields, wrong data types, invalid IDs, long strings)
JSON Schema validation on key responses
Chained end-to-end flows: create, read, update, delete, verify
Test plan and [5] documented defects with steps to reproduce, expected vs actual results and severity
CI pipeline that runs on every push and publishes an HTML report
Tech Stack
Area	Tool
Test runner	Playwright Test (API testing, request fixture)
Language	TypeScript
Schema validation	Ajv (JSON Schema)
CI/CD	GitHub Actions
Version control	Git / GitHub
API Under Test

Restful-Booker: https://restful-booker.herokuapp.com

Endpoint	Method	Purpose
/ping	GET	Health check
/auth	POST	Create auth token
/booking	GET	List booking IDs (with filters)
/booking/:id	GET	Get one booking
/booking	POST	Create a booking
/booking/:id	PUT	Full update (needs token)
/booking/:id	PATCH	Partial update (needs token)
/booking/:id	DELETE	Delete (needs token)
What Is Covered
Area	Examples	Count
Health check	/ping returns 201	[1]
Authentication	valid login returns token, wrong credentials rejected	[5]
Create booking	valid body, response data matches request, schema check	[8]
Read booking	by ID, list, filter by name and dates, non-existent ID returns 404	[8]
Update booking	PUT and PATCH with token, without token, with invalid token	[8]
Delete booking	with token, without token, delete then GET returns 404	[5]
Negative and boundary	missing fields, wrong types, very long strings, empty body	[5]
End-to-end flows	create, read, update, delete, verify	[2]

Update the counts to match your real tests.

Project Structure
restful-booker-api-tests/
  .github/workflows/
    api-tests.yml
  docs/
    test-plan.md
    bug-reports.md
  schemas/
    booking.schema.json
    auth.schema.json
  test-data/
    bookings.json
  tests/
    auth.spec.ts
    create-booking.spec.ts
    get-booking.spec.ts
    update-booking.spec.ts
    delete-booking.spec.ts
    negative.spec.ts
    e2e-flow.spec.ts
  utils/
    api-client.ts
    schema-validator.ts
  playwright.config.ts
  package.json
  README.md
Getting Started
Prerequisites
Node.js 18 or higher
Git
Setup
bash
git clone https://github.com/YOUR-USERNAME/restful-booker-api-tests.git
cd restful-booker-api-tests
npm install
Run all tests
bash
npx playwright test
Run one file
bash
npx playwright test tests/auth.spec.ts
Open the HTML report
bash
npx playwright show-report
Configuration

The base URL and credentials live in playwright.config.ts and a local .env file. Do not commit real secrets. The Restful-Booker demo credentials are public, but keep the habit:

BASE_URL=https://restful-booker.herokuapp.com
AUTH_USER=admin
AUTH_PASS=password123

Add .env to .gitignore.

Example Test
ts
import { test, expect } from '@playwright/test';

test('create booking returns 200 and matches request data', async ({ request }) => {
  const payload = {
    firstname: 'Ali',
    lastname: 'Khan',
    totalprice: 150,
    depositpaid: true,
    bookingdates: { checkin: '2026-12-01', checkout: '2026-12-05' },
    additionalneeds: 'Breakfast',
  };

  const res = await request.post('/booking', { data: payload });
  expect(res.status()).toBe(200);

  const body = await res.json();
  expect(body.bookingid).toBeGreaterThan(0);
  expect(body.booking.firstname).toBe('Ali');
});
Test Documentation
Test Plan: scope, approach, test types, risks
Bug Reports: defects found while testing, with steps to reproduce, expected vs actual results and severity
Sample Defect
Field	Detail
Title	[Short description of the issue]
Endpoint	[e.g. POST /booking]
Steps	1. Send request with ... 2. Observe response
Expected	[e.g. 400 Bad Request]
Actual	[e.g. 500 Internal Server Error]
Severity	[Low / Medium / High]
CI/CD

The workflow in .github/workflows/api-tests.yml runs on every push and pull request. It installs dependencies, runs the suite and uploads the Playwright HTML report as a build artifact.

Known API Behaviours

Restful-Booker is a practice API and has some quirks. These are documented in the bug reports instead of being hidden, for example:

Missing or invalid token on update and delete returns 403, not 401
Wrong login credentials return 200 with a reason message instead of an error status
Successful DELETE returns 201 instead of 204

Check the live API before you finalize your assertions, because behaviour can change.
