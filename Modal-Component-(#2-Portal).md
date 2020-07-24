# Portal 사용으로 효율적인 Modal 사용

- Portals 를 사용하면 DOM 의 트리구조에종속되지 않고 원하는 곳에 컴포넌트를 렌더링 할 수 있다.

- 지금 상태의 modal은 `<div id=”root”>` 아래 어딘가에 존재하고 있다. 
- 애니메이션이 없는 상태에서는 문제될 것은 없다. 하지만 애니메이션을 저 Modal에 입힐 경우 해당 DOM의 위치에 따라 성능에 영향을 받게 된다. 

- 다음은 Portal을 사용하는 코드이다

```typescript
// index.html
<div id="root"></div>
<div id="modal-root"></div> // 추가 됨
```

```typescript
// Portal.tsx
import { useMemo } from 'react'
import { createPortal } from 'react-dom'

function Portal({ children, elementId }) {
  const rootElement = useMemo(() => document.getElementById(elementId), [
    elementId,
  ])

  return createPortal(children, rootElement)
}

export default Portal
```

- Modal이 사용되는 부분에서 <Portal></Portal>태그로 감싸서 사용하면 된다.