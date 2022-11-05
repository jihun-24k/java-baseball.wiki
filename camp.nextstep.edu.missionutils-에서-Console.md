## 들어가며
camp.nextstep.edu.missionutils에서 제공하는 Console의 `readline()`을 활용해라는 요구사항이 있었다.  
왜 기존 자바에 존재하는 `nextLine()`을 사용하지 말고 따로 만든 메서드를 사용하는지 궁금해서 Console 내부에 대해 살펴봤다.

## Console 안 내부 메서드
- readLine
- getInstance
- isClosed

## 메서드별 역할
### readLine()

`getInstance`로 Scanner 객체를 가져와 nextLine()으로 문자열을 한줄씩 받고 받은 문자열을 반환해준다.

### getInstance()

Scanner 객체가 없거나 `isClosed`이면 Scanner 객체를 새로 만들어 반환하고 아니면 기존 객체를 반환해준다.

### isClosed

Scanner 필드값에 접근해 값이 존재하는지 판단해 반환해준다.

```java
// "sourceClosed" 이름으로 정의된 변수를 Field 타입으로 반환해준다. 
// "sourceClosed"는 Scanner 클래스에서 해당 자원이 종료되었는지 저장된 boolean 변수
final Field sourceClosedField = Scanner.class.getDeclaredField("sourceClosed");
// 접근제어를 변경, sourceClosed를 private이기 때문 그냥은 접근이 불가능하다.
sourceClosedField.setAccessible(true);
// sourceClosed의 boolean 값을 반환
return sourceClosedField.getBoolean(scanner);
```

## 정리
아직까진 이러한 API를 활용하는 이유를 잘 못찾았다.  
하지만 안의 메서드를 나눈 모습이 깔끔해서 왜 극한으로 메서드를 나누는 요구사항을 줬는지 이해가 갔다.  
또한 찾아보면서 Field, 자바 리플렉션에 대한 내용을 알아가는 과정이었다.

## 참고
- [camp.nextstep.edu.missionutils.Console
](https://github.com/woowacourse-projects/mission-utils/blob/main/src/main/java/camp/nextstep/edu/missionutils/Console.java)
- [자바 리플렉션](https://www.baeldung.com/java-reflection)
