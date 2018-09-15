Moya에서 API서비스를 사용하기 위해서는 Provider로 랩핑하여 사용해야 합니다. 이 예제에서는 MoyaProvider로 UserService를 랩핑하고 ReactComponentKit의 Redux파이프라인에서 좀 더 쉽게 사용하기 위해서 Rx로 한 번더 감싸겠습니다.

UserServiceProvider.swift파일을 만들고 아래처럼 정의합니다.

```swift
import Moya
import RxSwift
import RxCocoa

enum UserServiceProvider {
    static private let provider = MoyaProvider<UserService>()
    ...
}
```

UserServiceProvider는 네임스페이스로 생각할 수 있습니다. 위 코드에서 정의한 provider를 Rx를 적용하여 사용하기 위해 아래처럼 메서드를 정의합니다.

```swift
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
    
    ...
}
```

사용자목록을 불러오는 API를 RxSwift의 Single모나드를 사용하여 한 번더 랩핑했습니다. 사용자 삭제, 업데이트, 추가를 위한 메서드도 위처럼 만들어 줍니다.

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

이제 UserServiceProvider를 모두 정의했습니다. UserServiceProvider는 후에 살펴볼 리듀서에서 유용하게 사용됩니다.