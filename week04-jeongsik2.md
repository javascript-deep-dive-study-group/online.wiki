# 용어
### 스코프 : 식별자의 유효 범위
### 렉시컬 스코프 : 함수를 어디서 정의했는지에 따라 정적으로 상위 스코프를 결정
### 전역 스코프: 코드 바깥 영역의 스코프
### 지역 스코프: 함수 내부 스코프
### 함수 레벨 스코프: 함수 내부 만을 스코프로 인정
### 블록 레벨 스코프: 블록 내부 만을 스코프로 인정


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

foo(20);
```

![image](https://user-images.githubusercontent.com/63498876/224522408-ede207f1-cc54-4034-9871-77049a5490eb.png)

