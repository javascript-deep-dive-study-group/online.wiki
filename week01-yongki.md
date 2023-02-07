# 11 원시 값과 객체의 비교

## 공유에 의한 전달(pass by sharing)

```js
var origin = { state: "unchanged" };
var copied = { state: "unchanged" };

origin.state = "changed";
copied = { state: "changed" };

console.log(origin.state); // +++ 1.
console.log(copied.state); // +++ 2.
```

<!-- <details> -->
<summary><i>정답 확인하기</i></summary>

```js
changed // +++ 1.
unchanged // +++ 2.
```

- 만약 JS가 값에 의한 전달(pass by value)은 1번이 갱신되지 않아야한다.
- 만약 JS가 참조에 의한 전달(pass by reference)은 2번이 갱신되야 한다.
</details>

JS의 변수에는 값을 담고 있지 않고, 값을 담고 있는 메모리 주소를 담고 있다.

origin을 copied에 할당하면 origin의 참조값을 복사되어 전달된다.
origin, copied 두 개의 식별자가 하나의 객체를 공유한다.


<hr/>

## 참고문헌

> [_pass by sharing 참고 블로그 바로가기_](http://milooy.github.io/TIL/JavaScript/call-by-sharing.html#%E1%84%80%E1%85%A7%E1%86%AF%E1%84%85%E1%85%A9%E1%86%AB)
