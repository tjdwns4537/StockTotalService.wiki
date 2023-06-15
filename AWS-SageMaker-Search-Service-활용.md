#### AWS Sagemaker 환경
- sagemaker studio 에서 파이썬 코드로 구현
- GPU 에서 동작하는 Hugging face Model 과 파이썬 3.7 이상에서 동작하는 eland 라이브러리를 위해 pytourch 1.13 + python 3.9 환경 세팅


#### AWS SageMaker 와 연동할 수 있는 엘라스틱 서치 서비스인 AWS Search Servcie
- 권한 문제를 해결하기 위해 엘라스틱 서치 서비스도 AWS 로 구성


#### 문제 발생과 해결방안
- GPU 를 사용해야 하는데, AWS 프리티어 기준 사용할 수 있는 인스턴스는 CPU 로 제한된다.
  그래서 서비스의 할당량을 늘리려면 유료로 결제해야하는데, 이에 대한 위험 부담이 크다.
- 실제 GPU 사용을 위해 유료로 전환해서 사용해 본 결과, 한달 예상 비용 20만원이 초과됨을 확인
- 그 이유는 SageMaker 와 AWS Search Service 를 함께 사용해야 하기 때문에 많은 비용이 소모됨

### 다시 해결
- 로컬 개발에서 Hugging face 연동을 주피터로 시도