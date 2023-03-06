# 17장: 생성자 함수에 의한 객체 생성

## 생성자 함수를 쓰는 이유는

```
프로퍼티 구조가 동일한 객체 여러 개를 간편하게 생성할 수 있기 때문이다.
```

JS는 일반 함수와 동일한 방법으로 생성자 함수를 정의하기 때문에, new 연산자를 통해 구분해서 호출한다.

다음과 같이 생성자 함수가 있다.

```js
function Circle(radius) {
  this.radius = radius;
  this.getDiameter = function () {
    return 2 * this.radius;
  };
}
```

new 연산자 + 함수를 호출하는 경우, 생성자 함수로 동작한다.

```js
const circle = new Circle(5); // 함수 객체의 [[Construct]] 내부 메서드 호출

console.log(circle); // Circle {radius: 5, getDiameter: ƒ}
```

반대로, new 연산자 + 함수를 호출하지 않을 경우, 일반 함수로 동작한다.

```js
const circle = Circle(5); // 함수 객체의 [[Call]] 내부 메서드 호출

console.log(circle); // undefined
```

## 인스턴스 생성 과정