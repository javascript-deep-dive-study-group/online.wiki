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

// Date 객체 내부에 정수값은 없다.
메서드를 사용해서 정수값을 만들 수는 있다.
dt.getTime() // 1678970570197
```

 <BR/>

# UTC vs KST
 - UTC(협정 세계시 Coordinated Universal Time): 국제 표준시, GMT와 혼용으로 사용
 - KST(한국 표준시 Korea Standard Time): UTC에서 9시간을 더한 시간

UTC와 KST가 제대로 적용하지 않으면 괴로워진다!!!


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


# Date 메서드

### Date.now
 : 현재 시간의 정수값 생성
```javascript
const now = Date.now(); // -> 1593971539112
new Date(now); // -> Mon Jul 06 2020 02:52:19 GMT+0900 (대한민국 표준시)
```

### Date 객체 조회 메서드
```javascript
const dt = new Date('2023-03-19 21:12:30') // Sun Mar 19 2023 21:12:30 GMT+0900 (한국 표준시)
dt.getFullYear() // 2023
dt.getMonth() // 2
dt.getDate() // 19
dt.getHours() // 21
dt.getMinutes() // 12
dt.getSeconds() // 30
dt.getMilliseconds() // 0
dt.getDay() // 0 (일요일)
```

### Date 객체 -> number (milliseconds 정수값)
```javascript
dt.getTime()   // 1679227950000
Date.parse(dt) // 1679227950000
```

### Date 객체 -> string
```javascript
dt.toDateString()                                   // 'Sun Mar 19 2023'
dt.toString()                                       // 'Sun Mar 19 2023 21:12:30 GMT+0900 (한국 표준시)'
dt.toISOString()                                    // '2023-03-19T12:12:30.000Z'
today.toISOString().slice(0, 10);                   // '2023-03-19'
today.toISOString().slice(0, 10).replace(/-/g, ""); // '20230319'
dt.toLocaleString()                                 // '2023. 3. 19. 오후 9:12:30'
dt.toLocaleString('ko-KR')                          // '2023. 3. 19. 오후 9:12:30'
dt.toLocaleString('en-US')                          // '3/19/2023, 9:12:30 PM'
dt.toTimeString()                                   // '21:12:30 GMT+0900 (한국 표준시)'
new Intl.DateTimeFormat("ko").format(date);         // '2023. 3. 19.'
date.toLocaleDateString("ko")                       // '2023. 3. 19.'

```

<BR/>

# Date 계산
### 1달 전 구하기
```javascript
const dt = new Date('2023-03-19 21:12:30') // Sun Mar 19 2023 21:12:30 GMT+0900 (한국 표준시)

// 1달 전
dt.setMonth(dt.getMonth() - 1)
console.log(dt) // Sun Feb 19 2023 21:12:30 GMT+0900 (한국 표준시)

// 1달 후
dt.setMonth(dt.getMonth() + 1)
console.log(dt) // Wed Apr 19 2023 21:12:30 GMT+0900 (한국 표준시)

// 1달 전 (복사)
const dt_month_ago = new Date(dt.getTime())        
console.log(dt)  // Sun Mar 19 2023 21:12:30 GMT+0900 (한국 표준시)
dt_month_ago.setMonth(dt_month_ago.getMonth() - 1) 
console.log(dt)  // Sun Feb 19 2023 21:12:30 GMT+0900 (한국 표준시)
```

<BR/>

# INTL
 : Intl 객체는 각 언어에 맞는 문자비교, 숫자, 시간, 날짜비교를 제공하는, ECMAScript 국제화 API를 위한 네임스페이스입니다. <BR/>
  나라별로 다른 포맷팅을 설정하는데 유용합니다. (다양한 국가출신의 유저에게 서비스를 제공할 때 사용하면 유용할 것으로 기대됩니다.)

https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Intl


```javascript
new Intl.DateTimeFormat("ko", { dateStyle: 'full' }).format(new Date())
// '2023년 3월 17일 금요일'
new Intl.DateTimeFormat("ko", { dateStyle: 'long' }).format(new Date())
// '2023년 3월 17일'
new Intl.DateTimeFormat("ko", { dateStyle: 'medium' }).format(new Date())
// '2023. 3. 17.'
new Intl.DateTimeFormat("ko", { dateStyle: 'short' }).format(new Date())
'23. 3. 17.'

new Intl.DateTimeFormat("ko", { timeStyle: 'full' }).format(new Date())
// '오전 12시 34분 48초 한국 표준시'
new Intl.DateTimeFormat("ko", { timeStyle: 'long' }).format(new Date())
// '오전 12시 34분 52초 GMT+9'
new Intl.DateTimeFormat("ko", { timeStyle: 'medium' }).format(new Date())
// '오전 12:34:55'
new Intl.DateTimeFormat("ko", { timeStyle: 'short' }).format(new Date())
// '오전 12:34'
```


```javascript
const formatter = new Intl.RelativeTimeFormat("ko", {
    numeric: "auto",
});
formatter.format(1, "day"); // 내일
formatter.format(2, "day"); // 모레
formatter.format(-2, "day"); // 그저께
```

```javascript
const dt = new Date(2019, 10, 12);

dt.toString()                               // 'Tue Nov 12 2019 00:00:00 GMT+0900 (한국 표준시)'
new Intl.DateTimeFormat("ko").format(date); // '2019. 11. 12.'
dt.toLocaleDateString("ko");                // '2019. 11. 12.'
dt.toLocaleDateString("ko", {
    dateStyle: "full",
});                                         // '2019년 11월 12일 화요일'
```

```javascript
const dt = new Date("2023-03-16 15:30:00");
dt.toLocaleDateString("ko", {
    minute: "numeric",
    hour: "numeric",
    day: "numeric",
    month: "short",
    year: "numeric",
    weekday: "short",
});
// '2023년 3월 16일 (목) 오후 3:30'

dt.toLocaleDateString("ko", {
    minute: "numeric",
    hour: "numeric",
    day: "numeric",
    month: "numeric",
    year: "numeric",
    weekday: "short",
})
// '2023. 3. 16. (목) 오후 3:30'

dt.toLocaleDateString("en", {
    minute: "numeric",
    hour: "numeric",
    day: "numeric",
    month: "short",
    year: "numeric",
    weekday: "short",
});
// 'Thu, Mar 16, 2023, 3:30 PM'
```


