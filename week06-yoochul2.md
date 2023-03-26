# 모듈

- 모듈이란 
  - 앱 구성요소로, `재사용 가능`한 코드 조각 
  - `기능을 기준`으로 파일 단위로 분리 
  - 모듈이 성립되려면, 자기들만의 `scope`를 가져야함 
  - private 말고 public 한 자산에 대해 `export`로 선택적으로 공개한다 
  - 사용자는 `import` 사용
- 자바스크립트 모듈은

  - 제대로된 모듈 시스템을 지원하지 않았다. (태생이 그렇다한다)
  - 예

    - sciprt 태그로 외부 파일을 사용할 수 있지만, 독립적인 스코프는 가지지 않는다. 
    - 즉, 여러 sciprt 로 분리해도 하나의 스크립트로 동작
  - 문제점  (아래 코드 예시 확인)

    - 전역변수 중복 문제 등 발생 야기
  - 해결하기 위해, 제안된 2가지

    - CommonJS
      - `Node.js`는 이를 사용해 파일마다 독립적 스코프를 갖는다. 
    - AMD (Asynchrnoous Module Definition)
    - 브라우저에서 모듈을 사용하기 위해 이 2가지를 구현한 모듈 로더 라이브러리를 사용해야됨
  - ES6 또한 모듈 기능을 추가하였다.

    - type에 module 사용
    - export 키워드

## 문제점

전역 변수 x 가 중복된다

```js
// foo.js
var x = 'foo';
console.log(window.x); 
// --------------------------------------------------------
// bar.js
var x = 'bar';
console.log(window.x);
```

```html
<!DOCTYPE html>
<html>
<body>
  <script src="foo.js"></script>
  <script src="bar.js"></script>
</body>
</html>
```

## 모듈 사용하기

```js
<script type="module" src="app.mjs"></script>

<!DOCTYPE html>
<html>
<body>
  <script type="module" src="foo.mjs"></script>
  <script type="module" src="bar.mjs"></script>
</body>
</html>
```

## Export 사용

```js
// lib.mjs
// 변수의 공개
export const pi = Math.PI;

// 함수의 공개
export function square(x) {
  return x * x;
}

// 클래스의 공개
export class Person {
  constructor(name) {
    this.name = name;
  }
}
// --------------------------------------------
// 한꺼번에 export도 가능 
export { pi, square, Person };
```

## Import 사용

```js
//app.mjs
// 위 lib.mjs와 한 폴더 내에 있다
import { pi, square, Person } from './lib.mjs';

console.log(pi);         // 3.141592653589793
console.log(square(10)); // 100
console.log(new Person('Lee')); // Person { name: 'Lee' }
```

```html
<body>
  <script type="module" src="app.mjs"></script>
</body>
```

## 식별자 이름 변경 가능

```js
// app.mjs
// lib.mjs 모듈이 export한 식별자 이름을 변경하여 import한다.
import { pi as PI, square as sq, Person as P } from './lib.mjs';

console.log(PI);    // 3.141592653589793
console.log(sq(2)); // 4
console.log(new P('Kim')); // Person { name: 'Kim' }
```

모듈에서 하나의 값만 export 한다면 `default `키워드 사용 할 수 있다

default 사용시 let, var, const 키워드 사용 불가

임의의 이름으로 import 가능

```js
// lib.mjs
export default x => x * x;
// --------------------------------------------
// app.mjs
import square from './lib.mjs';

console.log(square(3)); // 9
```





























































