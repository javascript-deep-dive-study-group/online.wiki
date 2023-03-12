# 일급 객체(first-class object) 용어 해석
 : 프로그래밍 언어에서 객체(object)의 대우방식(rank)을 나타내는 것으로 함수를 값(value)로 취급하는 것을 의미한다. <BR/>
   즉, 일급 객체는 다른 객체와 마찬가지로 모든 연산(operation)에서 동등하게 취급된다. <BR/>
   따라서 '일급 객체'는 객체가 언어에서 다루어지는 대우방식이 높은 순위에 위치하는 것을 강조하는 표현이다.
   
<BR/>

# 일급 객체(first-class object) 조건
1. 무명(익명)으로 생성할 수 있다. (즉. 런타임에 생성 가능)
2. 변수나 데이터 구조 안에 담을 수 있다.
3. 함수의 매개변수(parameter)로 전달할 수 있다.
4. 반환값(return value)으로 사용할 수 있다.

**함수 = 일급 객체 = 객체 = 값** <BR/>
즉 함수는 일급 객체이기에 값이다. (일반 객체도 당연히 일급 객체다.) <BR/>
### 즉, 함수를 값으로 사용하여 함수형 프로그래밍이 구현 가능해진다. (추상화, 모듈화 쉬워짐)

<BR/>

# 함수 객체와 일반 객체의 차이점
 : 함수 객체에는 일반 객체에는 없는 프로퍼티가 있다.
 - 데이터 프로퍼티: arguments, caller(비표준 프로퍼티), length, name, prototype
 - 접근자 프로퍼티: __proto__

### arguments, length, name,

```javascript
const func1 = function multiply(x, y) {
  console.log(arguments.length); // 5
  return x * y;
}
console.log(func1(10, 20, 30, 40, 50)); // 20
console.log(func1.length) // 2
console.log(func1.name) // multiply
```

### prototype
 : constructor 함수만이 소유하는 프로퍼티로 프로토타입 할당 시 사용하는 프로퍼티

### __proto__
 : 자신의 프로토타입으로 간접적으로 접근할 때 사용하는 접근자 프로퍼티

<BR/>

p270 <BR/>
![image](https://user-images.githubusercontent.com/63498876/224524906-aeb00e3c-0d30-4c60-bd12-a4ef485180b5.png)

