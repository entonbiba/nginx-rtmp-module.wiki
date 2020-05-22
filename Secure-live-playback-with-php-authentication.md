Requires php to be installed on your server however can be done in any coding language as well.

This is an example of how to secure hls streams with php and nginx.

```
    http {
        server {
            listen 80;
            location /publish {
                alias /home/publish.php;
            }

        }
    }
```

