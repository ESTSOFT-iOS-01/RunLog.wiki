# 문제

우리 앱은 다음과 같은 클린 아키텍쳐를 따르고 있다.

<img width="645" alt="image" src="https://github.com/user-attachments/assets/30d62a03-5821-444d-b099-0aee09071a30" />


이렇게 의존성 분리를 하다보니,, 하나의 뷰모델에서 UseCase를 써야할 때
아래 코드와 같이 외부에서 주입주입주입주입…을 해줘야한다.

```swift
let exampleVM = ExampleViewModel(
	usecase: ExampleUseCase(repository: ExampleRepository(context: ExampleContext))
	)
```

<br>

# 원인분석

저번처럼 Class를 만들어 저 위에 과정을 축약하는 함수를 만들까 고민하다가 그렇게 하면 우리 프로젝트 내에서 뷰의 뿌리에 해당하는 MainTabBarController에서 의존성 주입을 해줘야하기 때문에 정말정말 마음에 들지 않았다.

<br>

# 시도한 해결책

원래도 DIContainer가 단일 객체를 유지하면서 의존성 관리를 도울 수 있다는 사실을 알았는데 이번에 더 좋은 문법을 알았다 !
바로 어노테이션으로 이것을 꺼내올 수 있다는 것 ㅎ

<br>

# 결론

다음은 프로젝트에서 활용한 DIContainer Class이다.

```swift
import Foundation

class DIContainer {

    static let shared = DIContainer()

    private var dependencies = [String: Any]()

    private init() {}

    func register<T>(_ dependency: T, for type: T.Type) {
        let key = String(describing: type)
        dependencies[key] = dependency
    }

    func resolve<T>(_ type: T.Type) -> T {
        let key = String(describing: type)
        guard let dependency = dependencies[key] else {
            preconditionFailure("\(key)는 register되지 않았어요. resolve 부르기 전에 register 해주세요")
        }
        return dependency as! T
    }
}

@propertyWrapper
class Dependency<T> {
    let wrappedValue: T

    init() {
        self.wrappedValue = DIContainer.shared.resolve(T.self)
    }
}
```

맨 아래 코드처럼 `propertywrapper`로 만들어주면 
뷰 모델에서 간단하게 어노테이션을 이용해 선언만 해주면 아래처럼 주입이 가능하다

```swift
@Dependency private var dayLogUseCase: DayLogUseCase
@Dependency private var appConfigUseCase: AppConfigUsecase
```

해당 객체가 주입되는 시점은 초기화 시점에 주입된다고 한다 !

해당하는 PR을 보려면 [여기로](https://github.com/ESTSOFT-iOS-01/RunLog/pull/66/files)](https://github.com/ESTSOFT-iOS-01/RunLog/pull/66/files)

<br>

# 참고자료(선택사항)

- https://eunjin3786.tistory.com/233