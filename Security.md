## Authentication

There's no authentication module integrated into the object-service. That way, authentication can be handled independently by e.g. a reverse proxy like Nginx.

### Basic Authentication

It's possible to enable basic authentication for the API using Nginx.

```
location / {
    if ($request_method = OPTIONS) {
        auth_basic off;
    }

    auth_basic "Restricted";
    auth_basic_user_file /path/to/.htpasswd;

    proxy_pass http://127.0.0.1:4567;
    proxy_set_header Host $host:4567;
    proxy_set_header Connection "close";
}
```