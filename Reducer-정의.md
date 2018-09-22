Reducer(이하 리듀서)는 상태와 액션을 받아 새로운 상태를 생성해 내는 순수함수입니다. ReactComponentKit에서 리듀서는 상태 집합에 정의 된 특정 상태를 특정 리듀서가 전담하여 처리하고 업데이트합니다. 만약 초기 상태가 없을 경우에는 새로운 상태를 만들기도 합니다. 상태 정의는 State 프로토콜을 구현해야 합니다.

```swift
struct UserListState: State {
    var users: [User] = []
    var sections: [DefaultSectionModel] = []
    var error: (Error, Action)? = nil
}
```

위처럼 상태집합 state에 `users`라는 상태가 있을 때 usersReducer를 만들어 `users`상태를 전담하도록 만듭니다.

```swift
reducers: [
    StateKeyPath(\UserListState.users): usersReducer
],
```

위 내용을 Redux 파이프라인에서 아래와 같이 설정합니다. 

```swift
struct UserListState: State {
    var users: [User] = []
    var sections: [DefaultSectionModel] = []
    var error: (Error, Action)? = nil
}

class UserListViewModel: RootViewModelType<UserListState> {
        
    override init() {
        super.init()
        
        store.set(
            initailState: UserListState(),
            reducers: [
                StateKeyPath(\UserListState.users): usersReducer
            ],
            postwares: [
                logToConsole,
                makeUserListSectionModel
            ])
    }
    ...
}
```

만약 `items`라는 상태가 있고 itemsReducer 에서 API를 호출하여 상태를 업데이트한다고 할 때, 처음에는 items 상태가 없을 수도 있습니다. 이 때는 아래처럼 정의해도 됩니다.

```swift
struct UserListState: State {
    var users: [User] = []
    var items: [Item]? = nil
    var sections: [DefaultSectionModel] = []
    var error: (Error, Action)? = nil
}

```

```swift
class UserListViewModel: RootViewModelType {
        
    override init() {
        super.init()
        
        store.set(
            initailState: UserListState(),
            reducers: [
                StateKeyPath(\UserListState.users): usersReducer,
                StateKeyPath(\UserListState.items): itemsReducer
            ],
            postwares: [
                logToConsole,
                makeUserListSectionModel
            ])
    }
    ...
}
```

state 상태집합에 `items` 상태는 nil로 정의되지 있지만 reducers 집합에 정의한 `"items": itemsReducer`에 의해 itemsReducer를 거치면 state 상태집합에 `items`상태 nil이 아닌 값을 갖게 됩니다. 물론 itemsReducer 실행 도중에 오류가 생기거나 특정 조건이 되어서 items상태가 만들어지지 않을 수도 있습니다.

## Reduer 시그니처

ReactComponentKit에서 Reducer는 조금 복잡한 시그니처를 가지고 있습니다.

```swift
public typealias Reducer<S: State> = (StateKeyPath<S>, StateValue?) -> (Action) -> Observable<(StateKeyPath<S>, StateValue?)>
``` 

위 시그니처에서 `(StateKeyPath<S>, StateValue?)`는 상태구조체의 키패스와 해당 키패스의 현재 상태값을 의미합니다. 앞에서 `users` 상태를 대입해 보면 `(\UserListState.users, [])` 가 됩니다.

그 다음 `(Action) -> Observable<(StateKeyPath<S>, StateValue?)>`를 반환합니다. Action(액션)을 받아 `Observable<(StateKeyPath<S>, StateValue?)>`를 반환하는 커링 함수입니다. 리듀서를 Concurrent Queue에서 실행할 때까지 계산을 늦추기 위해서 커링을 사용하였습니다.

리듀서에서 변경한 새로운 상태는 `(StateKeyPath<S>, StateValue?)` 튜플로 담아 반환합니다. `StateKeyPath<S>`에는 리듀서로 전달된 상태구조체의 키패스를 그대로 전달해야 합니다. `StateValue?`에는 변경된 상태값을 담습니다.

다시 리듀서 시그니처를 보겠습니다.

```swift
public typealias Reducer<S: State> = (StateKeyPath<S>, StateValue?) -> (Action) -> Observable<(StateKeyPath<S>, StateValue?)>
``` 

커링을 사용하여 위처럼 리듀서 시그니처를 정의한 이유는 ReactComponentKit에서 리듀서가 Concurrent Queue에서 동시적으로 실행되기 때문입니다. 커링을 사용하여 각 리듀서가 Concurrent Queue에서 실행되기 전까지 계산을 늦추었다가 계산 결과를 얻으면 하나의 state집합으로 통합하는 것입니다. 하나의 상태집합으로 통합할 때, 키 이름이 필요하여 `StateKeyPath<S>`가 필요하게 된 것입니다.

## Reducer 정의하기

리듀서는 아래와 같이 정의합니다.

```swift
import Foundation
import BKRedux
import RxSwift

func countReducer<S>(name: StateKeyPath<S>, state: StateValue?) -> (Action) -> Observable<(StateKeyPath<S>, StateValue?)> {
    return { action in
        guard let prevState = state as? Int else { return Observable.just((name, 0)) }
        
        var newState = prevState
        
        switch action {
        case let increment as IncrementAction:
            newState += increment.payload
        case let decrement as DecrementAction:
            newState -= decrement.payload
        default:
            break
        }
        
        return Observable.just((name, newState))
        
    }
}
```

