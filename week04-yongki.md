# 17장: 생성자 함수에 의한 객체 생성

생성자 함수를 쓰는 이유는

```
프로퍼티 구조가 동일한 객체 여러 개를 간편하게 생성할 수 있기 때문입니다.
```

## new 연산자 여부

JS는 일반 함수와 동일한 방법으로 생성자 함수를 정의하기 때문에, new 연산자를 통해 구분해서 호출합니다.

다음과 같이 함수가 있습니다.

```js
function Circle(radius) {
  this.radius = radius;
  this.getDiameter = function () {
    return 2 * this.radius;
  };
}
```

new 연산자와 함께 함수를 호출하는 경우, 생성자 함수로 동작합니다.

```js
const circle = new Circle(5); // 함수 객체의 [[Construct]] 내부 메서드 호출

console.log(circle); // Circle {radius: 5, getDiameter: ƒ}
```

반대로, new 연산자 없이 함수를 호출하는 경우, 일반 함수로 동작합니다.

```js
const circle = Circle(5); // 함수 객체의 [[Call]] 내부 메서드 호출

console.log(circle); // undefined
```

new 연산자 없이 함수를 호출하면서, 생성자 함수로 동작하고 싶은 경우. 즉, new 연산자를 까먹었을 경우에는 

다음과 같이 프로토타입 연결 여부를 활용합니다.

```js
// ES6 이전
function Circle(radius) {
  if (!(this instanceof Circle)) {
    return new Circle(radius);
  }

  this.radius = radius;
  this.getDiameter = function () {
    return 2 * this.radius;
  };
}
```

의문점은 프로토타입 주제때 생성자 함수와 프로토타입은 구분 지어둔 개념으로 이해했었습니다.

```
...
```

추가로, 빌트인 객체(Object, Array 등)는 new 연산자 여부 상관 없이, 생성자 함수로 동작합니다.

단, 빌트인 객체 중 래퍼 객체(String, Number 등)는 new 연산자 여부에 따라 객체 혹은 원시값으로 동작이 달라집니다.

## 인스턴스 생성 과정
