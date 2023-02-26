# 19장 프로토타입

# 프로토타입 쓰는 이유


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

# 프로토타입 객체
```javascript
```

```javascript
```

```javascript
```
# 프로토타입 체인

# 오버라이딩과 프로퍼티 섀도잉

# instanceof 연산자

