## camp.nextstep.edu.missionutils.test
테스트코드 작성 -> 기능구현 -> 테스트 통과라는 TDD 사이클로 문제를 접근하고 풀고 싶어서 기존의 테스트 코드들을 들여다보게 됐다.
그런데 NsTest란 클래스에 의존하고 있는 것을 발견했고 NsTest 내부 구조를 알아야지 문제에 더 깊게 접근할 수 있다고 판단했다.
요구사항 페이지에 존재한 missionutils 깃허브를 들어가보니 test 파일에 Assertions와 NsTest가 존재해서 이번 과제에 해당되는 테스트 메서드들을 살펴봤다.  

## 🗂️ NsTest
**입출력에 관한 메서드들이 들어있는 클래스다.**  
이해한 메서드 위주로 정리했다.

### init & printOutput
`@BeforeEach`의 init 메서드와 `@AfterEach`의 printOutput 메서드는 클래스 내 각 메서드들이 실행하기 전후로 실행되는 메서드다.  
**init은 System의 out 필드에 접근해 초기화 시켜준다.**  
**printOutput은 메서드가 끝날 때마다 반환값을 출력해주는 메서드다.**

### output
**메모리(Byte 배열)를 문자열로 변환하고 `trim()`을 이용해 공백도 제거해준 값을 반환해준다.**  
기존에 우형에서 제공한 테스트 케이스에 NsTest에 의존한 이유가 test코드에 output을 사용했기 때문이다.

## 🗂️ Assertions
Assertions은 다양한 기능관련 테스트 메서드들을 담고 있는 클래스였다.

### assertSimpleTest
테스트가 1초안에 실행되는지 `assertTimeoutPreemptively`로 판단

### assertRandomNumberInRangeTest


## 참고
- [camp.nextstep.edu.missionutils.test](https://github.com/woowacourse-projects/mission-utils/tree/main/src/main/java/camp/nextstep/edu/missionutils/test)
- [System](https://docs.oracle.com/javase/7/docs/api/java/lang/System.html)
- [Executable](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Executable.html)