# 42장 비동기 프로그래밍

<img src="https://user-images.githubusercontent.com/53007747/226264611-706dcf20-3b9e-4683-9dc4-aca8178fe680.png" width="250px"/>

Call Stack은

```
함수 코드 평가를 통해
실행될 함수 코드의 한 줄 단위로 할당됩니다.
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

> [_발표자료 확인하러 가기_](https://slides.com/yongki150/deep-dive-week06)

## 참고 문헌

> [_[이벤트 루프(1/2)] JS로 개발하는데 내부 동작을 모르면 곤란합니다 | 코드 실행 과정_](https://www.youtube.com/watch?v=QFHyPInNhbo)