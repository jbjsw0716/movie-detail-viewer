# 영화 상세 정보 조회

영화 공공데이터를 MySQL에 저장하고, Java 콘솔에서 영화 상세 정보를 조회·관리하는 실습입니다. JSON 파싱과 JDBC 연결을 익히고, 여러 테이블에 나눠 저장한 정보를 SQL JOIN으로 조회하는 데 초점을 뒀습니다.

| 구분 | 내용 |
| --- | --- |
| 교육기관 | 한국정보교육원 |
| 유형 | 개인 실습 |
| 기간 | 2024.01.22 ~ 2024.01.31 |
| 기술 | Java 17, JDBC, MySQL, JSON.simple, Eclipse |

## 구현 내용

- 영화진흥위원회(KOBIS)의 영화 상세 JSON 응답을 파싱해 MySQL에 저장합니다.
- 영화, 감독, 장르, 제작 국가, 관람 등급, 제작사 정보를 테이블로 나눠 관리합니다.
- 콘솔에서 영화 전체 목록을 조회하거나 제목·장르·제작 국가·감독·영화 번호로 상세 정보를 찾을 수 있습니다.

## 코드 살펴보기

- 영화 전체·조건별 조회와 JOIN 쿼리 — [UserSelect.java](src/com/keduit/SangWook/UserSelect.java)
- 영화 데이터 조회·등록·삭제와 JSON 파싱 — [MovieTable.java](src/com/keduit/SangWook/MovieTable.java)

로컬 실행에는 Java 17, MySQL 스키마 및 접속 설정, JSON.simple과 MySQL Connector/J가 필요합니다. Eclipse에서 가져올 때 라이브러리 경로를 로컬 환경에 맞추고, 영화 상세 조회는 `UserSelect`의 `main`에서 시작합니다. 공공데이터를 새로 가져오려면 발급받은 KOBIS API 키가 필요합니다.
