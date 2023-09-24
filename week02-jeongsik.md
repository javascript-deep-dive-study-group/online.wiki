# 19장 프로토타입


## 프로토타입 쓰는 이유
 - 객체지향 프로그래밍 (상속, 클래스 등 활용)
 - 메모리 절약

<BR/>
원의 넓이를 구하는 아래 3가지 방법을 비교해보자.
<BR/><BR/>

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
        return 3.14 * this.radius ** 2;
    };
}
// 메서드 수정 불가(함수 재정의 필요)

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
    return 3.14 * this.radius ** 2;
};

// 인스턴스 생성
const circle1 = new Circle(5);
const circle2 = new Circle(10);

console.log(circle1.getArea()); // 78.53981633974483
console.log(circle2.getArea()); // 314.1592653589793

```

 - **자바스크립트는 프로토타입을 기반으로 상속을 구현한다.**

 - 생성자 함수만 사용 시<BR/>
![image](https://user-images.githubusercontent.com/63498876/221401921-68b7206c-548a-49c2-9d22-5d8296207d40.png)

 - 프로토타입 객체 활용 시<BR/>
![image](https://user-images.githubusercontent.com/63498876/221401864-0be8438a-222d-41dc-9227-b4a41b195d0f.png)

<BR/>

# 19.3 프로토타입 객체


```javascript
// 생성자 함수
function Person(name) {
    this.name = name;
}

const me = new Person("Lee");

console.log(me.__proto__ === Person.prototype); // true
console.log(me.__proto__ === Object.getPrototypeOf(me)); // true
console.log(Object.getPrototypeOf(me) === Person.prototype); // true
console.log(me.constructor === Person); // true
```

<BR/>

![image](https://user-images.githubusercontent.com/63498876/221407643-27260363-81cc-4db2-9f86-82781f6fca84.png)

<BR/>

window 객체의 상위 클래스 (심심해서 재미로..)
```javascript
window.__proto__.__proto__.__proto__.__proto__;
// {constructor: ƒ, **defineGetter**: ƒ, **defineSetter**: ƒ, hasOwnProperty: ƒ, **lookupGetter**: ƒ, …}
```

<BR/>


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


<BR/>

# 19.7 프로토타입 체인
 - 상속과 프로퍼티 검색을 위한 메커니즘


<BR/>

# 19.8 오버라이딩과 프로퍼티 섀도잉
 - 오버라이딩: 상위 클래스가 가지고 있는 메서드를 하위 클래스가 재정의하여 사용하는 방식
 - 프로퍼티 섀도잉: 오버라이딩(상속 관계)에 의해 상위 클래스의 프로퍼티가 가려지는 현상
 - 오버로딩: 함수 이름은 동일하지만 매개변수의 타입 또는 개수에 따라 다른 메서드를 구현 (자바스크립트 지원 x)

```javascript
const Person = (function () {
    // 생성자 함수
    function Person(name) {
        this.name = name;
    }

    // 프로토타입 메서드
    Person.prototype.sayHello = function () {
        console.log(`Hi! My name is ${this.name}`);
    };

    // 생성자 함수를 반환
    return Person;
})();

const me = new Person("Lee");

// 인스턴스 메서드
me.sayHello = function () {
    console.log(`Hey! My name is ${this.name}`);
};

// 인스턴스 메서드가 호출된다. 프로토타입 메서드는 인스턴스 메서드에 의해 가려진다.
me.sayHello(); // Hey! My name is Lee
```

![image](https://user-images.githubusercontent.com/63498876/221403637-9b85889c-3e67-44d0-ae6c-18d916ed7d10.png)

<BR/>

# 19.9 프로토타입의 교체
```javascript
const Person = (function () {
    function Person(name) {
        this.name = name;
    }

    // ① 생성자 함수의 prototype 프로퍼티를 통해 프로토타입을 교체
    Person.prototype = {
        sayHello() {
            console.log(`Hi! My name is ${this.name}`);
        },
    };

    return Person;
})();

const me = new Person("Lee");


