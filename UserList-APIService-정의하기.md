Moya를 사용하여 [users](https://jsonplaceholder.typicode.com/users)를 위한 UserService를 정의합니다. 사용자 로드, 추가, 업데이트, 삭제 기능을 사용할 것이기 때문에 4개의 enum case를 정의합니다. 그리고 각 enum case를 API로 보내기 위한 메서드 및 데이터를 기술합니다.

```swift
import Foundation
import Moya

enum UserService {
    case create(user: User)
    case loadUsers
    case update(user: User)
    case delete(user: User)
}

extension UserService: TargetType {
    
    var baseURL: URL {
        return URL(string: "https://jsonplaceholder.typicode.com")!
    }
    
    var path: String {
        switch self {
        case .loadUsers, .create(_):
            return "/users"
        case .update(let user), .delete(let user):
            return "/users/\(user.id)"
        }
    }
    
    var method: Moya.Method {
        switch self {
        case .create(_):
            return .post
        case .loadUsers:
            return .get
        case .update(_):
            return .put
        case .delete(_):
            return .delete
        }
    }
    
    var sampleData: Data {
        switch self {
        case .create(let user):
            return user.toJsonData
        case .loadUsers:
            return Data()
        case .update(let user):
            return user.toJsonData
        case .delete(let user):
            return "{'id':'\(user.id)'}".data(using: .utf8)!
        }
    }
    
    var task: Task {
        switch self {
        case .loadUsers, .delete(_):
            return .requestPlain
        case .create(let user), .update(let user):
            return .requestParameters(parameters: user.toParamDic,
                                      encoding: JSONEncoding.default)
        }
    }
    
    var headers: [String : String]? {
        return ["Content-Type": "application/json"]
    }
    
}
```

좀 더 자세한 내용은 [Basic](https://github.com/Moya/Moya/blob/master/docs/Examples/Basic.md)를 참고합니다.