## Lecture 03. Swift



#### Range

부동소수를 for _ in A 구문의 A 에 넣으려면 stride(from: , through: , by: )를 사용한다.

#### Tuple

메소드나 변수가 없는 미니 구조체. 

요소의 이름을 유연하게 정할 수 있다.

가볍고, 어떤 메소드들이 엮여 있지 않을 때 하나로 묶어내기 좋다. 

함수에서 하나 이상의 값을 리턴할 때에도 유용하다.

#### Computed Properties

계산 프로퍼티

저장 프로퍼티와는 다르게 메모리에 저장되지 않고, 호출할 때마다 값을 가지고 새로운 값이 설정 될 때마다 특정 역할을 수행한다.

읽기 전용(get) 프로퍼티일 경우에는 get 블록을 사용하지 않아도 된다.

```swift
var foo: Double {
    // get 만 있을 순 있지만 set 만 있을 수는 없다.
    get {
        return
    }
    set(newValue) {

    }
}
```

#### Access Control

접근제어는 API 내에서 메소드와 변수에 특정 키워드를 사용하여 다른 그룹으로부터 접근을 제어하는 것.

internal : 디폴트. 앱 내에서 접근 가능

Private: 객체 내에서만 접근 가능

Private(set): 호출은 할 수 있지만 값을 설정하지 못함

Fileprivate: Source file 내에서 접근 가능

Public: 프레임워크 밖에서도 접근 가능

Open: 프레임워크 밖에서도 객체에 접근 가능하며, 클래스의 서브 클래스를 만들거나, 상속을 받아서 override도 가능. wide open

#### Extensions

확장을 통해 변수와 상수를 클래스에 추가할 수 있다.

값을 저장할 수 없다.

#### enum

값 타입. 저장공간은 없음. 

switch / break / fall through / mutating

#### Optionals

옵셔널 체인

일종의 enum. 값을 가지거나 가지지 않는 두 가지. 

``` swift
enum Optional<T> {
        case none
        case some(<T>)
    }
```