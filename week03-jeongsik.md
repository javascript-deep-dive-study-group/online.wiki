# ECMAScript
**: Ecma International이 ECMA-262 기술 규격에 따라 정의하고 있는 표준화된 스크립트 프로그래밍 언어. (포함하는 언어: 자바스크립트, 액션스크립트, J스크립트 등)**

<BR/>
### 역사
1. 1996.03 넷스케이프에서 넷스케이프 네비게이터 2.0 출시 (비표준 자바스크립트 지원)
2. 1996.08 MS에서 J 스크립트(자바스크립트와 적당히 호환)가 포함된 인터넷 익스플로러 3.0 출시
3. 넷스케이프에서 Ecma 인터네셔널에 자바스크립트 기술 규격 요청
4. 1997.06 ECMA-262 초판 채택

<img width="685" alt="image" src="https://user-images.githubusercontent.com/63498876/222948571-cbf65dd4-ec3f-448e-84cf-07f652f885f8.png">
<BR/><BR/>

# ES5(2009) vs ES6(2015)
 - 템플릿 리터럴 (백틱 사용)
 - non-constructor (화살표 함수, 메서드)
 - this 동작
 - 변수선언 (let, const)
 - 모듈 (import, export)
 - 클래스

<BR/><BR/>
# 26.1 함수의 구분 

 - ES5: 모든 함수 = constructor 함수 => 프로토타입 객체 생성
 - ES6: 기능 별로 함수 구분
   - 일반 함수(ES6 이전)
   - 메서드(ES6 이후)
   - 화살표 함수(ES6 이후)

