# Simple Tool Rental API – Automated Tests

![API Tests](https://github.com/matibarluenga/tool-rental-api-tests/actions/workflows/api-tests.yml/badge.svg)

Automated API tests for the [Simple Tool Rental API](https://simple-tool-rental-api.click) built with **Postman** and run with **Newman** in **GitHub Actions** on every push and pull request.

**[View the latest test report](https://matibarluenga.github.io/tool-rental-api-tests/)**: HTML report of the last run on `main`, published to GitHub Pages.

## What's covered

- **Tools**
  - `GET /status`: status code and `status: UP` in the body
  - `GET /tools`: status code, response time, and required fields on every item (a random tool is saved for the order tests)
- **API Authentication**
  - `POST /api-clients`: registers a client with random data, checks the access token is returned and saves it for the next requests
- **Orders**
  - `POST /orders`: creates an order with the saved bearer token, checks status code and response structure (`created`, `orderId`)
  - `GET /orders/:orderId?invoice=true`: retrieves the created order and checks its main fields

Requests run in order and share data through environment variables (`accessToken`, `tool id`, `orderId`), so the suite covers an end-to-end flow: register, create an order and read it back.

## Tech stack

- Postman (collection + environment)
- Newman + newman-reporter-htmlextra
- GitHub Actions

## Run locally

```bash
npm ci
npm test
```

The HTML report is generated at `reports/index.html`.

## CI

Each run uploads the HTML report as the `newman-report` artifact (available in the Actions tab, kept for 30 days).

On `main`, the same report is also published to [GitHub Pages](https://matibarluenga.github.io/tool-rental-api-tests/), so the latest results can be viewed without downloading anything.

## Notes

Tests run against a public third-party API, so occasional failures may be caused by the service being unavailable.
