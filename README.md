# URL Shortener

A Spring Boot backend service that shortens long URLs and redirects to the original destination, built to practice REST API design and backend fundamentals.

## Overview

Submit a long URL, get back a short code. Visiting the short URL redirects to the original address, with click counts tracked per link.

## Features

- Shorten a URL via a REST endpoint
- Redirect from a short code to the original URL
- Click tracking per short URL
- Runs on an in-memory database — no external setup required

## How It Works

- **Short code generation** — each saved URL gets a database auto-incrementing ID, which is encoded into a short string using Base62 (digits + lowercase + uppercase letters, 62 characters total). Since the underlying ID never repeats, collisions are impossible by construction.
- **Redirects** — a request to a short code returns an HTTP 302 (temporary redirect) rather than 301 (permanent), deliberately: 302 makes the browser re-check with the server on every click, which is what keeps the click count accurate. A 301 would get cached client-side and undercount repeat visits.

## Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database (in-memory)
- Maven

## API Endpoints

**Create a short URL**
```
POST /api/urls
Content-Type: application/json

{
  "url": "https://example.com/some/very/long/path"
}
```
Response:
```json
{
  "shortUrl": "http://localhost:8080/1"
}
```

**Redirect**
```
GET /{shortCode}
```
Responds with a 302 redirect to the original URL.

## How to Run

1. Clone the repository
2. Open in IntelliJ IDEA — **File → Open**, select the folder containing `pom.xml`
3. Wait for Maven to sync dependencies (needs internet, first time only)
4. Run `UrlShortenerApplication.java
5. App starts on `http://localhost:8080

## Known Simplifications

- Generating a short code takes two database writes — one to get the id, one to attach the derived code — rather than one. A production system would pull the next id from a sequence before inserting, to do it in a single write.
- No caching layer (e.g. Redis) — fine for a single instance; would matter under real concurrent load.

## Possible Improvements

- Link expiry
- URL format validation before saving
- Per-IP rate limiting
