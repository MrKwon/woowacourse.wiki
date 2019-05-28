# 로또
## 기본 정보
* 링크 : [우아한 테크코스 페이지](https://techcourse.woowahan.com/s/1aKh56So/lt/5xrrUvly)
* 나의 브랜치 : [Git branch](https://github.com/woowacourse/java-lotto/tree/MrKwon)
* ㅇㅇㅇ님의 피드백 : [Conversations]

## 이번 미션 특징
* 혼자 진행한다.
* 6월 13일까지 진행한다.
* 총 2회의 머지가 이루어진다.
    * 로또 미션 [3단계 요구사항](https://techcourse.woowahan.com/s/1aKh56So/ls/gmGrvrAP)까지 진행한 후 PR을 한번 보낸 후 머지한 뒤, [마지막](https://techcourse.woowahan.com/s/1aKh56So/ls/PMVksJHH)까지 진행한 후 다시 한번 머지한다.
* html, css, javascript - Jason의 강의
* DB - Joon의 강의

## 람다의 발전
```
public class FigureFactory {
    private static Map<Integer, FigureCreator> creators = new HashMap<>();

    static {
        // 메서드가 하나인 인터페이스에 대하여 ★
        creators.put(2, new FigureCreator() { // 익명 클래스 (Java 7)
            @Override
            public Figure create(List<Point> points) {
                return new Line(points);
            }
        });
        creators.put(3, (List<Point> points) -> { // 익명 클래스에서 필요 없는거 생략 (Java 8, 람다)
                return new Triangle(points);
            }
        );
        creators.put(4, Rectangle::new); // 메서드 레퍼런스 (Java 8, 람다) // Rectangle::new 는 create 호출
    }

    public static Figure getFigure(List<Point> points) {
        FigureCreator figureCreator = creators.get(points.size());
        if (figureCreator == null) {
            throw new IllegalArgumentException("유효하지 않은 도형입니다.");
        }
        return figureCreator.create(points);
    }
}
```

## Enum
* **관련있는 상수값들**을 묶어서 구현한다.
* 장단점이 있는데 장점이 훨씬 많다. - 안전성
* enum 은 **인스턴스가 하나씩만 만들어지는 것을 보장**한다.

## Exception
Exception 은 두 종류가 있다.
* RuntimeException
    - 해당 시점에서 바로 처리
    - 최근 추세는 CompileTimeException 보다 Runtime을 더 많이 사용
    - 특정 상황이 아닌 경우에는 다 Runtime을 사용
* CompileTimeException
    - 상위로 올리거나 해당 시점에서 처리할 수 있음
    - 처음에 좋았으나, 더러워지는 문제점들이 생김
    - catch 이후 할 게 없어짐
    - 정말 필요할 때만 사용한다.

