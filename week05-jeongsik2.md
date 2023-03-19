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

**SyntaxError는 try, catch 문으로 예외처리를 할 수 없다.** <BR/>
이유: try-catch 구문은 런타임 예외(Runtime Exception)를 처리하는 데 사용됩니다. <BR/>
이러한 예외는 코드가 실행될 때 발생하는 예외로, 예측할 수 없는 상황에서 발생합니다. <BR/>
SyntaxError는 코드 구문 자체가 잘못된 경우 발생하는 예외입니다. <BR/>
따라서 이러한 예외는 try-catch 구문으로 처리할 수 없으며, 코드를 수정하여 구문 오류를 해결해야 합니다. <BR/>

<BR/>

## 47.4 throw문
```javascript
// 에러 객체 생성
const err = new Error('i am error object')
```

<BR/>

```javascript
try {
  // 에러 객체를 생성했을 뿐 에러가 발생한건 아니다.
  new Error('something wrong');
} catch (error) { // catch문 실행 안됨
  console.log(error); 
}
```

<BR/>

```javascript
try {
  // 에러 객체를 던지면 catch 코드 블록이 실행되기 시작한다.
  throw new Error('something wrong');
} catch (error) { // catch문 실행 됨
  console.log(error);
}
```

<BR/>

```javascript
const add = (x,y) => {
    if (typeof x !== 'number') throw new TypeError('x must be a number!')

    return x + y
}

add(1,2) // 3
add('1',2) //Uncaught TypeError: x must be a number!
            at add (<anonymous>:2:38)
            at <anonymous>:1:1
try {
    add('1',2)
} catch {
    console.log('catch문 시작')
    console.error(err)
    console.log('catch문 끝')
}
// catch문 시작
// Error: i am error object  // TypeError가 아니라 Error로 표기됨 (예외처리된 에러라서)
    at <anonymous>:1:13
// catch문 끝
```

<BR/>

## 47.5 에러의 전파
```javascript
const foo = () => {
  throw Error('foo에서 발생한 에러'); // ④
};

const bar = () => {
  foo(); // ③
};

const baz = () => {
  bar(); // ②
};

try {
  baz(); // ①
} catch (err) {
  console.error(err);
}
```


![image](https://user-images.githubusercontent.com/63498876/226170943-d58806cf-74d3-4691-8f76-b2e027603677.png)


```javascript
const f1 = () => {
  try {
    console.log('f1 try 1')
    throw Error('f1에서 발생한 에러');
    console.log('f1 try 2')
  } catch(err) {
    console.log('f1 catch 1')
    throw(err)
    console.log('f1 catch 2')
  }
};

const f1 = () => {
  try {
    console.log('f1 try 1')
    throw Error('f1에서 발생한 에러');
    console.log('f1 try 2')
  } catch(err) {
    console.log('f1 catch 1')
    throw(err)
    console.log('f1 catch 2')
  }
};

const f2 = () => {
  f1(); // ③
};

const f3 = () => {
  f2(); // ②
};

const f3 = () => {
  f2(); // ②
};

try {
  baz(); // ①
} catch (err) {
  console.error(err);
}
```

<BR/>
 - 투수: 에러 발생 또는 throw문
 - 포수: catch문

-> 에러 또는 throw문이 발생하면 상위 함수 방향으로 가까운 catch문에서 잡는다. (catch문이 없으면 에러로 강제 종료된다.)
즉. 투수가 공을 던지면 가장 가까이 있는 포수가 공을 잡는다. (포수가 없으면 공놀이가 강제 종료된다.)

```javascript
const f1 = () => {
  try {
    throw Error('f1에서 발생한 에러');
    console.log('f1 try')
  } catch(err) {
    console.log('f1 catch 1')
    throw(err)
    console.log('f1 catch 2')
  } finally {
    console.log('f1 finally')
  }
};
const f2 = () => {
  try {
    f1()
    console.log('f2 try')
  } catch(err) {
    console.log('f2 catch 1')
    console.error(err)
    console.log('f2 catch 2')
  } finally {
    console.log('f2 finally')
  }
};
const f3 = () => {
  try {
    f2()
    console.log('f3 try')
  } catch(err) {
    console.log('f3 catch 1')
    throw(err)
    console.log('f3 catch 2')
  } finally {
    console.log('f3 finally 2')
  }
};

try {
  f3();
} catch (err) {
  console.error(err);
}
```
