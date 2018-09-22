상태, 액션, 리듀서 그리고 컴포넌트 모든 것을 정의했습니다. 이제 액션이 스토어에 도착하면 리듀서가 작동하여 새로운 `count` 상태가 만들어질 것입니다. 새로운 상태를 컴포넌트에 전달하는 코드를 작성해 봅시다. 상태 전달 코드가 있어야 컴포넌트를 업데이트할 수 있습니다.

상태전달을 위해서 CounterViewModel.swift로 다시 돌아갑니다. 그리고 `on(newState:)`메서드를 재정의합니다.

```swift
import Foundation
import ReactComponentKit
import BKRedux

struct CounterState: State {
    var count: Int = 0
    var error: (Error, Action)? = nil
}

class CounterViewModel: RootViewModelType<CounterState> {
    override init() {
        super.init()
        store.set(
            initailState: CounterState(),
            reducers: [
                StateKeyPath(\CounterState.count): countReducer
            ])
    }
    
    override func on(newState: CounterState) {
        // Send the new state to the sub components
        eventBus.post(event: .on(state: newState))
    }
}
```

Broadcast 방식으로 새로운 상태를 컴포넌트에 전달합니다. 이 예제에서는 CountLabelComponent만 새로운 상태를 전달 받습니다. 이제 필요한 모든 것을 작성했습니다. [Counter](https://github.com/ReactComponentKit/Counter)를 실행한 결과는 아래와 같습니다.

<div align="center">
<img src="https://raw.githubusercontent.com/ReactComponentKit/Counter/master/art/video.gif" />
</div>

지금까지 ReactComponentKit을 사용하여 [Counter](https://github.com/ReactComponentKit/Counter) 예제를 만들어 보았습니다.