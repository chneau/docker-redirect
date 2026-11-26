# docker-redirect

Tiny Gin web server that redirects every request to a configurable URL.

## Usage

```bash
docker build -t docker-redirect .
docker run --rm -p 8080:8080 -e REDIRECT_TO=https://example.com docker-redirect
```

Every path returns an HTTP 307 to `REDIRECT_TO`.

## Configuration

- `REDIRECT_TO` — destination URL (required)

## License

MIT
