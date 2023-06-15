### ElaticSearch 서버에 데이터 전송 테스트

- SpringBoot 서버를 구동하면 아래와 같이 데이터가 정상적으로 저장됨을 볼 수 있음.

{"article":{"aliases":{},"mappings":{"properties":{"articleDateTime":{"type":"keyword"},"id":{"type":"keyword"},"keyword":{"type":"text","analyzer":"korean"},"title":{"type":"text","analyzer":"korean"}}},"settings":{"index":{"routing":{"allocation":{"include":{"_tier_preference":"data_content"}}},"number_of_shards":"1","provided_name":"article","creation_date":"1680924100820","analysis":{"analyzer":{"korean":{"type":"nori"}}},"number_of_replicas":"1","uuid":"zAyhgz9ZQ2u3JhURnC63Rw","version":{"created":"7150299"}}}}}

![image](https://github.com/tjdwns4537/StockTotalService/assets/63576379/1510c31c-7efb-4b1f-bdf8-860452808280)