# httpwut

Debug an HTTP request from the terminal: status, headers, a timing breakdown (DNS, TCP, TLS, wait, download) and the redirect chain. Use it when curl does not tell you where the time goes.

[![npm](https://img.shields.io/npm/v/@v0idd0/httpwut?color=00f6d0&labelColor=050914)](https://www.npmjs.com/package/@v0idd0/httpwut)
[![test](https://github.com/voidd0/httpwut/actions/workflows/test.yml/badge.svg)](https://github.com/voidd0/httpwut/actions/workflows/test.yml)
[![license](https://img.shields.io/badge/license-MIT-00f6d0?labelColor=050914)](LICENSE)

## Install

```bash
npm install -g @v0idd0/httpwut
```

Or run it once without installing: `npx @v0idd0/httpwut --help`. Needs Node.js 18 or newer. No dependencies.

## Example

Status, timing and headers for a plain GET. Output from a real run on 2026-11-26:

```console
$ httpwut https://example.com --timing --headers-only

  httpwut
  ────────────────────────────
  STATUS
  ──────
  200 OK ✓ HTTP/1.1

  TIMING
  ──────
  DNS:      █████████░░░░░░░░░░░  35ms
  TCP:      █░░░░░░░░░░░░░░░░░░░  2ms
  TLS:      █████░░░░░░░░░░░░░░░  21ms
  Wait:     █████░░░░░░░░░░░░░░░  18ms
  TTFB:     ███████████████████░  76ms
  Download: █░░░░░░░░░░░░░░░░░░░  3ms
  ────────────────────────────────────────
  Total:    79ms

  HEADERS
  ───────
  date: Thu, 26 Nov 2026 12:22:42 GMT
  content-type: text/html; charset=utf-8
  transfer-encoding: chunked
  connection: keep-alive
  server: cloudflare
  last-modified: Wed, 25 Nov 2026 23:44:53 GMT
  allow: GET, HEAD
  accept-ranges: bytes
  age: 10325
  cf-cache-status: HIT
  cf-ray: a608dc3429c7221f-MAN
  alt-svc: h3=":443"; ma=86400
```

Follow a redirect and print only the final status code. The exit code is 0 on a 2xx answer.

```console
$ httpwut http://github.com -L --status-only
  REDIRECT CHAIN
  ──────────────
  301 http://github.com
  200 https://github.com/

  200
```

Print the curl command for a request without sending it.

```console
$ httpwut https://example.com -H "Accept: text/html" --curl
curl -H "Accept: text/html" "https://example.com"
```

## Usage

```text
httpwut v2.0.5
HTTP request debugger

Usage:
  httpwut <url> [options]

Request:
  -X, --method <method>      HTTP method (GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS)
  -H, --header <header>      Add header (can use multiple times)
  -d, --data <data>          Request body (inline)
  --data-file <path>         Read request body from file (pass '-' for stdin)
  --query <k=v>              Append query param (can use multiple times)
  --bearer <token>           Shortcut for 'Authorization: Bearer <token>'
  -u, --user <user:pass>     Basic auth shortcut

Output:
  -o, --output <file>        Save response body to file
  --json                     Emit a single machine-readable JSON envelope
  --curl                     Print equivalent curl command (no request made)
  -v, --verbose              Show everything (headers, body, timing, all)
  --headers-only             Show only response headers
  --body-only                Show only response body (raw, no chrome)
  --status-only              Show only status code (+ proper exit code)
  --timing                   Show DNS/TCP/TLS/wait/download breakdown

Behavior:
  -e, --expect <codes>       Expected status codes (comma-separated), sets the exit code
  -L, --follow               Follow redirects (prints the chain)
  --compare <url>            Diff headers / body / timing against another endpoint
  --insecure                 Skip SSL verification
  --timeout <ms>             Request timeout (default 30000)
  --retry <n>                Retry on network errors up to N times (default 0)
  --retry-delay <ms>         Base delay between retries, linear backoff (default 500)
  --retry-on-status <codes>  Also retry on these status codes (e.g. 502,503,504)
  -h, --help                 Show this help
  --version                  Show version

Examples:
  httpwut https://api.github.com/users/octocat
  httpwut https://api.example.com -X POST -d '{"name":"test"}'
  httpwut https://api.example.com --bearer $TOKEN
  httpwut https://api.example.com -u admin:secret --query limit=10 --query page=2
  httpwut https://api.example.com --data-file @./payload.json
  httpwut https://api.example.com --timing
  httpwut https://api.example.com --retry 3 --retry-on-status 502,503,504
  httpwut https://api.example.com --curl              # print curl, do nothing
  httpwut https://api.example.com --json | jq .status # machine output

Docs and issues: https://github.com/voidd0/httpwut
```

## Notes

The exit code is 0 when the final status is 2xx, or when it is one of the codes given to `--expect`, and 1 otherwise. Timings differ on every run. Without `-L` a redirect is reported as it is, not followed.

## License

MIT, see [LICENSE](LICENSE).

---

Made by [vøiddo](https://voiddo.com/?src=gh). More command line tools: [voiddo.com/packages](https://voiddo.com/packages/?src=gh).
We also run data scrapers for job boards, shops and ad libraries: [voiddo.com/scrapers](https://voiddo.com/scrapers/?src=gh).
