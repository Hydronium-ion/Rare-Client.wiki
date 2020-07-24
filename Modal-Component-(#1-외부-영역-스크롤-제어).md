# Modal 외부 영역 스크롤 제어

- 기본적인 boolean Props만을 사용하여 Modal Component 작성하면 Modal 외부 영역에 스크롤 이벤트가 작동이 된다.
- 이 부분을 방지해줄 필요성이 있다

- 다음은 Modal 외부 영역의 스크롤을 방지해주는 코드이다.

```typescript
// Modal.ts
useEffect(() => {
    document.body.style.cssText = `position: fixed; top: -${window.scrollY}px`
  return () => {
    const scrollY = document.body.style.top
    document.body.style.cssText = `position: ""; top: "";`
    window.scrollTo(0, parseInt(scrollY || '0') * -1)
  }
}, [])
```

- cssText를 쓰는 이유는 style을 여러번 접근하면 그 횟수만큼 reflow가 발생하게 된다. 
- cssText를 이용하면 1번만 계산하기 때문에 이렇게 js로 css를 건드릴 경우 퍼포먼스를 위해 필수로 해주시는것이 좋다.
- 일단 외부 스크롤은 막았지만 더욱 효율적인 Modal Component를 사용하기위해 portal을 사용한글을 다음에 올리겠다.

