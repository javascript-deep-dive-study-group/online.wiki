# 21장: 빌트인 객체

## 전역 객체

전역 객체란

```
런타임 이전에 JS 엔진에 의해 생성되는 특수한 객체입니다. (브라우저 환경: window 객체, 노드 환경: global 객체)
전역 객체는 생성자 함수가 없기에 개발자가 의도적으로 생성할 수 없습니다.

빌트인 객체, 호스트 객체, var 키워드로 선언한 전역 변수/전역 함수를 프로퍼티로 갖습니다.
```

빌트인 객체는

```
ECMAScript 사양으로 정의된 객체를 의미합니다.

cf. Object, Function, Array, String 등
```

호스트 객체는

```
ECMAScript 사양으로 정의되지 않은 객체이며, JS를 실행하는 환경에서 추가로 제공하는 객체를 의미합니다.

cf. 브라우저 환경: Web API(XMLHttpRequest 객체 등), 노드 환경: 호스트 API(Erros 객체 등)
```

var가 아닌 let, const 키워드로 선언한 전역 변수는 다음과 같이 별도(`선언적 환경 레코드: Declarative Environment Record`)로 관리하기 때문에, 전역 객체의 프로퍼티가 아닙니다.

![image](https://user-images.githubusercontent.com/53007747/220528834-16a53b2f-8ea7-4dff-85bd-074974fe6b07.png)

별도로 관리하는 이유를 저는 

```
var 키워드와 같이 하위 호환성을 지키면서 let, const 키워드의 개념도 사용해야하니까 별도로 관리한다고 생각했습니다.
```

chatCPT를 통해 얻은 답은 

```
```

### 암묵적 전역

다음 예시를 보겠습니다.

```js
var x = 10;

function foo() {
  y = 20;
}
foo();

console.log(x + y); // 30
```
foo 함수가 호출되면, 일어나는 현상은 다음과 같습니다.

1. JS 엔진은 y변수에 값을 할당하기 위해, 스코프 체인을 통해 선언된 변수인지 확인합니다.

2. foo 함수의 스코프와 전역 스코프 어디에도 y 변수의 선언을 찾을 수 없으므로 참조 에러가 발생해야 하지만, 
JS 엔진은 `y = 20`을 `window.y = 20`처럼 전역 객체의 프로퍼티로 동적 생성합니다.

주목할 점은 **전역 객체의 프로퍼티이지, 전역 변수가 아닙니다.**

때문에
- 변수가 아니므로 변수 호이스팅이 발생하지 않고,
- 프로퍼티이므로 delete 키워드로 전역 객체에서 지울 수 있습니다.

> 윗 설명에서 전역 변수는 전역 객체의 프로퍼티로 둔다고 하지 않았나?

```js
console.log(x); // undefined
console.log(y); // ReferenceError: y is not defined

var x = 10;

function foo() {
  y = 20;
}
foo();
```

## 원시값과 래퍼 객체

원시값(`string`, `number`, `boolean`)을 객체처럼 사용(`프로퍼티 접근`, `메서드 호출`)하면, JS 엔진이 일시적으로 원시값을 이와 연관된 객체(`String`, `Number`, `Boolean`)로 변환해 줍니다.

이후 다시 원시값으로 되돌립니다.

이와 같은 자동변환 때문에, 래퍼 객체의 생성자 함수를 new 연산자와 함께 호출하여 인스턴스를 생성할 필요가 없습니다.

<hr/>

## 참고문헌

> [_FE 인터뷰 준비 - 자바스크립트(1) - 전역 객체란 무엇인가요?_](https://velog.io/@shyuuuuni/FE-%EC%9D%B8%ED%84%B0%EB%B7%B0-%EC%A4%80%EB%B9%84-%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B81#%EC%A0%84%EC%97%AD-%EA%B0%9D%EC%B2%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)