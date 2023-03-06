# 17장: 생성자 함수에 의한 객체 생성

## 어떤 경우에 무조건 생성자 함수로 호출해서 동작해야 하는가?

다음과 같이 생성자 함수가 있다.

```js
function Circle(radius) {
  this.radius = radius;
  this.getDiameter = function () {
    return 2 * this.radius;
  };
}
```

new 연산자 + 생성자 함수를 호출하지 않을 경우, 일반 함수로 동작한다.

```js
const circle = Circle(5);

console.log(circle); // undefined
```

반대로, new 연산자 + 일반 함수로 호출하는 경우, 생성자 함수로 동작한다.

```js
const circle = new Circle(5);

console.log(circle); // Circle {radius: 5, getDiameter: ƒ}
```

어떤 경우에 무조건 생성자 함수로 호출해서 동작해야 하는가?

## 인스턴스 생성 과정