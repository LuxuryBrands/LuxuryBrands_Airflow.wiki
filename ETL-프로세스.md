### 배경
- 수집단에서 분당 생성되는 데이터 형태(s3)  
`/raw/model_yyyy-mm-dd/model_yyyy-mm-dd_HH:mm:ss.sss.json`

### 과정
- 1시간 마다 1시간내 수집된 데이터를 가져와 가공처리 한다
1. /raw/model_yyyy-mm-dd 경로의 파일을 /stage/model_yyyy-mm-dd_HH 로 이동한다
2. 폴더의 파일을 Spark Dataframe으로 읽어 가공 및 품질체크를 수행항다
3. 품질체크 통과시 /stage/model_yyyy-mm-dd_HH.avro 경로로 avro 파일을 생성한다
4. S3ToRedshiftOperator를 통해 S3 avro 파일을 Redshift로 적재한다

> __Avro 파일 타입 선택 이유__  
> parquet는 열순서와 갯수에 민감하다  
> 개발시 1개의 df 결과가 2개의 테이블에 적재되다 보니 열갯수의 차이가 발생했다  
> 따라서 Redshift에서 열 자동매핑을 지원하는 Avro를 사용하게 되었다