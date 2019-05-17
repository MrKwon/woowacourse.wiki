# Feedback
## 기본 정보
[[2주차] 사다리 게임 Intro](https://github.com/MrKwon/woowacourse/wiki/%5B2%EC%A3%BC%EC%B0%A8%5D-%EC%82%AC%EB%8B%A4%EB%A6%AC-%EA%B2%8C%EC%9E%84-Intro) 참고

## 피드백
1. TDD 를 하다보면 새로운 설계가 나올 수 있다.

## QnA
Q. 객체화를 너무 시키다 보니 getter 를 남발하게 되는 것 같아요. 어떻게 해야하나요?<br>
A. 최대한 안쓰도록 의식하고 구현하면 해결 가능. 객체에 메시지를 보내면 안쓰는 방향이 가능함.<br>
<br>
Q. getter 는 조회에만 쓰면 되나요?<br>
A. ㅇㅇ 맞아요.<br>
객체를 분리(DTO)하면 getter 를 안 쓰고 할 수도 있긴합니다.<br>
DTO 에서는 setter, getter 를 써도 됩니다. 다만 핵심 비즈니스 로직을 구현하는 domain 에서는 setter, getter 를 쓰지 말라는 의미입니다 !<br>
getter 안 쓰려고 시간 너무 보내는 것 보다 어쩔 방법이 떠오르지 않을 때는 그냥 getter 를 쓰세요.<br>
<br>
Q. VO는 뭔가요?<br>
A. Value Object. 초기화가 되면 상태를 절대 변경할 수 없는 객체들을 말한다.<br>
DTO(Data Transfer Object)는 상태 변화가 가능하다.<br>
<br>
Q. Domain 객체의 인스턴스 변수와 해당 객체의 DTO의 인스턴스 변수는 항상 같아야 하나요?<br>
A. 다를 가능성이 많을 수 있다. 잘 설계된 경우 오히려 똑같은 경우가 없을 수 있다.<br>
