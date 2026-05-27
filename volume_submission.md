# Scenario 1 — Nginx Container with Docker Volume Persistence

## Objective
- Create Docker volume
- Deploy Nginx container with volume and port mapping
- Verify data persistence after container deletion

---

## Commands Used

### Create Volume
```bash
docker volume create mydata
Run Nginx Container
docker run -d --name nginx-container -p 8080:80 -v mydata:/usr/share/nginx/html nginx:latest
Check Running Container
docker ps
Access Website

http://localhost:8080


---

## After Customization Steps

```bash
docker exec -it nginx-container bash
apt update
apt install zip unzip wget net-tools -y
wget -O mywebsite.zip https://templatemo.com/download/templatemo_620_compression
unzip mywebsite.zip
cp -rv templatemo_620_compression/* /usr/share/nginx/html/
exit
Verify Persistence
docker stop nginx-container
docker rm nginx-container
Create New Container with Same Volume
docker run -d --name nginx-new -p 9090:80 -v mydata:/usr/share/nginx/html nginx:latest
Validate

http://localhost:9090

Scenario 2 — MySQL Container with Volume Persistence
Create Volume
docker volume create mysql-data
Run MySQL Container
docker run -d \
--name mysql-container \
-p 3306:3306 \
-v mysql-data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=redhat \
mysql:8.0
Login and Create Database
docker exec -it mysql-container bash
mysql -u root -p

Password:

redhat
SQL Commands
CREATE DATABASE companydb;
USE companydb;

CREATE TABLE employees (
id INT PRIMARY KEY AUTO_INCREMENT,
name VARCHAR(50),
department VARCHAR(50)
);

INSERT INTO employees(name, department)
VALUES ('John','Linux'), ('David','DevOps'), ('Sam','Cloud');

SELECT * FROM employees;
Verify Persistence
docker stop mysql-container
docker rm mysql-container
Create New Container Using Same Volume
docker run -d \
--name mysql-new \
-p 3307:3306 \
-v mysql-data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=redhat \
mysql:8.0
Validate Data Still Exists
docker exec -it mysql-new bash
mysql -u root -p
SHOW DATABASES;
USE companydb;
SELECT * FROM employees;
Key Learning Outcomes
Docker Volume usage for persistence
Port mapping between host and container
Data retention after container deletion
MySQL database persistence using volumes
Conclusion

Successfully completed Docker Volume and Port Mapping lab with persistent storage and multi-container validation.
