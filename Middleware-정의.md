Middleware(이하 미들웨어)는 상태와 액션을 받아 상태를 반환하는 순수 함수입니다. 리듀서로 진입하기 전에 필요한 작업을 할 수 있습니다. 오리지널 [Redux](https://redux.js.org/)에서는 비동기 액션을 수행하기 위해서 미들웨어에서 비동기 API를 호출합니다. ReactComponentKit은 사실 Redux 파이프라인 어는 곳에서나 비동기 API를 호출할 수 있습니다. 즉 미들웨어, 리듀서 그리고 포스트웨어 어디서나 비동기 API를 호출하고 상태를 업데이트할 수 있습니다. 차이점은 어떻게 실행되느냐입니다. 미들웨어 또는 포스트웨어에서는 순차적으로 실행됩니다. 그러나 리듀서에서는 ConcurrentQueue를 사용해 동시적으로 실행됩니다. 여러 API를 동시에 호출해야할 때는 리듀서를 사용하는 것이 좋습니다. 

미들웨어의 쓰임새는 아주 다양합니다.

 * 비동기 API 호출
 * 캐시에 값 읽어 오기
 * 캐시에 값 쓰기
 * 로컬에 로그 남기기
 * 서버에 로그 남기기

등등 아주 많은 작업을 할 수 있습니다.

ReactComponentKit에서 미들웨어는 다음 시그니쳐를 갖는 함수입니다.

```swift
public typealias Middleware = ([String:State], Action) -> [String:State]
```

위 시그니처 대로 함수를 정의하면 미들웨어로 사용할 수 있습니다. 

```swift
import BKRedux

func logToConsole(state: [String:State], action: Action) -> [String:State] {
    print("[## LOGGING ##] action: \(String(describing: action)) :: state: \(state)")
    return state
}
```

위 미들웨어는 콘솔에 로그를 출력하는 함수입니다. 

UserDefaults 에서 값을 읽어 오는 미들웨어를 만들어 봅시다.

```swift
import Foundation

func readCacheValue(state: [String:State], action: Action) -> [String:State] {
    let count = UserDefaults.standard.integer(forKey: "count")
    print("[## CACHED ##] value: \(count)")
    
    var mutableState = state
    mutableState["count"] = count
    return mutableState
}
```

`readCacheValue` 미들웨어가 sync로 실행될 것 같지만 Redux 파이프라인에 속한 미들웨어는 모두 백그라운드 스레드에서 async로 실행됩니다.