![image](https://user-images.githubusercontent.com/63498876/222956044-ecd66631-0bf5-44b8-804f-a34f50e24265.png)

![image](https://user-images.githubusercontent.com/63498876/222950181-2f53fe6b-3926-4e5d-8d60-fa47fbf9c00c.png)

<BR/><BR/>
# 26.2 메서드
일반적으로 메서드는 객체의 프로퍼티에서 사용된 함수를 의미하는 용어로 사용된다.<BR/>
하지만 **자바스크립트에서는 메서드 축약 표현으로 정의된 함수만을 의미**한다.

```javascript
const obj = {
  x: 1,
  // 메서드
  foo() { return this.x; },

  // 일반 함수
  bar: function() { return this.x; }
};

// 함수 호출(callable)
console.log(obj.foo()); // 1
console.log(obj.bar()); // 1

// 생성자 함수(constructor) 판별
new obj.foo(); // -> TypeError: obj.foo is not a constructor
new obj.bar(); // -> bar {}

// prototype 유무
obj.foo.hasOwnProperty('prototype'); // -> false
obj.bar.hasOwnProperty('prototype'); // -> true
```

`\\[[HomeObject]]`
\\[[HomeObject]]
`//[[HomeObject]]`
//[[HomeObject]]

`\[[HomeObject]]`
\[[HomeObject]]
`/[[HomeObject]]`
/[[HomeObject]]

<BR/>
## 메서드의 super 참조
ES6 메서드는 자신을 바인딩한 객체를 가리키는 내부 슬롯 `\\[[HomeObject]]`를 갖는다. 이를 통해 super 참조를 한다.
 - super 호출: 수퍼클래스의 construcutor 호출
 - super 참조: 서브클래스 메서드 내에서 super 참조시 수퍼클래스의 메서드 호출
super 호출, 참조


```javascript
const base = {
  name: 'Lee',
  sayHi() {
    return `Hi! ${this.name}`;
  }
};

const derived = {
  __proto__: base,

  // ES6 메서드다. ([[HomeObject]]를 갖는다)
  // sayHi의 [[HomeObject]]는 sayHi가 바인딩된 객체인 derived를 가리키고
  // super는 sayHi의 [[HomeObject]]의 프로토타입인 base를 가리킨다.
  sayHi() {
    return `${super.sayHi()}. how are you doing?`;
  }
};

console.log(derived.sayHi()); // Hi! Lee. how are you doing?
```

```javascript
const derived = {
  __proto__: base,
  // sayHi는 ES6 메서드가 아니다.
  // 따라서 sayHi는 [[HomeObject]]를 갖지 않으므로 super 키워드를 사용할 수 없다.
  sayHi: function () {
    // SyntaxError: 'super' keyword unexpected here
    return `${super.sayHi()}. how are you doing?`;
  }
};
```

# 26.3 화살표 함수
 - 축약 표현 (가독성)
 - 가볍다 (non-constructor, prototype 없음 등)
 - 함수 중 유일하게 this 바인딩 없음 (상위스코프의 this 사용)

```javascript
// ES5
[1, 2, 3].map(function (v) {
  return v * 2;
});

// ES6 화살표 함수
[1, 2, 3].map(v => v * 2); // [ 2, 4, 6 ]

// ES6 화살표 함수 (생략 안한 버전)
[1, 2, 3].map((v) => {
    return v * 2
});
```


## 일반 함수 vs 화살표 함수
```javascript
// 1. 생성자 함수 없음
const Foo = () => {};
new Foo(); // TypeError: Foo is not a constructor

// 2. prototype 프로퍼티 없음
const Foo = () => {};
Foo.hasOwnProperty('prototype'); // -> false

// 3. 화살표함수는 함수 자체의 this, arguments, super, new.target 바인딩을 갖지 않음
-> 화살표 함수가 아닌 상위 스코프의 this, arguments, super, new.target 바인딩 참조함
```

## this

### 일반 함수인 콜백 함수

```javascript
class Prefixer {
  constructor(prefix) {
    this.prefix = prefix;
  }

  add(arr) {
    // add 메서드는 인수로 전달된 배열 arr을 순회하며 배열의 모든 요소에 prefix를 추가한다.
    // ①
    return arr.map(function (item) {
      return this.prefix + item; // ②
      // -> TypeError: Cannot read property 'prefix' of undefined
    });
  }
}

const prefixer = new Prefixer('-webkit-');
console.log(prefixer.add(['transition', 'user-select']));
```

### this 사용하는 방법
## 1. 변수 사용
```javascript
add(arr) {
  const that = this;
  return arr.map(function (item) {
    return that.prefix + ' ' + item;
  });
}
```

## 2. Array.prototype.map 메서드의 두 번째 인수 활용 (두 번째 인수는 this로 사용할 객체로 전달됨)
```javascript
add(arr) {
  return arr.map(function (item) {
    return this.prefix + ' ' + item;
  }, this); // this에 바인딩된 값이 콜백 함수 내부의 this에 바인딩된다.
}
```

## 3. Function.prototype.bind 메서드 사용해서 this 바인딩
```javascript
add(arr) {
  return arr.map(function (item) {
    return this.prefix + ' ' + item;
  }.bind(this)); // this에 바인딩된 값이 콜백 함수 내부의 this에 바인딩된다.
}
```

## 4. 화살표 함수 사용
화살표 함수의 thi는 콜백함수의 상위 스코프의 this를 참조함. (lexical this)
즉 여기서는 콜백함수의 상위스코프인 add 메서드가 참조하는 this인 prefixer 인스턴스를 참조한다.
```javascript
class Prefixer {
  constructor(prefix) {
    this.prefix = prefix;
  }

  add(arr) {
    return arr.map(item => this.prefix + item);
  }
}

const prefixer = new Prefixer('-webkit-');
console.log(prefixer.add(['transition', 'user-select']));
// ['-webkit-transition', '-webkit-user-select']
```

<BR/><BR/>
# 26.4 Rest 파라미터
 - 가변 인자 함수 사용시 사용
 - 인자를 배열로 쉽게 활용 (ES5에서는 arguments를 유사 배열객체를 배열로 변환하는 번거로움 있었음)

## 사용 예시
```javascript
function foo(...rest) {
  // 매개변수 rest는 인수들의 목록을 배열로 전달받는 Rest 파라미터다.
  console.log(rest); // [ 1, 2, 3, 4, 5 ]
}

foo(1, 2, 3, 4, 5);
```

function bar(param1, param2, ...rest) {
  console.log(param1); // 1
  console.log(param2); // 2
  console.log(rest);   // [ 3, 4, 5 ]
}

bar(1, 2, 3, 4, 5);
```

## 유의할 점
```javascript
function foo(...rest, param1, param2) { }

foo(1, 2, 3, 4, 5);
// SyntaxError: Rest parameter must be last formal parameter
```

# 26-52

```javascript
function foo(...rest1, ...rest2) { }

foo(1, 2, 3, 4, 5);
// SyntaxError: Rest parameter must be last formal parameter
```
<BR/><BR/>
# 26.5 매개변수 기본값
 - 방어코드를 위해 사용
```javascript
function sum(x = 0, y = 0) {
  return x + y;
}

console.log(sum(1, 2)); // 3
console.log(sum(1));    // 1
```