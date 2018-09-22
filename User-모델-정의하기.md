users API 요청과 응답에 쓰일 모델을 정의합니다. [https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users)에서 필요한 내용만 담아 `User` 모델을 정의합니다.

```swift
import Foundation

struct User: Codable, Hashable {
    let id: Int
    let name: String
    let username: String
    let email: String
    let phone: String
    
    public var hashValue: Int {
        return name.hashValue
    }
}

extension User {
    var toJsonData: Data {
        guard let jsonData = try? JSONEncoder().encode(self) else { return "{}".data(using: .utf8)! }
        return jsonData
    }
    
    var toParamDic: [String:String] {
        return [
            "id": "\(id)",
            "name": name,
            "username": username,
            "email": email,
            "phone": phone
        ]
    }
}
```

코드 내용은 어렵지 않습니다. 사용자 아이디, 전체 이름, 별명, 이메일, 전환번호를 담습니다. 그리고 Diff 알고리즘을 사용하기 위해 hashValue를 name의 hashValue를 더해 반환합니다. `참고` [https://jsonplaceholder.typicode.com/users]( https://jsonplaceholder.typicode.com/users) API가 Fake API여서 user 생성, 업데이트 및 삭제시 id값의 고유성이 지켜지지 않습니다. 로컬에서 Fake하게 id값을 만들어서 사용하기 때문에 hashValue로 name의 hashValue를 사용하였습니다.

User확장에서는 API요청을 쉽게 주고 받기 위해 계산 속성을 정의했습니다.