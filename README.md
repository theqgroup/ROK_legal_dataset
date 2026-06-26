# ROK_legal_dataset

대한민국 법령 데이터셋 (ROK Legal Dataset) 저장소입니다.

## MySQL Dump Files

[MySQL dump files](https://github.com/theqgroup/ROK_legal_dataset/tree/main/MySQL%20dump%20files) 디렉토리에는 대한민국 법령 정보를 관계형 데이터베이스(RDB) 구조로 마이그레이션할 수 있는 MySQL 덤프 파일들이 포함되어 있습니다. 각 테이블의 설명은 다음과 같습니다.

### 테이블 정의 및 설명

![MySQL ERD](asset/img/lawtemporaldb%20erd.png)

| 테이블명 | 덤프 파일 | 설명 |
| :--- | :--- | :--- |
| **law** | lawtemporaldb_law.sql | 각 법령의 국회법률정보시스템 내 ID(national_id)를 저장하는 테이블. |
| **law_metadata** | lawtemporaldb_law_metadata.sql | 각 법령(law_id)의 제목(title)과 법령구분(category)를 저장하는 테이블. |
| **law_version** | lawtemporaldb_law_version.sql | 각 법령(law_id)의 개정이력에 따른 정보를 저장하는 테이블. 국회법률정보시스템에서 부여한 버전 번호(version_no), 공포번호(declare_num), 공포일자(declare_date), 시행일자(enforce_date), 법률폐지일자(abolish_date), 유효기간(valid_from, valid_to) 등의 메타데이터 포함. |
| **section** | lawtemporaldb_section.sql | 각 법령의 편/장/절/관(part/chapter/section/subsection) 정보와 그 소제목(section_name)을 저장한 테이블. |
| **article** | lawtemporaldb_article.sql | 각 법령에 포함된 조항번호(national_id)들을 저장한 테이블. |
| **article_version** | lawtemporaldb_article_version.sql | 각 법령 내 조항(article_id)의 개정이력(law_version_id)에 따른 정보를 저장하는 테이블. 섹션 구분(section_id)와 조항 제목(article_name) 포함. |
| **content** | lawtemporaldb_content.sql | 각 조(article_version_id)의 세부적인 항/호/목(paragraph, sub_paragraph, item) 번호와 그 내용(content_text_id). |
| **content_text** | lawtemporaldb_content_text.sql | 각 조항의 내용(content). |
| **citation** | lawtemporaldb_citation.sql | 법령 간 인용 정보(citation)를 저장하는 테이블. |
| **law_snapshot_1949** | lawtemporaldb_law_snapshot_1949.sql | 1949년 기준 법령 스냅샷 정보를 포함하는 테이블. |

### MySQL 덤프 파일 임포트 가이드

MySQL CLI(터미널) 환경에서 `.sql` 파일을 데이터베이스에 넣는 방법입니다. (MySQL Workbench, DBeaver 등 GUI 툴의 SQL 편집기를 이용하셔도 무방합니다.)

1. **데이터베이스 생성:**
   덤프 데이터를 가져올 데이터베이스(예: `lawtemporaldb`)를 생성합니다. 한글이 깨지지 않도록 `utf8mb4` 인코딩을 설정합니다.
   ```sql
   CREATE DATABASE lawtemporaldb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. **덤프 파일 임포트:**
   터미널에서 `MySQL dump files` 디렉토리로 이동한 뒤 각 테이블의 `.sql` 파일을 아래 명령어로 실행하여 데이터를 임포트합니다.
   *(데이터 용량이 큰 일부 파일은 수 초에서 수 분 정도 소요될 수 있습니다.)*
   ```bash
   cd "MySQL dump files"
   mysql -u [사용자명] -p lawtemporaldb < [파일명].sql
   ```
   *(예시: `mysql -u root -p lawtemporaldb < lawtemporaldb_law.sql`)*

   > [!TIP]
   > 테이블 간 외래 키(Foreign Key) 참조 관계 때문에 임포트 시 에러가 날 수 있습니다. 기본적으로 제공된 SQL 덤프 파일 시작부에는 외래 키 체크를 일시 해제하는 `SET FOREIGN_KEY_CHECKS = 0;` 구문이 포함되어 있으나, 수동으로 순서를 정해 임포트할 경우 아래의 순서대로 진행하는 것을 권장합니다:
   > 1. `law`, `law_metadata`, `section`
   > 2. `law_version`, `article`
   > 3. `article_version`
   > 4. `content_text`
   > 5. `content`, `citation`

---

## Neo4j Dump Files

[Neo4j dump files](https://github.com/theqgroup/ROK_legal_dataset/tree/main/Neo4j%20dump%20files) 디렉토리에는 그래프 데이터베이스 형식의 법령 데이터 덤프 파일이 포함되어 있습니다.

* **연도별 스냅샷 파일 (`snapshot{N}.dump`):**
  확장자가 `.dump`로 끝나는 파일들로, 파일명 뒤에 붙은 숫자 인덱스 `N`은 연도를 나타냅니다.
  * 인덱스 `0`은 **1948년**에 해당합니다.
  * 인덱스 `75`는 **2023년**에 해당합니다.
  * 임의의 인덱스 `N`에 대응하는 연도는 **`1948 + N`년**입니다 (예: `snapshot0.dump` = 1948년, `snapshot75.dump` = 2023년).

### Neo4j 덤프 파일 임포트 가이드

Neo4j Graph Database에 덤프 파일(`neo4j` 포맷)을 로드하는 방법입니다.

1. **Neo4j DBMS 서비스 중지:**
   데이터베이스를 새로 로드하기 위해 먼저 실행 중인 Neo4j 서비스를 정지합니다.
   ```bash
   # Neo4j 설치 환경에 맞게 명령어 실행
   neo4j stop
   ```

2. **덤프 파일 로드:**
   `neo4j-admin` CLI 도구를 사용하여 다운로드한 덤프 파일을 대상 데이터베이스 이름으로 로드합니다.
   ```bash
   neo4j-admin database load --from-path=<덤프 파일이 위치한 디렉토리 경로> <데이터베이스 이름>
   ```
   *(예시: `neo4j-admin database load --from-path=/path/to/dumps neo4j`)*

3. **Neo4j DBMS 서비스 시작 및 확인:**
   서비스를 다시 구동한 뒤 Neo4j Browser 등을 통해 데이터가 정상적으로 들어왔는지 확인합니다.
   ```bash
   neo4j start
   ```