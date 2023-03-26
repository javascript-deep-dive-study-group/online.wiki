# 스프레드 문법
 - 스프레드 문법 사용할 수 있는 대상: 이터러블 (Array, String, Map, Set 등 for...of문 순회 가능한 이터러블)
 - 스프레드 문법의 결과: **값들의 목록 (값이 아님!)** 
 - ex) 1 2 3
 
스프레드 문법 예시
```javascript
// 배열 -> 스프레드 결과
console.log(...[1, 2, 3]); // 1 2 3

// 문자열 -> 스프레드 결과
console.log(...'Hello'); // H e l l o

// Map, Set -> 스프레드 결과
console.log(...new Map([['a', '1'], ['b', '2']])); // [ 'a', '1' ] [ 'b', '2' ]
console.log(...new Set([1, 2, 3])); // 1 2 3

// 객체(이터러블x) -> 스프레드 결과
console.log(...{ a: 1, b: 2 });
// TypeError: Found non-callable @@iterator
```

<BR/>

## 함수 호출문의 인수 목록에서 사용하기
```javascript
const arr = [1,2,3]
Math.max([1,2,3]); // -> NaN
Math.max(arr); // -> NaN

// ES5
Math.max.apply(null, arr); // 3 (옛날 방식)

// ES6
Math.max(1,2,3); // 3 
Math.max(...arr); // 3
```

<BR/>

## 배열 리터럴 내부에서 사용하기

**concat**
```javascript
// ES5
var arr = [1, 2].concat([3, 4]); 
console.log(arr); // [1, 2, 3, 4]

// ES6
var arr = [...[1, 2], ...[3, 4]];
console.log(arr); // [1, 2, 3, 4]
```

<BR/>

**splice**
```javascript
const arr1 = [1, 4];
const arr2 = [2, 3];

// ES5
Array.prototype.splice.apply(arr1, [1, 0].concat(arr2)); 
console.log(arr1); // [1, 2, 3, 4]

// ES6
arr1.splice(1, 0, ...arr2); 
console.log(arr1); // [1, 2, 3, 4]

// case2)
var arr2 = [1,2,3,4,5,6,7]
var arr3 = ['a','b','c','d']

// 해석 a1의 index 1부터 2개를 제거하고 그 사이에 a2 스프레드 문법 결과를 삽입
arr2.splice(1,2,...arr3)
console.log(arr2); // [1, 'a', 'b', 'c', 'd', 4, 5, 6, 7]
```

<BR/>

**배열 복사 (깊은 복사)**
```javascript
// ES5
var origin = [1, 2];
var copy = origin.slice();

console.log(copy); // [1, 2]
console.log(copy === origin); // false


// ES6
const origin = [1, 2];
const copy = [...origin];

console.log(copy); // [1, 2]
console.log(copy === origin); // false
```

<BR/>

**이터러블을 배열로 변환**
```javascript
// ES5
function sum() {
  // 이터러블이면서 유사 배열 객체인 arguments를 배열로 변환
  var args = Array.prototype.slice.call(arguments);

  return args.reduce(function (pre, cur) {
    return pre + cur;
  }, 0);
}

console.log(sum(1, 2, 3)); // 6


// ES6
function sum() {
  // 이터러블이면서 유사 배열 객체인 arguments를 배열로 변환
  return [...arguments].reduce((pre, cur) => pre + cur, 0);
}

console.log(sum(1, 2, 3)); // 6


// 스프레드 문법 (best 방법)
// Rest 파라미터 args는 함수에 전달된 인수들의 목록을 배열로 전달받는다.
const sum = (...args) => args.reduce((pre, cur) => pre + cur, 0);

console.log(sum(1, 2, 3)); // 6
```

<BR/>

## 객체 리터럴 내부에서 사용하기
```javascript
// 스프레드 프로퍼티
// 객체 복사(얕은 복사) (참고: 객체 내 객체가 없다면 깊은 복사)
const obj = { x: 1, y: 2 };
const copy = { ...obj };
console.log(copy); // { x: 1, y: 2 }
console.log(obj === copy); // false

// 객체 병합
const merged = { x: 1, y: 2, ...{ a: 3, b: 4 } };
console.log(merged); // { x: 1, y: 2, a: 3, b: 4 }

const merged = { ...{ x: 1, y: 2 }, ...{ y: 10, z: 3 } };
console.log(merged); // { x: 1, y: 10, z: 3 }
```