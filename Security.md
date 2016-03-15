## Authentication

There's no authentication module integrated into the object-service. That way, authentication can be handled independently by e.g. a reverse proxy like Nginx. Either way, you have to ensure that your firewall blocks external access to the port which the `object-service` is listening on, since `sparkjava` doesn't have a setting to listen on the loopback interface only.

### Basic Authentication

It's possible to enable basic authentication for the API using Nginx as reverse proxy.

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

If you choose basic authentication, you have to enable it in the `control-ui` when building it.<br>
See [`authentication`](https://github.com/coolcrowd/control-ui#configuration), which must then be `true`.

### SSH Tunnel

Instead of making the port available to the outside, you can also log in using a SSH tunnel.

```
ssh -f -L 3000:localhost:4567 -l username server.example.com -N
```

Others can't log in, because the port isn't available outside, but you can, because you can login into the server and forward the port to your local machine. You can then use `localhost:4567` to login. Be aware, that anybody with access to your server can usually use port forwarding and thus access the `control-ui` then.