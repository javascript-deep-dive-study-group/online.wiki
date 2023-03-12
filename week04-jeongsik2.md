# 용어
 - 스코프 : 식별자의 유효 범위
 - 렉시컬 스코프 : 함수를 어디서 정의했는지에 따라 정적으로 상위 스코프를 결정
 - 전역 스코프: 코드 바깥 영역의 스코프
 - 지역 스코프: 함수 내부 스코프
 - 함수 레벨 스코프: 함수 내부만을 지역 스코프로 인정 (var)
 - 블록 레벨 스코프: 함수 + 모든 블록 내부를 지역 스코프로 인정 (let, const)

<BR/>

# 렉시컬 스코프 이해

```javascript
var x = 1;
const y = 2;

function foo (a) {
  var x = 3;
  const y = 4;

  function bar (b) {
    const z = 5;
    console.log(a + b + x + y + z);
  }
  bar(10); // ← 호출 직전
}

foo(20); //42
```

![image](https://user-images.githubusercontent.com/63498876/224523730-1574925e-4ce7-4605-9746-aede0be745c9.png)

<BR/>

# 블록 스코프 이해

```javascript
let x1 = 1;
let x2 = 2;
var v1 = 'hi'

if (true){
  let x1 = 10
  x2 = 20
  let x3 = 300
  var v1 = 'hello'
  var v2 = 'world'
}
console.log(x1) // 1
console.log(x2) // 20
console.log(x3) // Uncaught ReferenceError: x2 is not defined
console.log(v1) // hello
console.log(v2) // world
```

![image](https://user-images.githubusercontent.com/63498876/224523421-54e4cb8f-6864-424a-a969-74d2bdc0d3ac.png)

