# async/await

<BR/>

## async/await를 사용하는 이유.
- ES6 이전: 비동기로 콜백 함수 (콜백헬, 콜백함수 에러처리 어려움)
- ES6: Promise, Generator 사용해서 비동기 처리
    -> Promise는 promiseResult를 사용하거나 에러처리 시 후속 처리 메서드 사용 필요 (복잡하고 가독성 좋지 않음)
    -> Generator는 코드 장황하고 가독성 나쁨. 무엇보다 어려움.
- ES8: async, await 등장 (비동기를 마치 동기처럼 사용해서 쉽고 가독성이 좋음)


```javascript
const p = new Promise((rlv) => rlv("this is promiseResult"))

console.log(p)        // Promise {<fulfilled>....
console.log(typeof p) // 'object'
console.log(await p)  // 'this is promiseResult'
```

![image](https://user-images.githubusercontent.com/63498876/227756121-e3ef022d-ee57-423e-bbf6-eada99e606b5.png)

<BR/>

## async 함수
async 키워드를 사용한 함수는 **반드시 Promise를 반환한다. **

## await 키워드
반드시 Promise 앞에서 사용해야 한다. <BR/>
await는 쉽게 생각하면 Promise의 promiseResult 값을 가져올 수 있다. <BR/>
Promise만 있던 시절에는 then을 사용해서 인수로 불러야만 promiseResult 값을 가져올 수 있어 복잡하고 불편하다.  <BR/>

```javascript
const p = new Promise((rlv) => rlv("this is promiseResult"))
p.then(
    (v) => console.log(v), // v의 인수로 Promise의 promiseResult값인 "this is promiseResult"가 들어온다. (상태가 resolve인 경우)
    (e) => console.error(e) // e의 인수로Promise의 promiseResult값인 error 객체가 들어온다. (상태가 rejected인 경우)
)

console.log(await p) // "this is promiseResult"
```

## 에러 처리
### Promise
```javascript
const add = (x,y) => {
    return new Promise(res => res(x+y))
}
result = add(1,2) // promise object
result
    .then((res) => console.log(res))
    .catch((err) => console.error(err))
    .finally((err) => console.log('코드종료'))
```
![image](https://user-images.githubusercontent.com/63498876/227756888-7aa1ebdd-da4c-4e50-a0df-4526de635866.png)


### async/await (try, catch, finally)
```javascript
const add = async(x,y) => x + y

try {
    const result = await add(1,2) // 3
} catch (err) {
    console.error(err)
} finally (
    console.log('코드 종료')
)


console.log(await checkNumber(123))
```