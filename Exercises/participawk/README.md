@klitwinetz ➜ /workspaces/IT-612 (main) $ grep -nE '\[[0-9]{2}/[A-Za-z]{3}/[0-9]{4}:[0-9]{2}:[0-9]{2}:[0-9]{2}\]' Exercises/participawk/awk.log
1:192.168.1.10 - - [01/Apr/2026:09:15:22] "GET /index.html" 200 1024
2:192.168.1.15 - - [01/Apr/2026:09:15:25] "GET /api/users" 500 312
3:10.0.0.5 - - [01/Apr/2026:09:15:30] "POST /login" 401 215
4:192.168.1.10 - - [01/Apr/2026:09:16:01] "GET /dashboard" 200 4096
5:10.0.0.5 - - [01/Apr/2026:09:16:05] "POST /login" 401 215
6:10.0.0.5 - - [01/Apr/2026:09:16:12] "POST /login" 200 512
7:192.168.1.15 - - [01/Apr/2026:09:17:00] "GET /api/users" 500 312
8:192.168.1.20 - - [01/Apr/2026:09:17:30] "GET /about" 404 128
@klitwinetz ➜ /workspaces/IT-612 (main) $ 