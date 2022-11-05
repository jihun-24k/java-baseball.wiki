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
**List가 비어있지 않은지 `isEmpty`로 확인한다.**  
만약 비어있다면 `IllegalArgumentException`을 메시지와 함께 반환한다.

---

### validateRange
**유효한 범위인지 확인한다.**  
- 시작점이 끝점보다 큰지않은지
- 끝점이 Integer의 최댓값과 같진 않은지
- 전체 범위(끝점 - 시작점)가 Integer의 최댓값보다 크거나 같진 않은지  
만약 그렇다면 `IllegalArgumentException`을 메시지와 함께 반환한다.

---

### validateCount
**뽑고 싶은 갯수 범위가 유효한지 확인한다.**
- count가 0개 이하이진 않은지
- count가 범위보다 크진 않은지  
만약 그렇다면 `IllegalArgumentException`을 메시지와 함께 반환한다.

---

### shuffle
**java Collections의 suffle을 이용해 List를 섞는다.**

---

### pickNumberInList
**리스트 내에서 숫자 하나를 랜덤으로 반환하는 메서드**  
List<Integer>를 매개변수로 받아 `validateNumbers`로 리스트가 유효한지 검사한 뒤  
유효하다면 `pickNumberInRange`로 랜덤값을 받아와 get() 메서드로 리스트 안 임의의 값을 반환한다.

---

### pickNumberInRange
**범위 내에 숫자 하나를 랜덤으로 반환하는 메서드, `pickNumberInList`에 쓰인다.** 
시작 범위와 끝 범위를 매개변수로 받아와 `validateRange`로 두 인자가 유효한지 검사한 뒤  
유효하다면 시작점부터 끝점 범위까지 중 임의의 숫자를 반환한다.

---

### pickUniqueNumbersInRange
**범위 내에서 원하는 갯수만큼 숫자를 랜덤으로 반환하는 메서드**  
시작 범위, 끝 범위, 원하는 갯수를 매개변수로 받아와 `validateRange`, `validateCount`로 유효한지 검사한 뒤  
유효하다면 ArrayList를 생성한 후, 범위 내에 숫자를 넣고 `suffle`로 섞은 뒤 원하는 갯수만큼 추출해서 List로 반환한다.


## 정리
최대한 if문을 사용하지 않고 각각의 유효성을 나눠 메서드로 정리한 부분을 배울 수 있었다..! 정말 극한의 메서드 쪼개기였다.  
이렇게 나누고 에러 메시지에 어떤 내용인지 담아서 예외를 발생시켜줘 나중에 처리하기 더 편할 듯 싶었다.  
shuffle은 기존 Collections에 있던 메서드와 다른 점이 타입을 List로 제한하는 느낌인데 왜 따로 구현이 됐는지 잘 모르겠는 점이다.

## 참고
- [camp.nextstep.edu.missionutils.Randoms](https://github.com/woowacourse-projects/mission-utils/blob/main/src/main/java/camp/nextstep/edu/missionutils/Randoms.java)
- [Random 대신 ThreadLocalRandom을 써야 하는 이유](https://velog.io/@sojukang/Random-%EB%8C%80%EC%8B%A0-ThreadLocalRandom%EC%9D%84-%EC%8D%A8%EC%95%BC-%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)