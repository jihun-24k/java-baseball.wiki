## 들어가며
Console에 이어 요구사항에 Randoms API를 활용하라는 요구사항이 있다.  
Random 값 추출은 `camp.nextstep.edu.missionutils.Randoms`의 `pickNumberInRange()`를 활용한다.  
따라서 Randoms에 대해서도 한번 알아봤다!

## Randoms 안 내부 메서드
- pickNumberList
- pickNumberInRange
- pickUiqueNumbersInRange
- shuffle
- validateNumbers
- validateRange
- validateCount

## ThreadLocalRandom.current()
ThreadLocalRandom는 멀티스레드 환경에서 서로 다른 인스턴스에서 난수를 생성해주기 때문에 동시성 문제에서 안전하다.  
내부의 current 정적 메서드를 통해 객체를 얻도록 되어있다.
```java
public static ThreadLocalRandom current() {
    if (UNSAFE.getInt(Thread.currentThread(), PROBE) == 0) {
        localInit();
    }
    return instance;
}
```

기본 Random 값으로 `ThreadLocalRandom`라는 것이 사용됐다.  
그냥 Random값이 아닌 `ThreadLocalRandom`를 사용하는 이유가 뭘까?라고 의문을 가지고 찾아보는데 다른 멋진분이 왜 사용하는지 정리해주신 글이 있어서 정독해봤다.  
[Random 대신 ThreadLocalRandom을 써야 하는 이유](https://velog.io/@sojukang/Random-%EB%8C%80%EC%8B%A0-ThreadLocalRandom%EC%9D%84-%EC%8D%A8%EC%95%BC-%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)

## 메서드별 역할
먼저 필요한 메서드 순으로 정리해봤다.
### validateNumbers



### pickNumberInList
리스트 내에서 숫자를 하나 랜덤으로 반환하는 메서드  


