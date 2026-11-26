# docker-redirect

Tiny Gin web server that redirects every request to a configurable URL.

The server answers any path with an HTTP 307 to the destination, which makes it useful as a catch-all container behind a proxy or for redirecting a retired host.

## Usage

```bash
docker build -t docker-redirect .
docker run --rm -p 8080:8080 -e REDIRECT_TO=https://example.com docker-redirect
```

## Configuration

- `REDIRECT_TO` — destination URL (required)

## License

MIT
