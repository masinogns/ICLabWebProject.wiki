##오리엔테이션
- 데이터베이스란?
- 데이터베이스와 MYSQL

#### 데이터베이스란?

데이터베이스 예 ) 엑셀 데이터 베이스의 특징은 구조화된 데이터 여러가지 정보들이 있으나 산발적으로 구조화되지 않은 데이터들이 있다. 엑셀에 정리되어 있는 정보들은 구조화된 데이터이다. 예 ) 곡 명 : 시간 : 아티스트 : 앨범 데이터 정렬을 할 수 있다. 
정보의 성격을 빠르고 정확하게 알 수 있다. 체계적으로 분류하고 관리할 수 있다.
열에는 같은 종류의 데이터들, 행(row)에는 데이터 셋(하나의 데이터 그룹)들이 있다.
query 문
Table : favorite는 엑셀처럼 어떤 구조화된 데이터들이 들어있다.
select * from favorite;
select는 favorite가 가지고있는 모든 데이터 정보들을 가지고온다.

select artist, length from favorite LIMIT 2;
LIMIT 2개의 아티스트와 길이에 대한 정보를 가지고 온다.

select artist, length from favorite ORDER BY length;
ORDER BY 길이에 내용으로 정렬이 된다.

INSERT INTO favorite VALUES('title', 'artist', 'length', 'album')
테이블에 어떤 데이터를 추가를 하겠다는 뜻.


#### 데이터베이스와 MYSQL

데이터베이스 : 데이터를 구조화하고 구조화된 데이터를 쉽게 관리할 수 있다.
데이터베이스 한 마디 정의 : 데이터의 저장소

데이터베이스 종류
관계형 데이터베이스 : mysql, oracle, mssql --> sql을 공유하고있다.
어떠한 특징때문에 관계형 데이터베이스라고 하는지 나중에 알아볼 수 잇다.
nosql : mongodb --> 빅데이터

데이터를 제어하기 위한 문법 : SQL문

데이터베이스 서버안에는 여러 개의 데이터베이스, 데이터베이스 안에는 여러 개의 테이블들
테이블에는 실질적으로 데이터가 저장되는 곳이다. == 파일
데이터베이스는 테이블들을 서로 연관되어 있는 것들끼리 묶어서 관리의 편의성을 높인다. == 폴더, 디렉토리
행 : 서로 연관되어있는 데이터 셋
열 : 데이터들의 성격에 대한 구분 ( 제목에는 제목만, 아티스트는 아티스트만 )
한 칸, 한 칸들을 필드라고 한다. 그 필드는 행과 열을 통해서 필드를 알 수 있다.

#### 윈도우에 설치

APMSETUP 다운로드 후 설치 
apache : 웹 서버, php : 웹 서버와 Mysql을 이어주는 미들웨어 언어, Mysql : 관계형 데이터 베이스
이 수업은 APM에서 M에 초점을 맞춰서 진행한다.
웹 서버가 다운로드되면, 웹 서비스를 제공해 줄 수 있게된다.



#### 클라이언트

- 클라이언트
- Mysql monitor : opensource, 무료, 필수
- Mysql query browser : ms-excel
- phpmyadmin : 웹환경에서 DB 서버(mysql서버)를 제어할 수 있다.
- navicat

##### mysql monitor

- mysql monitor
  - mysql서버의 번들로 제공하는 기본 프로그램
  - 명령어 기반이다.
  - cmd -> mysql -uroot -p 하면 mysql monitor 실행
- 사용법
  - mysql -u아이디 -p 비밀번호
  - mysql -h호스트주소 -p포트번호 -u아이디 -p빌민번호
- 데이터베이스 생성
  - CREATE DATABASE music CHARACTER SET utf8 COLLATE utf8_general_ci;
- 데이터베이스 선택
  - use music;


- 테이블 생성
  - CREATE TABLE `favorite_music` (
  `title` varchar(255) NOT NULL,
  `musician` varchar(20) NOT NULL,
  `duration` varchar(20) NOT NULL,
  `album` varchar(30) NOT NULL
) ENGINE=innodb;
- 테이블에 데이터 추가
  - insert into tableName ('~~~~~') : 테이블에 데이터를 추가하는 작업
  - insert into favorite_music (`title`,`musician`, `duration`, `album`) values('Chasing Pavements', '아델', '3:30', 19);
  - 1 row affected : 하나의 행 데이터가 추가됨을 알린다.
- 입력된 데이터 조회
  - select * from favorite_music;
- 종료
  - mysql> exit;


#### 데이터 관리 - SQL
- sql
  - structued Query Language. 데이터베이스에서 데이터를 저장하거나 얻기 위해서 사용하는 표준화된 언어.
  - 자료 : mysql sheat sheet

##### Database 관련

- 생성
  - CREATE DATABASE `데이터베이스명` CHARACTER SET utf8 COLLATE utf8_general_ci;
- 삭제
  - DROP DATABASE `데이터베이스명`;
- 열람
  - SHOW DATABASES;
- 선택
  - USE `데이터베이스명` == cd /directory

##### Table 관련

- Table : 데이터가 실질적으로 저장되는 저장소 == 파일 <--> 디렉토리 == 데이터베이스
- schema : 테이블에 적재될 데이터의 구조와 형식을 정의 하는 것
    - (저장될 것인지 미리 사전에 정의를 해놓아야 하고 정의에 따라 데이터를 적재를 한다.)
    - 예) 컬럼의 제목을 정한다. field에 들어갈 형식들도 정한다. 숫자인지 스트링인지 날짜인지 ...

