# 41장: 타이머

## 호출 스케줄링

함수를 명시적으로 호출하면 함수가 즉시 실행합니다.

함수를 일정 시간이 경과된 이후에 호출되도록 함수 호출을 예약하려면 타이머 함수를 사용합니다. 이를 호출 스케줄링이라 합니다.

타이머 함수는 빌트인 객체가 아니며, 호스트 객체입니다.

> 빌트인 객체는
> ```
> ECMAScript 사양으로 정의된 객체를 의미합니다.
> cf. Object, Function, Array, String 등
> ```
> 호스트 객체는
> ```
> ECMAScript 사양으로 정의되지 않은 객체이며, 런타임 환경에서 추가로 제공하는 객체를 의미합니다.
> cf. 브라우저 환경: Web API(XMLHttpRequest 객체 등), 노드 환경: 호스트 API(Erros 객체 등)
> ```


## 타이머 함수의 활용

### A. 디바운스

![image](https://user-images.githubusercontent.com/53007747/224746890-0aee9b30-e1f8-4331-9c5a-b9cb35abb5bf.png)

디바운스는

```
설정한 시간(delay)보다 이벤트가 짧은 간격으로 연속해서 발생하면, 
이전 이벤트에 의한 타이머를 취소하고 새로운 타이머를 재설정함으로써 이벤트 핸들러를 호출하지 않다가

설정한 시간(delay) 동안 이벤트가 더 이상 발생하지 않으면,
이벤트 핸들러가 한 번만 호출합니다.
```

주된 사용처는 다음과 같습니다.

- resize 이벤트 처리
- input 요소에 입력된 값으로 ajax 요청하는 입력 필드 자동완성 UI 구현
- 버튼 중복 클릭 방지 처리

### B. 스로틀

![image](https://user-images.githubusercontent.com/53007747/224747002-24e9bfd2-0511-4b15-9863-d23cbde4fa41.png)

스로틀은

```
설정한 시간(delay)보다 이벤트가 짧은 간격으로 연속해서 발생하면,
설정한 시간(delay)동안 아무것도 하지 않다가
설정한 시간(delay)이 경과했을 때 이벤트 핸들러를 호출하고 새로운 타이머를 재설정합니다.
```

주된 사용처는 다음과 같습니다.

- scroll 이벤트 처리
- 무한 스크롤 UI 구현

### C. 성능 최적화

다음과 같이 오랜 시간이 걸리는 계산 작업으로 인해 다른 작업이 수행되지 못할 때,

<center>
<img src="https://user-images.githubusercontent.com/53007747/226168988-ae3af3b0-eedd-4f7f-820e-52136a6cbc90.png" width="50%"/>
</center>

```js
function startCPUHeavyTaskWithoutOptimization() {
  let result = 0;

  for (let i = 0; i < 30_0000_0000; i += 1) {
    result += 1
  }

  return result;
}
```

타이머 함수를 통해, 계산 작업이 실행되는 동안 다른 작업을 병행할 수 있습니다.

<center>
<img src="https://user-images.githubusercontent.com/53007747/226169055-37c54a2b-e773-46bb-a704-24ccab953609.png" width="50%"/>
</center>

```js
function startCPUHeavyTaskWithOptimization() {
  let result = 0;

  for (let i = 0; i < 3; i += 1) {
    setTimeout(() => {
      for (let j = 0; j < 10_0000_0000; j += 1) {
        result += 1
      }
    })
  }

  return result;
}
```

## 참고 문헌

> [_setTimeout으로 코드 성능 최적화하기 (자바스크립트 고급문법)_](https://www.youtube.com/watch?v=BhlX-NcIrDU&t=274s)