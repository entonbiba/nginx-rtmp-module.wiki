You will need php and ffmpeg installed.

This php script will stop the current live feed inject a custom mp4 video and then re-stream the live feed. 

`/home/playad.php`
```
exec('killall --ignore-case --signal SIGTERM  ffmpeg');
exec('ffmpeg -i /home/advideo.mp4 -c:v copy -c:a copy -f flv rtmp://localhost/live/live');
exec('ffmpeg -i rtmp://LIVERTMPFEED -c:v libx264 -c:a copy -f flv rtmp://localhost/live/live');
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
