### TODO

> Loosely Coupled, Tightly cohesion

서로 연관된 행위는 한데 모아두고, 그렇지 않은 것들은 완전히 분리한다. 

* `CrawlingService`: 데이터를 크롤링하는 service
* `RecommendationTrainingService`: 추천 모형을 학습하는 service
* `RecommendationInferenceService`: 추천 모형을 배포하는 service
* `FrontendService`: Client가 접근하여, 원하는 추천을 받는 service

### 원칙



* 기능 별 분리 : 
* 환경 구성의 자동화 : Kubernetes나 `docker-compose`을 이용하고, CI/CD 툴을 적극적으로 도입을 검토하자.
* 환경 설정과 로직의 분리 : `.env` 파일과 `docker-compose.yml`을 분리하자

### Reference

* [기업 통합 패턴(Enterprise Integration Patterns) 강의](https://www.slideshare.net/barunmo/20141021-40528971)
* [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
* [umermansoor/microservices](https://github.com/umermansoor/microservices)
* [vmudigal/microservices-sample](https://github.com/vmudigal/microservices-sample)