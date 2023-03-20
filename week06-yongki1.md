# 42장 비동기 프로그래밍

<img src="https://user-images.githubusercontent.com/53007747/226264611-706dcf20-3b9e-4683-9dc4-aca8178fe680.png" width="250px"/>

그림은 브라우저에서 동작하는 구성요소입니다.

브라우저는 멀티 스레드로 동작합니다.

브라우저의 내장된 자바스크립트 엔진은 싱글 스레드로 동작합니다.

싱글 스레드에는 하나의 스택(Call Stack)과 하나의 힙이 존재합니다.

> 힙은 구조화되지 않은 메모리 공간으로 객체가 저장됩니다.
>
> 자바스크립트의 모든 값은 객체로 힙에 저장됩니다.

Call Stack은

```
코드 평가 과정을 통해 생성된 실행 컨택스트를 할당합니다.
```

Web APIs는

```
비동기 처리를 담당합니다.
```

Callback Queue는

```
비동기 처리가 끝난 후 실행되어야 할 콜백 함수가 차례로 할당됩니다.
```

이벤트 루프는

```
Callback Queue에 할당된 함수를 순서에 맞춰 Call Stack에 할당합니다.
```

발표자료를 통해 동작을 이해해보겠습니다.

> [_발표자료 확인하러 가기_](https://slides.com/yongki150/deep-dive-week06)

## 참고 문헌

> [_[이벤트 루프(1/2)] JS로 개발하는데 내부 동작을 모르면 곤란합니다 | 코드 실행 과정_](https://www.youtube.com/watch?v=QFHyPInNhbo)