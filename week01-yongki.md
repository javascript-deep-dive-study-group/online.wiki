# 11 원시 값과 객체의 비교

## 11-1 공유에 의한 전달(pass by sharing)

```js
let num = 10;
const objA = { state: "unchanged" };
const objB = { state: "unchanged" };

num = 10 * 10;
objA.state = "changed";
objB = { state: "changed" };

console.log(num); // +++ 1.
console.log(objA.state); // +++ 2.
console.log(objB.state); // +++ 3.
```

<details>
<summary>정답 확인하기</summary>

```js
10 // +++ 1.
changed // +++ 2.
unchanged // +++ 3.
```
</details>

- 값에 의한 전달(pass by value)는 

JS의 변수에는 값을 담고 있지 않고, 값을 담고 있는 메모리 주소를 담고 있다.

> [_참고 블로그 바로가기_](http://milooy.github.io/TIL/JavaScript/call-by-sharing.html#%E1%84%80%E1%85%A7%E1%86%AF%E1%84%85%E1%85%A9%E1%86%AB)

## 11-2

