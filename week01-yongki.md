# 11장: 원시 값과 객체의 비교

## 공유에 의한 전달(pass by sharing)

A변수에는 변수값인 객체의 프로퍼티를 변경하고,

B변수에는 새로운 객체를 재할당합니다.

```js
var A = { state: "unchanged" };
var B = { state: "unchanged" };

A.state = "changed";
B = { state: "changed" };

console.log(A.state); // +++ 1.
console.log(B.state); // +++ 2.
```

```js
changed // +++ 1.
unchanged // +++ 2.
```

만약 JS가 값에 의한 전달(pass by value)이라면 1번이 갱신되지 않아야합니다.

만약 JS가 참조에 의한 전달(pass by reference)이라면 2번이 갱신되야 합니다.

위 예제를 통해 JS는 공유에 의한 전달(pass by sharing)라고 할 수 있습니다.

공유에 의한 전달은 

    변수에 값을 담지 않고, 값을 담고 있는 메모리 주소를 담습니다.

<hr/>

## 참고문헌

> [_pass by sharing 참고 블로그 바로가기_](http://milooy.github.io/TIL/JavaScript/call-by-sharing.html#%E1%84%80%E1%85%A7%E1%86%AF%E1%84%85%E1%85%A9%E1%86%AB)
