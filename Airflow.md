### 1. Airflow 환경 설정 규칙
- 실행 환경별로 (운영/개발) .env, (로컬) .env.local 분리하여 관리
- Airflow Connection 변수 명칭은 기본 defaut 형식 권장
  ```
  AIRFLOW_CONN_AWS_DEFAULT=aws://{accesskey}:{secretkey}@

  ```
- docker compose yaml 파일은 로컬 실행에만 사용된다

### 2. 공동 모듈
2-1. Slack   
   - `SlackAlert` : 지정된 Slack 채널로 메세지 전송하는 클래스
2-2. S3
   - `check_and_copy_files` : 특정일시의 /raw 버켓의 파일 있는지 확인한 후 /stage로 copy하는 함수
   - `upload_to_s3` : 로컬 경로의 파일 리스트(소스코드 등)를 S3 목적지 버킷으로 업로드하는 함수
2-3. Spark 
   - `get_xxx_step` : EMR 호출에 사용될 step 정보가 정의된 함수
   - `get_emr_cluster_id` : EMR 클러스터가 띄워진 경우 id정보를 가져오는 함수
