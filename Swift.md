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

