Middleware(이하 미들웨어)는 상태와 액션을 받아 상태를 반환하는 순수 함수입니다. 리듀서로 진입하기 전에 필요한 작업을 할 수 있습니다. 오리지널 [Redux](https://redux.js.org/)에서는 비동기 액션을 수행하기 위해서 미들웨어에서 비동기 API를 호출합니다. ReactComponentKit은 리듀서에서 비동기 API를 호출합니다. 미들웨어 또는 포스트웨어는 백그라운드 스레드에서 순차적으로 실행됩니다. 리듀서는 ConcurrentQueue를 사용해 동시적으로 실행됩니다. 미들웨어가 등록된 순서대로 순차적으로 모두 실행 된 다음에 리듀서 그룹이 실행됩니다. 모든 리듀서 실행이 끝난 다음에는 포스트웨어가 등록된 순서대로 순차적으로 실행됩니다.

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