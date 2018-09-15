userReducer 리듀서 함수를 정의합니다. 각 액션에 맞는 API를 호출합니다. 

```swift
import BKRedux
import RxSwift

func usersReducer(name: String, state: State?) -> (Action) -> Observable<ReducerResult> {
    return { (action) in
        guard let users = state as? [User] else { return Observable.just(ReducerResult(name: name, result: [])) }
        
        switch action {
        case is LoadUsersAction:
            return UserServiceProvider
                .loadUsers()
                .map({ (users) -> ReducerResult in
                    return ReducerResult(name: name, result: users)
                })
                .asObservable()
        case let deleteUserAction as DeleteUserAction:
            return UserServiceProvider
                .deleteUser(user: deleteUserAction.user)
                .map({ (user) -> ReducerResult in
                    var newUsers = users
                    let index = newUsers.index(where: { (userItem) -> Bool in
                        return userItem.id == user.id
                    })
                    
                    if let index = index {
                        newUsers.remove(at: index)
                    }
                    
                    return ReducerResult(name: name, result: newUsers)
                })
                .asObservable()
        case let updateUserAction as UpdateUserAction:
            return UserServiceProvider
                .updateUser(user: updateUserAction.user)
                .map({ (user: User?) -> ReducerResult in
                    guard let user = user else { return ReducerResult(name: name, result: users) }
                    
                    var newUsers = users
                    let index = newUsers.index(where: { (userItem) -> Bool in
                        return userItem.id == user.id
                    })
                    
                    if let index = index {
                        newUsers[index] = user
                    }
                    
                    return ReducerResult(name: name, result: newUsers)
                })
                .asObservable()
        case let addNewUserAction as AddNewUserAction:
            return UserServiceProvider
                .addNewUser(user: addNewUserAction.user)
                .map({ (newUser) -> ReducerResult in
                    
                    var newUsers = users
                    newUsers.insert(newUser, at: 0)
                    
                    return ReducerResult(name: name, result: newUsers)
                })
                .asObservable()
                
        default:
            break
        }
        
        return Observable.just(ReducerResult(name: name, result: []))
    }
}
```

UserServiceProvider의 API를 호출하고 결과를 받아 ReducerResult로 변환하여 반환합니다. UserServiceProvider로 API사용을 랩핑해 놓았기 때문에 리듀서가 매우 간결해졌습니다.