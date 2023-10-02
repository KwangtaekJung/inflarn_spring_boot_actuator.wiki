# [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)

## 섹션 0. 실습 프로젝트 생성 및 강의 개요
3강 ∙ 19분
- 프로젝트 생성
- 공식 가이드 페이지, 의존성 라이브러리
- [강의 자료](https://www.inflearn.com/course/spring-boot-actuator-%ED%8C%8C%ED%97%A4%EC%B9%98%EA%B8%B0/unit/162656)
  - https://semtul79.tistory.com/category/spring%20boot/actuator%20in%20spring%20boot

## 섹션 1. actuator 기본 설정과 다양한 endpoint
4강 ∙ 2시간 14분
-endpoints 설정
- custom endpoint 생성
- health endpoint
- info endpoint
  - build 
    - default: true
    - build-info.properties 파일 필요
  - env
    - `info.` 로 시작하는 환경 변수만 노출됨.
  - git
    - default: true
    - git.properties 파일 필요함.
  - java
  - os

## 섹션 2. metrics endpoint
8강 ∙ 2시간 28분
- metrics endpoint 개요
  - Custom Metric: MeterBinder + Gauge
- Counter
  - Counter.builder() 사용
  - FunctionCounter.builder() 사용
  - @Counted 사용
- metrics tags #1
- metrics tags #2
- Gauge
  - Counter api에는 increment 메서드만 제공됨.
- Timer #1
- Timer #2
- Metrics 정리

## 섹션 3. spring boot admin 연동
2강 ∙ 23분
- spring boot admin 연동
19 : 49
- spring boot admin 연동 #2
03 : 34

## 섹션 4. 마무리
1강 ∙ 2분
- 마무리