action을 받아 상태를 변경하는 람다를 반환하는게 전부입니다.

API를 호출하여 비동기 액션을 수행하는 리듀서를 살펴보겠습니다. [UserList](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/Reducer/UsersReducer.swift) 예제에 있는 리듀서입니다.

```swift
import BKRedux
import RxSwift

func usersReducer<S>(name: StateKeyPath<S>, state: StateValue?) -> (Action) -> Observable<(StateKeyPath<S>, StateValue?)> {
    return { (action) in
        guard let users = state as? [User] else { return .just((name, [])) }
        
        switch action {
        case is LoadUsersAction:
            return UserServiceProvider
                .loadUsers()
                .map({ (users) in
                    return (name, users)
                })
                .asObservable()
        case let deleteUserAction as DeleteUserAction:
            return UserServiceProvider
                .deleteUser(user: deleteUserAction.user)
                .map({ (user) in
                    var newUsers = users
                    let index = newUsers.index(where: { (userItem) -> Bool in
                        return userItem.id == user.id
                    })
                    
                    if let index = index {
                        newUsers.remove(at: index)
                    }
                    
                    return (name, newUsers)
                })
                .asObservable()
        case let updateUserAction as UpdateUserAction:
            return UserServiceProvider
                .updateUser(user: updateUserAction.user)
                .map({ (user: User?) in
                    guard let user = user else { return (name, users) }
                    
                    var newUsers = users
                    let index = newUsers.index(where: { (userItem) -> Bool in
                        return userItem.id == user.id
                    })
                    
                    if let index = index {
                        newUsers[index] = user
                    }
                    
                    return (name, newUsers)
                })
                .asObservable()
        case let addNewUserAction as AddNewUserAction:
            return UserServiceProvider
                .addNewUser(user: addNewUserAction.user)
                .map({ (newUser) in
                    
                    var newUsers = users
                    newUsers.insert(newUser, at: 0)
                    
                    return (name, newUsers)
                })
                .asObservable()
                
        default:
            break
        }
        
        return .just((name, []))
    }
}
```

위 코드에서 `UserServiceProvider`는 Moya를 사용해 정의한 EndPoint Provider를 RxSwift로 한번 감싼 객체입니다. 

```swift
import Moya
import RxSwift
import RxCocoa

enum UserServiceProvider {
    static private let provider = MoyaProvider<UserService>()
    
    static func loadUsers() -> Single<[User]> {
        return Single.create(subscribe: { (single) -> Disposable in
            
            let cancellable = provider.request(.loadUsers) { (result) in
                switch result {
                case let .success(response):
                    let users = try? response.map([User].self)
                    single(.success(users ?? []))
                case let .failure(error):
                    single(.error(error))
                }
            }
            
            return Disposables.create {
                if cancellable.isCancelled == false {
                    cancellable.cancel()
                }
            }
        })
    }
    
    static func deleteUser(user: User) -> Single<User> {
        return Single.create(subscribe: { (single) -> Disposable in
            let cancellable = provider.request(.delete(user: user)) { (result) in
                switch result {
                case .success(_):
                    single(.success(user))
                case let .failure(error):
                    single(.error(error))
                }
            }
            
            return Disposables.create {
                if cancellable.isCancelled == false {
                    cancellable.cancel()
                }
            }
        })
    }
    
    static func updateUser(user: User) -> Single<User?> {
        return Single.create(subscribe: { (single) -> Disposable in
            
            let newUser = User(id: user.id, name: "\(user.name)😋", username: user.username,
                               email: user.email,
                               phone: user.phone)
            
            let cancellable = provider.request(.update(user: newUser)) { (result) in
                switch result {
                case let .success(response):
                    let updatedUser = try? response.map(User.self)
                    single(.success(updatedUser))
                case let .failure(error):
                    single(.error(error))
                }
            }
            
            return Disposables.create {
                if cancellable.isCancelled == false {
                    cancellable.cancel()
                }
            }
        })
    }
    
    static func addNewUser(user: User) -> Single<User> {
        return Single.create(subscribe: { (single) -> Disposable in
            
            let cancellable = provider.request(.create(user: user)) { (result) in
                switch result {
                case let .success(response):
                    let newUser = try? response.map(User.self)
                    single(.success(newUser ?? user))
                case let .failure(error):
                    single(.error(error))
                }
            }
            
            return Disposables.create {
                if cancellable.isCancelled == false {
                    cancellable.cancel()
                }
            }
        })
    }
}
```

`참고` [UserServiceProvider.swift](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/APIService/UserServiceProvider.swift)와 [UserService.swift](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/APIService/UserService.swift)

RxSwift를 사용하여 아주 쉽게 비동기 액션을 수행할 수 있습니다. 꼭 Moya를 사용해야 하는 것은 아닙니다. [UserServiceProvider.swift](https://github.com/ReactComponentKit/UserList/blob/master/UserListApp/UserListApp/APIService/UserServiceProvider.swift) 처럼 API를 RxSwift로 한번 감싸는 것을 만들기만 하면 됩니다.
