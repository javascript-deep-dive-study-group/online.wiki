# 에러 처리

<BR/>

## 에러 처리의 필요성
 **: 에러가 발생하지 않는 코드를 작성하는 것이 이상적이지만 안타깝게도 그것은 불가능이다. p.887**

```javascript
const user1 = {
  name: 'jskim',
  age: 20,
  country: 'korea',
  skills: {
      language: 'js',
          db: 'postgresql'
      }
}

const user2 = {
  name: 'Smith',
  age: 30,
  country: 'USA',
  skills: null
}

console.log(user1.skills.db) // 'postgresql'
console.log(user2.skills.db) // Uncaught TypeError: Cannot read properties of null (reading 'db') at <anonymous>:1:14

예외 처리 방법 1) - if문 사용
if (user2.skills) {
  console.log(user2.skills.db)
}

예외 처리 방법 2) - 옵셔널 체이닝 연산자 사용
user2.skills?.db // undefiend
```

<BR/>

## 47.2 try, catch, finally 문
```javascript
console.log('[Start]');

try {
  // 실행할 코드(에러가 발생할 가능성이 있는 코드)
  foo();
} catch (err) {
  // try 코드 블록에서 에러가 발생하면 이 코드 블록의 코드가 실행된다.
  // err에는 try 코드 블록에서 발생한 Error 객체가 전달된다.
  console.error(err); // ReferenceError: foo is not defined
} finally {
  // 에러 발생과 상관없이 반드시 한 번 실행된다.
  console.log('finally');
}

// try...catch...finally 문으로 에러를 처리하면 프로그램이 강제 종료되지 않는다.
console.log('[End]');
```

<BR/>

## Error 객체
### Javascript의 7가지 에러 객체
 - Erorr: 일반적 에러 객체
 - SyntaxError: 문법 에러
 - ReferenceError: 참조 불가한 식별자 에러
 - TypeError: 데이터 타입 에러
 - RangeError: 숫자값 허용 범위 초과 에러
 - URIError: encodeURI 또는 decodeURI 함수에 부적절한 인수 전달한 경우 에러
 - EvalError: eval 함수 에러

```javascript
1 @ 1;    // SyntaxError: Invalid or unexpected token
foo();    // ReferenceError: foo is not defined
null.foo; // TypeError: Cannot read property 'foo' of null
new Array(-1); // RangeError: Invalid array length
decodeURIComponent('%'); // URIError: URI malformed
```

### SyntaxError는 try, catch 문으로 예외처리를 할 수 없다.
이유: try-catch 구문은 런타임 예외(Runtime Exception)를 처리하는 데 사용됩니다. <BR/>
이러한 예외는 코드가 실행될 때 발생하는 예외로, 예측할 수 없는 상황에서 발생합니다. <BR/>
SyntaxError는 코드 구문 자체가 잘못된 경우 발생하는 예외입니다. <BR/>
따라서 이러한 예외는 try-catch 구문으로 처리할 수 없으며, 코드를 수정하여 구문 오류를 해결해야 합니다. <BR/>

<BR/>

## 47.4 thorw


<BR/>
<BR/>
<BR/>