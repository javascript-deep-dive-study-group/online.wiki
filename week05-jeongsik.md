# Date 생성자 함수 & Date 객체
 - Date 생성자 함수를 사용해서 date 객체를 만들 수 있다. <BR/>
 - _Date 객체는 내부적으로 날짜와 시간을 나타내는 정수값을 갖는다. p566_  <BR/>
   -> 이건 틀린 표현아닌가? Date 객체 내부에는 타임스탬프 값이 있지 정수값은 없다.  <BR/>
      정수값은 프로토타입 메서드를 사용해서 변환해야한다.

```javascript
const dt = new Date() // Thu Mar 16 2023 22:20:11 GMT+0900 (한국 표준시) (Date 객체)
typeof dt // object

// 객체이기 때문에 프로퍼티를 추가할 수도 있다.
dt.aa = '123'
console.dir(dt)

// 정수값으로 변환
dt.getTime() // 1678970570197
```

 <BR/>

# UTC vs KST
 - UTC(협정 세계시 Coordinated Universal Time): 국제 표준시, GMT와 혼용으로 사용
 - KST(한국 표준시 Korea Standard Time): UTC에서 9시간을 더한 시간

UTC와 KST가 제대로 적용하지 않으면 괴로워진다!!


```javascript
// UTC Date 객체 생성 방법
new Date("2020-3-26 10:00:00 UTC") // Thu Mar 26 2020 19:00:00 GMT+0900 (한국 표준시)
new Date("2020-3-26 UTC") // Thu Mar 26 2020 09:00:00 GMT+0900 (한국 표준시)

```

```javascript
// KST Date 객체 생성 방법
new Date(); // -> Mon Jul 06 2020 01:03:18 GMT+0900 (대한민국 표준시)
Date(); // -> "Mon Jul 06 2020 01:10:47 GMT+0900 (대한민국 표준시)"

# milliseconds 입력
new Date(86400000); // -> Fri Jan 02 1970 09:00:00 GMT+0900 (대한민국 표준시)

# dateString 입력
new Date("May 26, 2020 10:00:00"); // -> Tue May 26 2020 10:00:00 GMT+0900 (대한민국 표준시)
new Date("2020/03/26/10:00:00"); // 위와 동일
new Date("2020-03-26/10:00:00"); // 위와 동일
new Date("2020-03-26 10:00:00"); // 위와 동일
new Date("2020-3-26 10:00:00 GMT+9"); // 위와 동일
```

 <BR/>