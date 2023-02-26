# 19장 프로토타입

# 프로토타입 쓰는 이유
 - 객체지향 프로그래밍 (상속, 클래스 등 활용)
 - 메모리 절약

원의 지름을 구하는 아래 3가지 방법을 비교해보자.


1. 객체 리터럴 생성 (가장 원초적인 방법)
```javascript
const circle1 = {
    radius: 5, // 반지름

    // 원의 넓이
    getArea() {
        return 3.14 * this.radius ** 2;
    },
};

const circle2 = {
    radius: 10, // 반지름

    // 원의 넓이
    getArea() {
        return 3.14 * this.radius ** 2;
    },
};

console.log(circle1.getArea()); // 78.53981633974483
console.log(circle2.getArea()); // 314.1592653589793

```


2. 생성자 함수 생성
```javascript
function Circle(radius) {
    this.radius = radius;
    this.getArea = function () {
        // Math.PI는 원주율을 나타내는 상수다.
        return Math.PI * this.radius ** 2;
    };
}

const circle1 = new Circle(5);
const circle2 = new Circle(10);

console.log(circle1.getArea()); // 78.53981633974483
console.log(circle2.getArea()); // 314.1592653589793
```

3. 프로토타입 객체 활용
```javascript
// 생성자 함수
function Circle(radius) {
    this.radius = radius;
}

// 프로토타입 객체에 메서드 생성
Circle.prototype.getArea = function () {
    return Math.PI * this.radius ** 2;
};

// 인스턴스 생성
const circle1 = new Circle(5);
const circle2 = new Circle(10);

console.log(circle1.getArea()); // 78.53981633974483
console.log(circle2.getArea()); // 314.1592653589793

```

 - **자바스크립트는 프로토타입을 기반으로 상속을 구현한다.**
![image](https://user-images.githubusercontent.com/63498876/221401921-68b7206c-548a-49c2-9d22-5d8296207d40.png)

![image](https://user-images.githubusercontent.com/63498876/221401864-0be8438a-222d-41dc-9227-b4a41b195d0f.png)

# 프로토타입 객체


```javascript
// 생성자 함수
function Person(name) {
    this.name = name;
}

const me = new Person("Lee");

console.log(me.__proto__ === Person.prototype); // true
console.log(Object.getPrototypeOf(me) === Person.prototype); // true
console.log(me.constructor === Person); // true

![image](https://user-images.githubusercontent.com/63498876/221402835-4612648a-90a6-4596-bcdf-684b4c03e2be.png)

```


# 19.6 객체 생성 방식과 프로토타입의 결정
```javascript
const obj1 = { x: 1 }

const obj2 = new Object()
obj2.x = 1

console.log(obj1.__proto__ === obj2.__proto__) // true
console.log(obj1.constructor === Object) // true
console.log(obj1.__proto__.constructor === obj2.__proto__.constructor) // true
console.log(obj1.constructor === obj2.constructor) // true

```
![image](https://user-images.githubusercontent.com/63498876/221402915-7f7458dd-a4fd-4c30-b120-09bff23a0766.png)


```javascript
const arr = [1,2,3]
console.log(arr.constructor === Array) // true
console.log(arr.__proto__.__proto__ === obj1.__proto__) // true
```
![image](https://user-images.githubusercontent.com/63498876/221403342-a6320356-74a3-4707-80d0-9f9e7f1b5817.png)


# 19.7 프로토타입 체인
 - 상속과 프로퍼티 검색을 위한 메커니즘


# 오버라이딩과 프로퍼티 섀도잉
```javascript
```


# instanceof 연산자
```javascript
```
