# 12.1 함수란
![image](https://user-images.githubusercontent.com/63498876/219741349-8ab225d8-8a02-4d59-ae4f-df723490229c.png)
- 객체(값)
- 재료를 투입받아 제품을 생산하는 기계

# 12.2 함수를 사용하는 이유
- 코드 재사용
- 코드 가독성
- 유지보수 편의성
- 코드 신뢰성

# 12.3 함수 리터럴
👈p51 리터럴: 문자 또는 약속된 기호를 사용해 값을 생성하는 표기법(notation)<BR/>
즉, 함수 리터럴은 함수를 작성하는 표기 방법이다.<BR/>
함수 리터럴도 평가되어 값을 생성하며, 이 값은 객체다. **즉 함수는 객체다.**<BR/>

# 12.4 함수 정의
## 함수 정의 방식(12.4.1~12.4.5)
### 1. 함수 선언문 (named)
- 표현식이 아닌 문 (즉 값으로 사용되지 않음. 변수에 할당 안됨)
- 변수 호이스팅, 함수 호이스팅

```javascript
console.log(add) // f add(x,y)...
console.log(add(2,3)) // 5
function add(x,y) {
  return x+y
}
```

### 2. 함수 표현식 (anonymous or named)
- 표현식인 문(값)
- 값이기 때문에 변수에 할당하거나 피연산자 사용 가능
- 함수 리터럴 표현식 (함수 리터럴로 생성한 함수 객체를 변수에 할당해서 정의한 방식)
- 변수 호이스팅
- 함수 호이스팅 안됨. 그렇기 때문에 함수 선언문보다 함수 표현식 사용 권장

```javascript
// case1)
console.log(add1) // ReferenceError: add1 is not defined (변수 호이스팅은 적용됐음. 변수 선언은 됐으나 초기화가 되지 않은 TDZ 상태이기 떄문에 에러 발생)
console.log(add1(1,2)) // ReferenceError: add1 is not defined
let add1 = function (x,y) {
  return x+y
}

// case2)
console.log(add2) // ReferenceError: add2 is not defined
console.log(add2(1,2)) // ReferenceError: add2 is not defined
let add2 = function add(x,y) {
  return x+y
}

// case3)
console.log(add3) // undefiend (변수 호이스팅 적용)
console.log(add3(1,2)) // TypeError: add is not a function
var add3 = function (x,y) {
  return x+y
}
```

### 3. 화살표 함수 (anonymous)
- 표기 방법, 내부 동작 간략화
- this 바인딩 다름
- prototype 프로퍼티 없음
- argument 객체 생성 안함

```javascript
// case1)
let add1 = (x,y) => x+y

// case2)
let add2 = (x,y) => {
  return x+y
}
```

### 4. Function 생성자 함수 (anonymous)
- 일반적인 방식 아님
- 클로저를 생성하지 않음
```javascript
let add = new Function('x', 'y', 'return x+y')
```

# 12.5 함수 호출
## 12.5.1~12.5.3 매개변수와 인수
- 용어정리
![image](https://user-images.githubusercontent.com/63498876/219761294-ba3dee3f-b1cd-4987-b4f8-b57b99c45f97.png)
- 매개변수 최대 개수(권장): 2개 이하
- 인수 확인
```javascript
function add(x,y) {
  console.log(arguments)
  console.log(typeof arguments)
  console.log(arguments[0])
  return x + y
}
console.log(add(1,2)) 
// Arguments(2) [1, 2, callee: f, ....]
// object
// 1
// 3

console.log(add(1))
// NaN

console.log(add(1,2,3,4))
// Arguments(4) [1, 2, 3, 4 callee: f, ....]
// object
// 1
// 3
```

## 12.5.4 반환문
- 함수 실행을 중단 및 몸체 빠져나감.
- return 키워드 뒤에 오는 표현식을 평가해 반환
- 함수 가장 마지막줄에 return undefiend 생략되어 있음
- 함수 몸체 내부에서만 사용 가능

# 12.6 참조에 의한 전달과 외부 상태의 변경
- 함수는 객체이기 때문에 참조값을 전달함 (ref. p151) <BR/>
  즉, 얕은 복사가 되어 전달 받은 참조값에 의해 원본 객체가 변경될 수 있음
- 원본 변경을 방지하기 위해선 깊은 복사, 순수 함수 사용 권장


# 12.7 다양한 함수의 형태
## 12.7.1 즉시 실행 함수
 - 단 한번만 호출 가능
 - 실행 컨텍스트 효율성을 위해 사용
```javascript
// 익명함수
(function () {
  var a = 3;
  var b= 5;
  return a*b;
}());

// 기명함수
(function foo () {
  var a = 3;
  var b= 5;
  return a*b;
}());

foo() // ReferenceError: foo is not defined
```
## 12.7.2 재귀 함수
```javascript
 - 함수 내부에서 동일한 함수를 부를 때 사용(내부에서 함수를 호출할 때 식별자(변수명)이 아닌 함수이름 사용)
 - 웬만하면 재귀함수보다 for, while문으로 사용하는 것이 좋음
 - 무한루프에 빠지면 스택 오버플로 에러 발생
function countdown(n) {
  for (var i =n; i>=0; i--) console.log(i);
}
```
## 12.7.3 중첩 함수(내부 함수)
 - 함수 내부에 정의된 함수
## 12.7.4 콜백 함수
 - 어떠한 조건에서 호출되어지는 함수
```javascript
// case1) 익명함수
document.getElementById('myButton').addEventListener('click', function() {
  console.log('button clicked!');
})

// case2) 기명함수
function printText() {
  console.log('button clicked!');
}
document.getElementById('myButton').addEventListener('click', printText);

```
## 12.7.5 순수 함수와 비순수 함수
### 순수 함수
 - 외부 상태에 따라 함수 결과 변하지 않음
 - 즉 매개변수가 같으면 무조건 동일한 리턴값
```javascript
function increase(n) {
  return ++n;
}
```
### 비순수 함수
 - 외부 상태에 따라 함수 결과 변경 가능함
 - 동일한 매개변수가 들어와도 결과 달라질 수 있음
```javascript
var count = 0
function increase() {
return ++count;
}
```