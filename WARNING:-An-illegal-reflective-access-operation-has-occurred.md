## 들어가며
테스트를 실행할땐 들어나지 못한 문제가 프로그램을 실행하자 이런 경고문이 떴다.

## 에러 상황
<img width="1474" alt="스크린샷 2022-11-08 오전 9 38 39" src="https://user-images.githubusercontent.com/55697125/200445582-bec13e66-9bcd-4abe-81e3-9d0b4530bf3d.png">


## 원인 분석
JDK 11 버전이라 일어나는 경고문이라고 하는데 아직 완벽한 해결책인지는 잘모르겠다.  
VM options으로 `--illegal-access=warn`을 넘겨주면 된다고 하는데 여러 해외사이트를 둘러봐도 애매모호한 것 같다.  
오류 내역은 자바 리플렉션 관련 문제인듯 싶은데 리플렉션에 관해 더 공부해봐야할 듯 싶다.

## 참고
- https://medium.com/byungkyu-ju/jdk11-an-illegal-reflective-access-operation-has-occurred-ab0093fb3c80
- https://github.com/spring-projects/spring-framework/issues/22674