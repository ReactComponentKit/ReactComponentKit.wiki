Postware(이하 포스트웨어)는 한 가지 차이점을 제외하곤 미들웨어와 동일합니다. 즉, 실행 순서만 다릅니다. 미들웨어는 리듀서가 실행되기 전에 실행되고 포스트웨어는 모든 리듀서가 실행되고 난 후에 실행됩니다. 포스트웨어라는 이름이 뜻에 안 맞을 수 있지만 미들웨어란 이름과 짝을 맞추기 위해 포스트웨어로 이름 지었습니다.

포스트웨어도 미들웨어와 마찬가지로 상태와 액션을 받아 상태를 반환하는 순수 함수입니다. 미들웨어와 실행 순서만 다른 것이기 때문에 미들웨어로 만든 함수를 포스트웨어로도 사용할 수 있습니다. 

```swift
import BKRedux
import RxSwift

func logToConsole(state: State, action: Action) -> Observable<State> {
    print("[## LOGGING ##] action: \(String(describing: action)) :: state: \(state)")
    return .just(state)
}
```

위처럼 콘솔에 로그를 출력하는 함수는 미들웨어 또는 포스트웨어 모두에서 사용할 수 있습니다. 물론 출력되는 내용은 리듀서의 결과에 따라 다를 것입니다.

`!` 단, ReactComponentKit에서 포스트웨어가 반드시 필요한 경우가 있습니다. UIViewController에서 UITableViewComponent나 UICollectionViewComponent를 사용할 때입니다. 

UITableViewComponent와 UICollectionViewComponent는 섹션모델과 아이템모델을 정의하고 해당 모델을 바탕으로 셀을 생성합니다. 따라서 아래와 같이 현재 상태에서 섹션 모델을 만들어주는 과정이 꼭 필요합니다.

```swift
import RxSwift
import BKRedux
import ReactComponentKit

func makeUserListSectionModel(state: State, action: Action) -> Observable<(State)> {
    guard let userListState = state as? UserListState else { return .just(state) }
    
    let userItemModelList = userListState.users.map(UserItemModel.init)
    let section = DefaultSectionModel(items: userItemModelList)
    
    var newState = userListState
    newState.sections = [section]
    
    newState.sections.forEach { (sectionModel) in
        sectionModel.items.forEach({ (item) in
            print("[## item \(item)")
        })
    }
    return .just(newState)
}
```

UITableViewComponent와 UICollectionViewComponent는 섹션모델과 아이템모델에 대해서는 다른 장에서 자세하게 다루겠습니다. 위처럼 현재 상태에서 섹션 모델을 만드는 작업을 하기 딱 좋은 장소가 바로 포스트웨어입니다.

또한 아래처럼 특정 값을 디스크에 저장할 수도 있습니다.

```swift
import Foundation
import RxSwift

func cachePostware(state: State, action: Action) -> Observable<State> {
    return Single.create(subscribe: { (single) -> Disposable in
        guard let mystate = state as? MyState else {
            single(.success(state))
            return Disposables.create()
        }
        
        UserDefaults.standard.set(mystate.count, forKey: "count")
        UserDefaults.standard.synchronize()
        single(.success(mystate))
        
        return Disposables.create()
    }).asObservable()
}
```
모든 포스트웨어는 백그라운드에서 비동기로 등록된 순서대로 실행됩니다. 포스트웨어까지 거치게 되면 최종적인 새로운 상태가 만들어집니다. 이 상태는 Store로 전달되고 Store는 RootViewModelType인 ViewModel로 새로운 상태를 전달합니다.
