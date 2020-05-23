
Start the stream

`/home/start.php`
```
if(empty(exec('pgrep ffmpeg'))){
    exec('ffmpeg -i rtmp://LIVERTMPFEED -c:v libx264 -c:a copy -f flv rtmp://localhost/live/live');
}
```

Stop the stream

`/home/stop.php`
```
exec('killall --ignore-case --signal SIGTERM  ffmpeg');
```

`nginx conf`
```
application live { 
        allow publish 127.0.0.1;
        allow publish 0.0.0.0;
        deny publish all;
        live on; 
        hls on; 
        hls_path /home/hls/; 
}
```