- 테이블 생성
  - CREATE TABLE table_name (
    칼럼명1 data_type,
    칼럼명2 data_type
)
  -  CREATE TABLE `student` (
    `id`  tinyint NOT NULL ,
    `name`  char(4) NOT NULL ,
    `sex`  enum('남자','여자') NOT NULL ,
    `address`  varchar(50) NOT NULL ,
    `birthday`  datetime NOT NULL ,
    PRIMARY KEY (`id`)
);
  - NULL은 값이 없을수도 있음을 알수있게 해주는 것.

- 테이블 리스트
  - SHOW tables;
- 테이블의 구조 == 스키마 열람, description의 약자
  - DESC '테이블명'
- 테이블 제거
  - DROP TABLE '테이블명'

- 테이블 삽입
  - INSERT INTO table_name VALUES (value1, value2, value3,...)
  - INSERT INTO table_name (column1, column2, column3,...) VALUES (value1, value2, value3,...)
  - 컬럼별로 지정해서 각 값을 넣어줄 수 있다. 위와 아래의 차이점.

- 테이블 변경
  - UPDATE 테이블명 SET 컬럼1=컬럼1의 값, 컬럼2=컬럼2의 값 WHERE 대상이 될 컬럼명=컬럼의 값
  - update `student` set name = 'kihoon', address = 'jeju' where id = 10
  - id가 10인 데이터 셋의 이름을 kihoon으로 바꾸고 address를 jeju로 바꿔라. 업데이트해라.

- 테이블 삭제 
  - DELETE, 행 단위로 데이터를 삭제
    - DELETE FROM 테이블명 [WHERE 삭제하려는 칼럼 명=값]
    - delete from student where id = 2
    - id가 2인 데이터 셋을 삭제해라.
    - delete from student;를 하면 테이블이 삭제된다. == truncate
  - TRUNCATE, 테이블의 전체 데이터를 삭제
    - TRUNCATE 테이블명
  - DROP TABLE, 테이블을 삭제한다.
    - DROP TABLE 테이블명;

- 테이블에서 데이터 조회
  - SELECT 칼럼명1, 칼럼명2 
    [FROM 테이블명 ] 
    [GROUP BY 칼럼명] 
    [ORDER BY 칼럼명 [ASC | DESC]] 
    [LIMIT offset, 조회 할 행의 수]
    - select * from student; * : 모든 컬럼의 데이터를 다 조회하겠다. from : 대상 테이블 지정
    - select name, birthday from student; select뒤에 컬럼명은 그 컬럼에 대한 데이터만 조회한다.
    - select * from student where id=3; where : 대상이 되는 행을 지정해 줄 수 있다. id가 3인 행에 대한 조회
    - select * from student where sex='남자' AND address='서울';
    - select * from student where sex='여자' OR address='서울';
    - select * from student limit 1; limit : 조회한 결과를 몇개 가져올 것인지 지정할 수 있다.
    - where문이나 limit를 잘 혼합하여 사용하여야 한다.
    - select * from student limit offset,lowcount; offset: 데이터 거리, lowcount : offset을 기준으로 몇개의 행을 가져올지
    - select * from student where sex='남자' AND limit 2; where과 limit을 and를 이용하여 함께 사용할 수 있다.

  - 그룹핑 : GROUP BY, 특정 칼럼을 기준으로 데이터를 그룹핑함
    - SELECT * FROM 테이블명 GROUP BY 그룹핑 할 기준 칼럼명
    - select sex from student group by sex; 복잡한 데이터에서 어떠한 성이 있는지를 알 수 있다.
  - 정렬 : ORDER, 지정된 칼럼을 기준으로 행을 정렬
    - SELECT * FROM 테이블명 ORDER BY 정렬의 기준으로 사용할 열 [DESC | ASC]
    - desc : 최신 데이터가 먼저, asc : 오래된 데이터가 먼저이다.
    - select * from student order by id desc
  - 인덱스 : INDEX, 색인, 조회할 때 원하는 행을 빠르게 찾을 수 있게 준비해둔 데이터
    - 인덱스의 종류
      - primary: 중복되지 않는 유일한 키
      - normal : 중복을 허용하는 인덱스
      - unique : 중복을 허용하지 않는 유일한 키
      - foreign : 다른 테이블과의 관계성을 부여하는 키
      - full text : 자연어 검색, myisam에서만 지원

  - JOIN : 여러 개의 테이블 사용하기
    - 데이터의 규모가 커지면서 하나의 테이블로 정보를 수용하기가 어려워지면 테이블을 분활하고 테이블 간의 관계성을 부여한다.
    - 테이블간의 관계성에 따라서 복수의 테이블을 결합, 하나의 테이블인 것처럼 결과를 출력
    - 테이블을 분할하고 관계성을 부여하여 여러개의 테이블이지만 마치 하나의 테이블인것처럼 부여한다.
    - 종류
      - OUTTER JOIN
        - LEFT JOIN : 가장 많이 사용. ~~~ from student as s LEFT JOIN : 왼쪽에있는 테이블을 기준으로 오른쪽에 있는 데이터를 가져온다. location as l ON 결합할 때 결합 조건이다.
        - ~~~~ ON 은 결합할 때 결합 조건인데 s.location_id = l.id 일 때 l.id의 해당하는 행을 s.location_id에 해당하는 곳에 결합한다.
      - INNER JOIN