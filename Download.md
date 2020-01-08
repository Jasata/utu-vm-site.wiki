*Downloading large files uses what is commonly known as `X-Sendfile` (Apache name) feature of a webserver. Essentially, this involves the middle ware sending a response with specific header field, which is recognized by the webserver as an instruction to send a specific (otherwise unavailable) file to the client.*

* **Pro:** Relies almost entirely on provided base technology. Less own code that could fail and took less than a day to implement.
* **Pro:** Releases middleware almost immediately for other requests. Very light on CPU.
* **Con:** Does not easily lend itself to a solution that verifies download (using a checksum).

# Nginx Configuration

Webserver needs an additional `location` directive from where to serve specified files. What makes it special, is configuration parameter `internal`, which tells Nginx that the `location` is for internal redirection and any outside requests to the specified resource (location path) are rejected.

The header field for Nginx is `X-Accel-Redirect`, while Apache version works with `X-Sendfile` header field.

```nginx
location /x-accel-redirect {
    internal;
    alias /var/www/downloads;
}
```

The above example will serve files from `/var/www/downloads/<filename>` when addressed via HTTP header `X-Accel-Redirect: /x-accel-redirect/<filename>`. The location path (`/x-accel-redirect`) can be anything else of course, but this naming should make its purpose crystal clear to anyone examining the system.

## Important Notes

* `location` path is intercepted by the webserver, despite not being served out. For example, if you define `location /download { ...`, you can no longer use path `/download` for anything, either in Nginx or in the middle ware.
* Please don't fall into the `root` vs `alias` trap... (If you used `root`, you would need to create subdirectory `/var/www/downloads/x-accel-redirect`). With `alias`, the files can be located in the `/var/www/downloads` directory.

# Initiating File Transmission (Middleware)

For middleware, initiating file transmission is as simple as;

* Do not send response body.
* Write `X-Accel-Redirect` header and set it's value as the file and path.

The real work is of course in all the basics, such as checking if the file exists and if the user/session has privileges to download, etc. An example from this project's `routes.py`:

```python
@app.route(
    '/download/<path:path>',
    methods = ['GET'],
    strict_slashes = False
)
def download(path = None):
    if not path:
        return "Not Found", 404
    try:
        return api.File().download(path, sso.role)
    except Exception as e:
        app.logger.exception(str(e))
        return "Internal Server Error", 500

```

# Flow

1. Client issues HTTP request `https://vm.utu.fi/download/file.ova`, which is serviced by the above route.
2. The `api.File.download()` contains all the code to verify permissions and the existence of the file. Function will return `flask.Response("")`, with header `response.headers['X-Accel-Redirect'] = "/x-accel-redirect/file.ova"`.
3. This header is recognized by the web server, which understands that having this field means an internal redirection has to be made. Nginx configuration file provides the `location` that matches the path in the header (`/x-accel-redirect`).
4. Nginx looks for `file.ova` from `/var/www/downloads` (the `alias`) and if found, transmits it to the client.

# Resources

* [X-Accel on Nginx Wiki](https://www.nginx.com/resources/wiki/start/topics/examples/x-accel/#x-accel-redirect)
* [Differences between X-Sendfile and X-Accel-Redirect](https://www.nginx.com/resources/wiki/start/topics/examples/xsendfile/)
