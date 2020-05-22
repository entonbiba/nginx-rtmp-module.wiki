Requires php to be installed on your server however can be done in any coding language as well.
Nginx modules that need to be enabled:
- http://nginx.org/en/docs/http/ngx_http_secure_link_module.html

This is an example of how to secure hls streams with php and nginx.

First change the `SECRETKEY` in the nginx server code:

```
    http {
        server {
            listen 80;
            listen 443;

            location /auth {
                root /home/auth.php;
                index index.php;
                try_files $uri $uri/ /index.php?$args;
            }

            location /play {
                rewrite /hls/([a-zA-Z0-9_\-]*)/([0-9]*)/(.*)\.(ts|m3u8)$ /hls/$3.$4?token=$1&expires=$2 last;
            }

            location /hls { 
                internal;
                add_header 'Access-Control-Allow-Origin' '*' always;
                add_header 'Access-Control-Expose-Headers' 'Content-Length';

                secure_link $arg_token,$arg_expires;
                secure_link_md5 "$secure_link_expires $remote_addr SECRETKEY";
                if ($secure_link = "") { return 401; }
                if ($secure_link = "0") { return 410; }

                root /home/hls; 

                if ($request_method = 'OPTIONS') {
                    add_header 'Access-Control-Allow-Origin' '*';
                    add_header 'Access-Control-Max-Age' 1728000;
                    add_header 'Content-Type' 'text/plain charset=UTF-8';
                    add_header 'Content-Length' 0;
                    return 204;
                }

                types {
                    application/vnd.apple.mpegurl m3u8;
                    video/mp2t ts;
                }
            }

        }
    }
```

In order to get the TOKEN and EXPIRE you will make a request to your auth.php script to authenticate the request.
Change the `SECRETKEY` in the php code so it matches the nginx server code:
`/home/auth.php`
```
<?php
    // do db authentication first before running the following code

    // will generate valid authentication url to play stream
    $ip = $_SERVER['REMOTE_ADDR'];
    $key = 'SECRETKEY';
    $expire = time() + (60 * 60 * 24 * 30 * 12);
    $md5 = md5("$expire $ip $key", true);
    $md5 = base64_encode($md5);
    $a = str_replace('=', '', $md5);
    $b = str_replace('+', '-', $a);
    $c = str_replace('/', '_', $b);
    echo '/play/hls/'.$c.'/'.$expire.'/indexorstreamname.m3u8';

```

Once the authentication is passed the script will return the following url to use in a player.
`https://domain/play/hls/TOKEN/EXPIRE/indexorstreamname.m3u8`


