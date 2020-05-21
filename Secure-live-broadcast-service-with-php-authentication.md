Requires php to be installed on your server however can be done in any coding language as well.

You may use [Open Broadcaster Software](https://obsproject.com/) to broadcast.
The RTMP server url will be the following: `rtmp://DOMAINORIP/feed/`.
The stream key will be the following: `live?u=USERNAME&t=TOKEN`


```
    rtmp {
        server {
            listen 1935;
            application feed {
                live on;
                notify_method get;
                on_publish http://localhost/publish;
            }
        }
    }
    http {
        server {
            listen 80;
            location /publish {
                alias /home/publish.php;
            }
        }
    }
```


Your php script that will authenticate the publisher will check for valid `USERNAME` and `TOKEN`.
live?u=`USERNAME`&t=`TOKEN`

`/home/publish.php`
```
<?php
$isAuth = false;
$userToken = strip_tags(htmlspecialchars($_GET['u']));
$liveToken = strip_tags(htmlspecialchars($_GET['t']));

// do db check or api call here
if($userToken=='test' && $liveToken=='test'){
   $isAuth = true;
}

if($isAuth){
        // user can publish
	header("HTTP/1.1 201 Created");
} else{
  	header("HTTP/1.1 403 Forbidden");
}
```