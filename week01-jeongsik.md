# 12.1 함수란
![image](https://user-images.githubusercontent.com/63498876/219741349-8ab225d8-8a02-4d59-ae4f-df723490229c.png)
- 객체
- 재료를 투입받아 제품을 생산하는 기계

# 12.2 함수를 사용하는 이유
- 코드 재사용
- 코드 가독성
- 유지보수 편의성
- 코드 신뢰성

# 12.3 함수 리터럴
👈p51 리터럴: 문자 또는 약속된 기호를 사용해 값을 생성하는 표기법(notation)<BR />
즉, 함수 리터럴은 함수를 작성하는 표기 방법이다.<BR/>
함수 리터럴도 평가되어 값을 생성하며, 이 값은 객체다. **즉 함수는 객체다.**<BR />


# 12.4 함수 정의
```javascript
// 1. 함수 선언문 (named)
function add(x,y) {
  return x+y
}

// 2. 함수 표현식 (anonymous or named)
// case1)
let add1 = function (x,y) {
  return x+y
}

// case2)
let add2 = function add(x,y) {
  return x+y
}

// 3. 화살표 함수 (anonymous)
// case1)
let add1 = (x,y) => x+y

// case2)
let add2 = (x,y) => {
  return x+y
}

// 4. Function 생성자 함수 (anonymous)
let add = new Function('x', 'y', 'return x+y')


## 12.4.1 함수 선언문
## 12.4.2 함수 표현식
## 12.4.3 함수 생성 시점과 함수 호이스팅
## 12.4.4 함수 Function 생성자 함수
## 12.4.5 함수 화살표 함수

# 12.5 함수 호출
## 12.5.1 매개변수와 인수
## 12.5.2 인수 확인
## 12.5.3 매개변수의 최대 개수
## 12.5.4 반환문

# 12.6 참조에 의한 전달과 외부 상태의 변경

# 12.7 다양한 함수의 형태
## 12.7.1 즉시 실행 함수
## 12.7.2 재귀 함수
## 12.7.3 중첩 함수
## 12.7.4 콜백 함수
## 12.7.5 순수 함수와 비순수 함수