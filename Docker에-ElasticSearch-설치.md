# 설치과정

## ElasticSearch

1. docker pull docker.elastic.co/elasticsearch/elasticsearch:7.9.1
: 설치

2. docker run -d -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --name elasticsearch7 docker.elastic.co/elasticsearch/elasticsearch:7.9.1
: 실행

3. docker ps
: 실행 확인

4. docker exec -i -t elasticsearch7 cat /usr/share/elasticsearch/config/elasticsearch.yml
: 설정 확인

## Kibana

1. docker pull docker.elastic.co/kibana/kibana:7.9.1
: Kibana 설치

2. docker run -d --link elasticsearch7:elasticsearch -p 5601:5601 --name kibana7 docker.elastic.co/kibana/kibana:7.9.1
: Kibana 실행

3. docker ps
: Kibana 실행 확인

4. docker exec -i -t kibana7 cat /usr/share/kibana/config/kibana.yml
: Kibana 설정 확인

### [실행화면]
<img width="741" alt="스크린샷 2023-04-06 오후 12 42 17" src="https://user-images.githubusercontent.com/63576379/230266705-06e93a2f-17c2-460f-906b-3444e2ebd765.png">



## Cerebro

1. docker pull lmenezes/cerebro
: 설치

2. docker run -d -p 9000:9000 --link elasticsearch7:localhost --name cerebro \
-e "CEREBRO_PORT=9000" -e "ELASTICSEARCH_HOST=http://localhost:9200" lmenezes/cerebro
: 실행

### [실행화면]
<img width="931" alt="스크린샷 2023-04-06 오후 12 41 38" src="https://user-images.githubusercontent.com/63576379/230266637-d814b12f-f3be-453a-8e67-068b6a3e82ec.png">


## docker compse 실행, 중지, 제거

- docker-compose -f docker-compose.yml up -d
- docker-compose -f docker-compose.yml stop
- docker-compose -f docker-compose.yml rm 


## 각각 접속

- chrome 127.0.0.1:9200
- chrome 127.0.0.1:5601
- chrome 127.0.0.1:9000


## 로그 확인

- docker logs -f kibana
