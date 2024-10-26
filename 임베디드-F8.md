# Raspberry Pi에서 MySQL(MariaDB) 설치 및 설정 가이드

이 가이드는 Raspberry Pi에서 **MySQL(MariaDB) 서버**를 설치하고 DHT11 데이터를 수집하기 위한 데이터베이스와 테이블을 생성하는 방법을 설명합니다.

## 1. MariaDB(MySQL) 서버 설치

1. **MariaDB 설치**  

<img width="70%" src="https://github.com/user-attachments/assets/8c87dc29-9d97-43a0-9f4a-b50fb5546cde"/> - mysql설치

   `sudo apt-get install mariadb-server`

2. **MariaDB 서버 시작**  
   설치 후 MariaDB 서비스를 시작하고, 상태를 확인합니다.  
   `sudo service mysql start`  
   `sudo service mysql status`  
   `active (running)` 상태면 MariaDB가 정상적으로 실행 중입니다.

3. **MariaDB 루트 사용자 로그인**  
   루트 계정으로 MariaDB에 로그인합니다.  
   `sudo mysql -u root -p`

## 2. 데이터베이스 및 테이블 생성

1. **데이터베이스 생성**  
   DHT11 데이터를 저장할 데이터베이스 `raspi_dht11`를 생성하고 UTF-8 인코딩을 설정합니다.  
   `create database raspi_dht11 character set utf8 collate utf8_general_ci;`

<img width="70%" src="https://github.com/user-attachments/assets/3b4d3931-ceca-46d5-999b-61a922b21dd4"/> - show database

2. **데이터베이스 접속**  
   방금 생성한 `raspi_dht11` 데이터베이스에 접속합니다.  

<img width="70%" src="https://github.com/user-attachments/assets/7e659568-ff1d-451b-8653-76303df614ff"/>  -use raspi_dht11

   `use raspi_dht11;`

<img width="70%" src="https://github.com/user-attachments/assets/4b4211bb-71ed-44e4-863c-6e1f6a34c9bb"/> - use raspi

3. **테이블 생성**  
   DHT11 센서 데이터 수집을 위한 테이블 `collect_data_red`를 생성합니다.  

<img width="70%" src="https://github.com/user-attachments/assets/3f6de95b-4ef8-46eb-9351-973dae6f5c0c"/> - table 작성

   ```sql
   create table collect_data_red (
       sensor varchar(30) not null,
       collect_time datetime not null,
       temp_c float,
       temp_f float,
       humidity float
   ); 
```
4. 테이블 생성 확인

- 테이블이 제대로 생성되었는지 확인하려면 다음 명령어를 입력합니다.  

  `show tables;`

<img width="70%" src="https://github.com/user-attachments/assets/797727ec-ada3-41da-9b52-a1f41746a4f1"/> -show tables

## 3. 사용자 계정 생성 및 권한 부여

1. **새로운 사용자 생성**  
   새로운 사용자 `raspi-user`를 생성하고 비밀번호를 설정합니다.  
   `create user 'raspi_user' identified by 'kim8155';`

<img width="70%" src="https://github.com/user-attachments/assets/26c33f0c-3bd1-4203-9704-6c741b9cc265"/> user 생성, 모든 권한 부여

2. **DB에 권한 부여**  
   생성한 사용자 `raspi_user`에게 `raspi_dht11` 데이터베이스의 모든 권한을 부여하려면 다음 명령어를 입력합니다.  
   `grant all privileges on raspi_dht11.* to 'raspi_user' identified by 'kim8155';`

3. **권한 변경 사항 적용**  
   부여된 권한을 적용하기 위해 권한 캐시를 새로고침합니다.  
   `flush privileges;`

## 4. 새 사용자로 로그인 확인

<img width="70%" src="https://github.com/user-attachments/assets/11e415fa-079f-460b-a341-46f049df24a1"/> -생성한 계정으로 로그인

- 권한이 부여된 `raspi_user` 계정으로 MariaDB에 로그인합니다.  
  `sudo mysql -u raspi_user -p`

- **비밀번호**: `kim8155`를 입력합니다.

<img width="70%" src="https://github.com/user-attachments/assets/03610b64-37e8-49ff-a2bc-bf8807d0a5cd"/> show tables + select * from + (data)


## 5 Node-Red + Mysql

- 노드레드에서 mysql노드를 사용하여 데이터베이스에 온습도 값을 저장한 결과 값을 도출하였습니다.

- 도출 하기 위하여 노드레드에 새로운 함수와 데이터베이스에 새로운 테이블형식을 사용하였습니다.

**Function code**

```javascript
msg.topic = "INSERT INTO sensor_data (temperature, humidity, timestamp) VALUES (?, ?, NOW())";
msg.payload = [msg.payload.temperature, msg.payload.humidity];
return msg;
```

**sensor table**
```sql
CREATE TABLE sensor_data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    temperature FLOAT,
    humidity FLOAT,
    timestamp DATETIME
);
```

<img width="70%" src="https://github.com/user-attachments/assets/a78b3ecd-e92c-430f-a54e-d04692fb73ab"/> - 노드레드 실습
<img width="70%" src="https://github.com/user-attachments/assets/ed5e6c0f-9a68-4324-9858-2ac2129244c0"/> select * from 결과값

