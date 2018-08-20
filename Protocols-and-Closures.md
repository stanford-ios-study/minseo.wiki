#### Developing Apps for iOS - CS193P

## Lecture 04. Protocols and Clousures



### Mutating

-  struct를 선언한 경우, swift는 구현하려는 것이 바뀐다는 것을 알지 못한다. 따라서 mutating 사용하여 변경 가능을 알려야 한다. class를 선언한 경우, 참조타입이므로 mutating 선언이 필요 없다.

- 구조체로 변경 시, 에러가 발생하는데 구조체는 내부의 값을 변경할 수 없으므로 mutating이라는 예약어를 사용해야 한다. 단, 변수의 경우, var인지 let인지 / 연산 프로퍼티의 경우에는 get, set이 모두 달려있는지에 따라 달라진다.

  Q. 왜 클래스가 아닌 구조체가 필요한가?

  A. 구조체는 참조 타입이 아닌, 값 타입이다. 그래서 구조체는 힙 내부에 존재하지 않고 전달 할 때마다 값이 복사된다.비효율적이므로 내용이 변경되었을 때만 복제한다. (copy-on-write : 쓰기 시 복사)

  클래스는 여러 곳으로 전달될 때 힙 안에 존재하기 때문에, 그저 포인터만 전달한다. 그래서 한 가지 객체에 20개의 포인터가 있을 수 있다. 

  즉, 값 타입인데다 쓰기 시 복사하는 특성 때문에 mutating을 사용한다.


### Protocol

![image](https://user-images.githubusercontent.com/11355455/44337066-557b1b80-a4b4-11e8-93f5-d29a7ce81b44.png)

#### 프로토콜이 무엇인가

- 프로토콜은 별도의 구현이 없는 메소드와 변수의 리스트로, API와 Caller 사이에서 서로 원하는 바를 충족시킬 수 있도록 돕는다.

- API는 Caller로 하여금 원하는 메소드나 프로퍼티를 구현하도록 하며, Caller는 원하는 class, struct, enum을 전달할 수 있도록 한다.

- 프로토콜은 그냥 하나의 타입이다. like 구조체, 열거형
- 3 aspects

  1. declaration :  리턴값을 가지는 메소드와 변수의 리스트
  2. claim to implement : 클래스나 구조체, 열거형이 프로토콜의 메소드와 변수를 구현하는 것
  3. code : 그 안에 있는 코드. (저장 프로퍼티는 저장 공간이 없는 프로퍼티가 아닌, 저장 공간이 있는 구현 코드 내부에 있다.)

- swift는 프로토콜의 모든 메소드와 프로퍼티를 모두 구현해야 한다. 반면, obejctive-c는 선택적이다. 따라서 @objc를 프로토콜 선언 앞에 두면, obejctive-c처럼 선택적으로 사용할 수 있다. delegation의 경우가 블라인드 형식의 뷰와 컨트롤러 사이의 커뮤니케이션에서 obejctive-c 프로토콜을 사용한다.  
- 프코토콜은 다중 상속 가능
- required : 프로토콜 내에 init이 있고, 클래스가 프로토콜을 구현하는 경우, 모든 서브 클래스에서도 함께 따라야 하므로 모든 init에는 반드시 required가 표시되어야 한다. (서브 클래스가 init을 받아서 슈퍼 클래스에서 더 이상 init이 작동하지 않을 수 있다. )

![image](https://user-images.githubusercontent.com/11355455/44343068-ddb6ec00-a4c7-11e8-9236-9e31342b4e39.png)

#### 프로토콜의 용도

1. **MVC delegation**

![image](https://user-images.githubusercontent.com/11355455/44343287-806f6a80-a4c8-11e8-9026-0e8cd956b5fa.png)

2. **Being a key in a Dictionary**

- Hashable protocol, Equatable protocol

스위프트는 객체지향 프로그래밍, 함수형 프로그래밍을 모두 지원한다. (딕셔너리, 배열, 문자열 등이 함수형 프로그래밍으로 만들어져 있다. / ex. Haskell - 순수한 함수형 언어, Java - 순수한 객체 지향 언어)



### 문자열 

- Collection Of Character. 문자의 수열
- 값 타입이며, 구조체다.
- 문자로 형성된 것이 아니라 유니코드로 이루어진 것. (유니코드 - 바이트 단위의 데이터로 거의 모든 언어를 나타낼 수 있음. ASCII와 같이 국제적으로 통용되나, ASCII는 영어만 가능. 그래서 이 유니코드와 문자를 이어줘야 함.)
- 문자열의 색인을 얻는 여러 메소드와 변수들이 있음 (문자열은 정수로 색인되지 않으므로 다른 방법으로 사용해야 함)
- NSAttriubtedString : 속성문자열. 문자열의 모든 문자가 각각 딕셔너리를 가지고 있는 문자열이다. 그 딕셔너리는 폰트나 색깔 등 여러가지가 될 수 있다. 



### Function Types

- 함수는 일급 객체다. 함수를 변수에 할당하거나 리턴값으로 넘겨주는 등 어느 곳에서든 타입으로 사용할 수 있다. 



### Closures

- **in line function**

- How? 따로 함수를 가지지 않고 그대로 가져와 문법적으로 조금만 바꾸어서 사용한다. 인자의 이름도 없이, 타입추론 기능까지 이용하면 아주 간단하게 클로저를 표현하고 사용할 수 있다.

- Why? 함수에게 무엇을 할 지 알려주어야 하므로. 

  - 가령, 오류가 발생하면 클로저 함수로 작업을 처리한다. 

  - 또는 시간이 걸리는 작업을 수행할 때다. 네트워크 상에서 어떤 것을 다운로드하고 그것이 완료되면 알려주는 기능을 클로저로 처리한다. 

  - 또 어떤 일을 반복적으로 수행할 때 사용한다.

    ````swift
    let primes = [2.0, 3.0, 5.0]
    let negativePrimes = primes.map({ -$0 }) // [-2.0, -3.0, -5.0]
    ````

  - 속성 초기화 시 사용하기도 한다. 

    ````swift
    var someProperty: Type = {
        // construct the value of someProperty here
        return value
    }()
    // this is especially useful with lazy property initialization
    ````

  - 클로저는 참조 타입 (스위프트에는 두 가지 참조 타입이 있다. 클래스, 클로저) -> 힙 안에 저장됨

  - map, filter




















