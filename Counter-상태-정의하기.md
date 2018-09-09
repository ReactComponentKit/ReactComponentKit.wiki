RootViewModelType인 CounterViewModel을 생성하고 store를 통해서 상태를 정의합니다.

```swift
import Foundation
import ReactComponentKit
import BKRedux

class CounterViewModel: RootViewModelType {
    override init() {
        super.init()
        store.set(
            state: [
                "count": 0
            ],
            reducers: [
                "count": countReducer
            ])
    }    
}
```

`count`상태를 정의하고 `count`상태를 전담하는 countReducer를 등록했습니다. 참고로 `count`상태는 `Int` 정수 타입입니다. 초기값을 0으로 설정했습니다.