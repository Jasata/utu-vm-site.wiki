*This page documents the techniques and configurations needed to allow reliable uploading of multi-gigabyte files over HTTP.*

## Nginx - 413 Request Entity Too Large

`/etc/nginx/nginx.conf`:
```ini
html {
    ...
    client_max_body_size 100M;
}
```

Could be that it needs to be even larger...

## Flow.js and HTML5 File API

tba