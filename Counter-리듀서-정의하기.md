CounterReducer는 IncrementAction과 DecrementAction을 처리하여 count 상태를 업데이트합니다.

```swift
import Foundation
import BKRedux
import RxSwift

func countReducer(name: String, state: State?) -> (Action) -> Observable<ReducerResult> {
    return { action in
        guard let prevState = state as? Int else { return Observable.just(ReducerResult(name: name, result: 0)) }
        
        var newState = prevState
        
        switch action {
        case let increment as IncrementAction:
            newState += increment.payload
        case let decrement as DecrementAction:
            newState -= decrement.payload
        default:
            break
        }
        
        return Observable.just(ReducerResult(name: name, result: newState))   
    }
}
```

countReducer는 액션에 따라 payload를 현재 count 상태에 더하거나 빼서 새로운 count 상태를 만들어 반환합니다.