```
![image](https://user-images.githubusercontent.com/63498876/221403798-a2c799da-f5e1-4004-8693-20ae88fc7b12.png)

-> 프로토타입 교체를 통해 객체 간의 상속 관계를 동적으로 변경하는 것은 꽤나 번거롭다.
따라서 프로토타입은 직접 교체하지 않는 것이 좋다.

<BR/>

# 19.10 instanceof 연산자
### **객체 instanceof 생성자 함수**
-> "생성자 함수" prototype에 바인딩된 객체 === "객체" 프로토타입 체인의 객체들 중 하나
<BR/>

```javascript
function Circle(radius) {
    this.radius = radius;
}
const c1 = new Circle(3)

console.log(c1 instanceof Circle) // true
console.log(c1.__proto__ instanceof Circle) // false
console.log(c1 instanceof Object) // true
console.log(c1.__proto__ instanceof Object) // true
console.log(c1.__proto__ instanceof c1.__proto__.__proto__.constructor) // true
```

<BR/>

# 19.11 직접 상속
## 19.11.1 Object.create에 의한 직접 상속
### Object.create 장점 <BR/>
 - new 연산자 없이 객체 생성 가능
 - 프로토타입을 지정하면서 객체 생성
 - 객체 리터럴에 의해 생성된 객체도 상속받을 수 있음

### Object.create vs 생성자 함수 <BR/>
 - Object.create(): 상속 관계를 만들기 위해 사용되는 경우가 많음
 - 생성자 함수: 객체를 생성하면서 프로퍼티를 초기화하는 용도로 사용됨


```javascript
const myProto = { x: 10 };
const obj = Object.create(myProto);

console.log(obj.x); // 10
console.log(Object.getPrototypeOf(obj) === myProto); // true
```

생성자 함수를 써서 위 코드와 같이 상속관계를 만든다면 훨씬 복잡해진다.

```javascript
function MyProto(number) {
  this.x = number
}
const myProto = new MyProto(10)
Object.setPrototypeOf(obj, myProto)

console.log(obj.x); // 10
console.log(Object.getPrototypeOf(obj) === myProto); // true
```
![image](https://user-images.githubusercontent.com/63498876/221405251-a2f55461-99cb-4591-99b3-4273f5e11dbe.png)


## 19.11.2 객체 리터럴 내부에서 __proto__에 의한 직접 상속

```javascript
const myProto = { x: 10 };

const obj = {
    y: 20,
    __proto__: myProto,
};

console.log(obj.x, obj.y); // 10 20
console.log(Object.getPrototypeOf(obj) === myProto); // true
```

<BR/>

# 19.12 정적 프로퍼티/메서드
 : 정적 프로퍼티/메서드는 생성자 함수가 생성한 인스턴스로 참조/호출 할 수 없다. <BR/>
**만약 인스턴스에서 정적 프로퍼티/메서드를 사용하려면 프로토타입 객체에 프로퍼티/메서드를 생성해야한다.**

```javascript
// 생성자 함수
function Person(name) {
    this.name = name;
}

// 프로토타입 메서드
Person.prototype.sayHello = function () {
    console.log(`Hi! My name is ${this.name}`);
};

// 정적 프로퍼티
Person.staticProp = "static prop";

// 정적 메서드
Person.staticMethod = function () {
    console.log("staticMethod");
};

const me = new Person("Lee");

// 생성자 함수에 추가한 정적 프로퍼티/메서드는 생성자 함수로 참조/호출한다.
Person.staticMethod(); // staticMethod

// 정적 프로퍼티/메서드는 생성자 함수가 생성한 인스턴스로 참조/호출할 수 없다.
// 인스턴스로 참조/호출할 수 있는 프로퍼티/메서드는 프로토타입 체인 상에 존재해야 한다.
me.staticMethod(); // TypeError: me.staticMethod is not a function
```
![image](https://user-images.githubusercontent.com/63498876/221405612-7173fbac-a172-458f-8fd2-5200f8059e22.png)


