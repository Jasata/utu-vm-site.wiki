*This page documents the techniques and configurations needed to allow reliable uploading of multi-gigabyte files over HTTP.*

# Technical Notes

Old-school browser engine upload is often, for a reason, capped at 1 MB only (Nginx default). It is not a very good idea to remove this limit ... or even configure it so high that it supports all possible virtual machine image file sizes, because leaves the whole server very vulnerable to a type of DoS attack where the resources are being compromised faster then they can be recovered.

Small sites that do not worry too much about such things happening might still opt to do so, because controlled solutions are often relatively complex.

**This solution, even with chunk based transmission scheme, is likely to need an increase on this limitation (see below).**

## Nginx - 413 Request Entity Too Large

`/etc/nginx/nginx.conf`:
```ini
html {
    ...
    client_max_body_size 100M;
}
```

***NOTE: Default configuration of Flow.js will result last chunk being up to 200% of the configured chunk size!*** This is by design, as it has been created for media uploads, which need either the beginning or the end of the media file to read its properties - and it has a feature to send head and tail of the file first, so that the server can analyze it while the rest of the bulk is still being transmitted. Head is always the size of the chunk, but in order to ensure that the last chunk is usable, they opted a model where the last chunk equals the second last and the last bundled together.

This ***can*** be configured out of the library, but because it is a variable entirely in the hands of the browser, it would be really stupid NOT to configure Nginx with 2x the size of the largest Flow.js chunk value.

## Flow.js and HTML5 File API

tba