# 사다리 게임
## 기본 정보
* 링크 : [우아한 테크코스 페이지](https://techcourse.woowahan.com/s/1aKh56So/lt/kaS1TYkV)
* 페어 : 권민철, [김효건](https://github.com/men7627)
* 나의 브랜치 : [Git branch](https://github.com/woowacourse/java-ladder/tree/MrKwon)
* [써머(백지한)](https://github.com/jihan805)님의 피드백 : [Conversations](https://github.com/woowacourse/java-ladder/pull/5)

## Test Driven Development(TDD, 테스트 주도 개발)
> 단위테스트 만드는 연습을 먼저 하자 !
> 이론적으로 보면 별거 아닌 것 같지만 이론적으로 보면 쉬운 부분이 아니다.

### What is TDD ?
* TDD = TFD(Test First Development) + **리팩토링**
* TFD : Production Code 가 없는 상황에서 Test Code 를 먼저하는 해보고 만든다.
* TFD는 분석 기술, 리팩토링은 설계 기술

### Why TDD ?
* 디버깅 시간을 줄여줌.
* 변화 대한 두려움을 줄여줄 수 있다는 점이 좋다. - "포비"
* 동작하는 문서 역할을 한다.

### TDD Cycle
> TDD 좀 해봤다면 알 수 있는 내용. 안 외워도 자동으로 익혀질 내용들 임.
1. Test Fails - 실패한 코드를 가장 빠른 시간 내에 통과시키는게 목표
2. Test Passes(구현) - 일단 동작하면 안심되고
3. **Refactor(설계)** - 동작하는 막 짜여진 코드를 좋게 짜여짐. 가장 중요한 활동임

* TDD의 핵심은 초반 설계를 하고 기능 구현을 하면서 **설계를 자주하자**
* 설계를 *한번에 하는게 아니라* **설계를 분산**시키는 게 목표임, 기능 하나씩 하나씩 설계해간다.

★ TDD 원칙을 따르면서 설계하도록 노력해보자.

### 질문들
Q. 구현이 어렵고 테스트가 어려운 부분은 어떻게 해야 하는가?
A. 일단 지금 단계에서는 그냥 하자. 너무 어려운 부분을 하려다 보면 자존감이 떨어질 수도 있음.

Q. 테스트의 초점은 어디에 두어야 하는가?
A. 테스트의 주안점은 상태 값들 보다는 메시지를 보냈을 때 행위 자체에 대한 테스트를 하는 것.

### TDD 하는 팁
1. 구현해야 할 기능들(기능 목록)을 먼저 정리해두면 좋다.
    * 여기에 테스트 케이스들을 추가하는 것도 좋다.

### TDD 예시 로직 (레이싱 게임)
1. 먼저 테스트 코드를 작성함
```
@Test
    void 우승자_구하기() {
        List<MovedCar> cars = Arrays.asList(new MovedCar("pobi", 4), new MovedCar("crong", 3)); // 2. MovedCar 객체 추가해봄
        MovedCar winner = findWinner(cars); // 1. Car 을 재사용할 것인지, 새로운 객체를 추가해볼 것인지?
        assertThat(winner).isEquals(new MovedCar("pobi", 4)); // 3. Test 코드 완성
    }
```

* TDD를 하면 input 과 output 값을 먼저 고민하게 됨
2. 당연히 Production code 가 없으면 컴파일 에러가 날 수 밖에
3. 이제 Production code 를 만들러 간다. (Win : 알트 + 엔터, Mac : option + 엔터)
4. 막 만들어서 일단 컴파일 에러(빨간줄)를 없애버린다.
5. 테스트 코드를 돌려본다.
6. 리팩토링을 한다. (Production Code와 **Test Code** 둘 다 리팩토링한다.)
7. 무한 반복

### TDD Tip

* 접근 제어자를 최소로 개방해보고 돌리고 안되면 오픈하면 된다.
* private 메소드가 많아지는 것에 거부감을 가지지 마라.
* input 과 output 이 정해져 있는 알고리즘 문제들이 TDD 연습하기에 좋다.
* 기능 단위의 커밋 추천, 더 작은 단위로 해도 무방하다.
* given - when - then 패턴이 있는데, 테스트 코드가 길어질 때 씀, 근데 장황해질 수 있음. 모든 케이스에 대해서 하는건 추천하지 않아요. 
