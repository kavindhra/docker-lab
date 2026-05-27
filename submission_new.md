# Objective
To learn Docker container deployment using port mapping and run multiple web services like Nginx, Apache, Tomcat, and PHP.

---

# Lab 1 — Nginx Web Server

## Commands Used
```bash
docker pull nginx:latest
docker run -d --name nginx-container -p 8080:80 nginx:latest
docker ps
Result
Nginx container running successfully
Access URL: http://localhost:8080
Lab 2 — Apache HTTP Server
Commands Used
docker run -d --name httpd-container -p 9090:80 httpd:latest
docker ps
Result
Apache server running successfully
Access URL: http://localhost:9090
Lab 3 — Tomcat Server
Commands Used
docker run -d --name tomcat-container -p 7070:8080 tomcat:latest
docker ps
Result
Tomcat server running successfully
Access URL: http://localhost:7070
Lab 4 — PHP Application
Commands Used
docker run -d --name php-container -p 6060:80 php:8.2-apache
docker exec -it php-container bash
echo "<?php phpinfo(); ?>" > /var/www/html/info.php
exit
Result
PHP info page created successfully
Access URL: http://localhost:6060/info.php
Lab 5 — Multiple Containers
Commands Used
docker run -d --name web1 -p 8001:80 nginx
docker run -d --name web2 -p 8002:80 nginx
docker run -d --name web3 -p 8003:80 nginx
docker ps
Result
Multiple containers running on different ports
URLs:
http://localhost:8001
http://localhost:8002
http://localhost:8003
Key Learning Outcomes
Understood Docker port mapping (-p option)
Learned container deployment for web servers
Practiced accessing services via browser
Learned multi-container execution
Conclusion

Successfully completed Docker lab exercises using Nginx, Apache, Tomcat, and PHP containers with proper port mapping and verification.


---

If you want, I can also:
✔ :contentReference[oaicite:0]{index=0}  
✔ Or :contentReference[oaicite:1]{index=1}  
✔ Or :contentReference[oaicite:2]{index=2}
guve all together in need to paste then what i need to do after it

Got it — you want everything in one block + what to do next after pasting. Here you go.

✅ STEP 2 — COPY THIS FULL CONTENT (PASTE INTO nano)

Open:

nano submission_new.md

Then paste this FULL content:

# Docker Port Mapping Lab Submission

## Student Details
Name: __________  
Department: EEE  
College: Sri Eshwar College of Engineering  

---

# Objective
To learn Docker container deployment using port mapping and run multiple web services like Nginx, Apache, Tomcat, and PHP.

---

# Lab 1 — Nginx Web Server

## Commands Used
```bash
docker pull nginx:latest
docker run -d --name nginx-container -p 8080:80 nginx:latest
docker ps
Result
Nginx container running successfully
Access URL: http://localhost:8080
Lab 2 — Apache HTTP Server
Commands Used
docker run -d --name httpd-container -p 9090:80 httpd:latest
docker ps
Result
Apache server running successfully
Access URL: http://localhost:9090
Lab 3 — Tomcat Server
Commands Used
docker run -d --name tomcat-container -p 7070:8080 tomcat:latest
docker ps
Result
Tomcat server running successfully
Access URL: http://localhost:7070
Lab 4 — PHP Application
Commands Used
docker run -d --name php-container -p 6060:80 php:8.2-apache
docker exec -it php-container bash
echo "<?php phpinfo(); ?>" > /var/www/html/info.php
exit
Result
PHP info page created successfully
Access URL: http://localhost:6060/info.php
Lab 5 — Multiple Containers
Commands Used
docker run -d --name web1 -p 8001:80 nginx
docker run -d --name web2 -p 8002:80 nginx
docker run -d --name web3 -p 8003:80 nginx
docker ps
Result
Multiple containers running on different ports
URLs:
http://localhost:8001
http://localhost:8002
http://localhost:8003
Successfully completed Docker lab exercises using multiple web servers with proper port mapping.
