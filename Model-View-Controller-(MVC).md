## Lecture 02. Model View Controller (MVC)



#### What is MVC?

iOS 개발할 때 항상 염두해야 하는 디자인 패턴.

1. **Model**
   - What : 앱에서 '무엇'에 해당하는 객체 (ex. 카드가 매치되는지, 언제 카드를 뒤집어야 하는지.)
   - UI와 독립적인 객체
2. **Controller**
   - How : 그 무엇이 '어떻게' 화면에 나타나는가
   - 모델의 정보를 해석하고 구성해서 뷰에게 주고, 뷰의 사용자와의 상호작용을 모델에게 해석해주는 역할. 커뮤니케이션의 중앙.
3. **View**
   - Controller의 minions
   - UIButton, UIViewController 와 같이 보통 UI 요소들과 관련된 것
   - Controller의 통제를 받게 됨 (컨트롤러가 모델과 통신하여 앱에서 어떤 것을 UI에 가져오도록 함)



##### MVC Communication 
<img width="903" alt="mvc" src="https://user-images.githubusercontent.com/11355455/44041765-841f1622-9f59-11e8-841a-c2b4bdb0c612.png">


**Controller -> View** : 직접 접근

- outlet을 이용하여, 원하는 것을 UI에 노출시킬 수 있다.

**Controller -> Model** : 직접 접근

-  사용자에게 '무엇'을 보여주어야 하는 Controller는 Model에 직접 접근한다.

**Model <-> View** : 서로의 커뮤니케이션은 불가능하다.

- Model는 UI에 독립적인데, View는 UI에 의존한다.
- 뷰는 버튼이나 슬라이드처럼 일반적인 객체들이므로, 모델의 '무엇'에 대해 알 수 없다. 

**View -> Controller** : 구조적으로 접근

- target(C)-action(V) : 사용자의 행위에 따라 필요한 함수를 호출하는 블라인드 커뮤니케이션 구조

  ​	ex) 컨트롤러에 touchCard() 메소드를 만들고, UIButton은 액션을 가지고 버튼이 눌러질 때마다 타겟을 호출한다.

- delegate, data source :  구조적으로 미리 정해진 방식으로 컨트롤러에게 행위에 대한 요청(delgate)과 데이터에 대한 요청(data source)을 한다.

  (delegate와 data source는 서로 비슷한데 다른 메소드를 가지고 있을 뿐이다. 이 메소드들은 UI 요소들에 의해 좌우된다. 미리 정해진 리스트가 아니라 UI 요소의 상황에 따라 바뀐다.)

**Model -> Controller** : 구조적으로 접근

- Notification & KVO (Key Value Observing) 
  - 라디오 방송국 모델 : 데이터가 변경되어서 관련된 UI들이 업데이트해야 할 때, 모델은 이미 알려져 있는 주파수로 방송하고, 컨트롤러는 해당 주파수에 맞추고 있다가 모델의 방송이 달라진 게 있으면 초록색 화살표를 이용해 모델에게서 바뀐 데이터를 가져온다.

**MVC vc MVC** : 다른 MVC를 항상 자신의 뷰로 취급하여 세부사항은 모른채로 구조적인 방법으로 통신한다.

![image](https://user-images.githubusercontent.com/11355455/44031268-6568329c-9f3e-11e8-9685-13da9ac408c3.png)



------

#### Demo - Concentration app

**API (Application Programming Interface)**

- 클래스 안의 모든 메소드와 인스턴스 변수의 리스트다.
- public api : 다른 클래스들의 사용을 허락한 메소드와 인스턴스 변수들

**구조체 vs 클래스**

 거의 비슷하나, 중요한 차이점 두 가지가 있다. 

1. 구조체는 상속성이 없다.

2. <u>**구조체는 값 타입이고, 클래스는 참조 타입이다.**</u>

   - **값 타입 (Value Type)**

     값 타입은 인자로 보내거나, 배열에 넣거나, 다른 변수에 할당해도 복사된다. 
     배열, 정수형, 문자열, 딕셔너리도 모두 구조체이며, 코드 안에서 이런걸 주고 받을 때 계속 복사되는 것이다.

      Q. 비효율적인 것이 아닌가?

      A. No. 무언가를 전달할 때 모든 내용을 하나 하나 전부 복사하지 않고, 누군가 내용을 변경했을 때만 실제로 복사하도록 하는 전달방식을 취한다. (copy-on-write : 쓰기 시 복사)

     ```swift
     let card = Card(identifier: identifier) // 구조체
     
     // 따라서 card를 할당하고, 배열에 추가하고 뺼 때도 복사가 된다.
     let matchingCard = card
     cards.append(card)
     cards.append(card)
     ```

     

   - **참조 타입 (Reference Type)**

     힙에 자료형이 담겨있고 그 자료형에 포인터를 쓸 수 있다. 여러 군데에서 사용한다면 실제로 그 자료형을 보내는 게 아닌, 자료형을 가리키는 포인터를 보내는 것이다.

- 클래스는 클래스 내의 모든 변수가 초기화되면, 인수가 없는 init을 자동으로 가지게 된다.

- 구조체는 init 시 모든 변수를 초기화한다.

- init은 외부 매개변수와 내부 매개변수의 이름이 종종 같은 유일한 메소드다. don't have to, but tend to

- for _ in something 

  - something 에는 "시퀀스"인 어떤 것이든 들어갈 수 있다.  (시퀀스 : 어딘가에서 시작해 다음으로 넘어갈 수 있는 것. 배열, 문자열)

- Static : Static은 타입에 원하는 프로퍼티나 메소드를 연결할 수 있다. 

- lazy 

  - 어떤 변수를 lazy로 만들면 누가 사용하기 전까지는 초기화하지 않는다. 
  - 단, lazy를 사용한 변수는 속성감시자(didSet)은 가질 수 없다.

  ex )Concentration가 초기화 중, cardButtons도 초기화 중이다. 불완전한 상태에서 상호의존적인 상황에 놓여있으므로,  lazy 를 이용하여 game이 사용될 때 초기화 하도록 수정한다. 

```swift
// 한 변수가 다른 것에 의존하여 서로 초기화가 어려운 상태 => lazy 로 해결
lazy var game = Concentration(numberOfPairsOfCards: (cardButtons.count + 1) / 2)
```

- indices: CountableRange<Int> : 어떤 배열의 계수 가능 범위

````swift
for index in cardButtons.indices {}
````

- Dictionary : 배열처럼 제너릭하지만 키와 값 모두 타입을 지정한다. 값을 찾을 때, 딕셔너리 안에 모든 것이 있지 않을 수 있으니, 옵셔널을 리턴한다.

````swift
var emoji = Dictionary<Int, String>()
var emoji = [Int:String]()
````

- nil 연산자

````swift
if emoji[card.identifier] != nil {
    return emoji[card.identifier]!
} else {
    return "?"
}
        
return  emoji[card.identifier] ?? "?"
````

