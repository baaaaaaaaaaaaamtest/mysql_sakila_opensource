# Sakila MySQL Docker Project

MySQL에서 공식적으로 제공하는 오픈소스 **Sakila Database**를 Docker 환경에서 손쉽게 실행할 수 있도록 구성했습니다.  
`docker-compose.yml`을 통해 데이터베이스 초기화 및 실행이 자동으로 이루어집니다.

---

## 설명

이 프로젝트는 MySQL의 공식 예제 데이터베이스인 **Sakila**를 기반으로 합니다.  
Docker Compose를 이용해 MySQL 컨테이너를 빠르게 실행할 수 있으며, 초기 스키마 및 데이터가 자동으로 로드됩니다.

---

## 파일 구조


- `initdb/` : 데이터베이스 초기화 SQL 스크립트가 포함된 디렉터리입니다.  
  - `01_sakila-schema.sql` : 스키마 생성 파일  
  - `02_sakila-data.sql` : 샘플 데이터 삽입 파일  
- `docker-compose.yml` : MySQL Docker 컨테이너 설정 파일입니다.

---

## 실행 방법

Docker가 설치되어 있다면 아래 명령어 한 줄로 바로 실행 가능합니다.

> docker-compose up -d


컨테이너가 실행되면 sakila 데이터베이스가 자동으로 초기화되어 사용할 수 있습니다.

---

## 참고

- 공식 문서: [MySQL Sakila Database Structure](https://dev.mysql.com/doc/sakila/en/sakila-structure.html)
- 기본 접속 정보는 `docker-compose.yml` 내 환경 변수 섹션에서 확인 가능합니다.


