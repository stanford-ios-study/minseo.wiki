# Lecture 05. Drawing in iOS



## Error Handling

- 에러가 발생할 경우의 통상적인 핸들링 방법

```swift
do {
    try context.save()
} catch let error {
    throw error
}
```

- 에러가 발생하지 않을 것을 확신할 경우 force try 사용할 수도 있으나, 지양한다.

```swift
try! context.save()
try? context.save()
```



## Any

- Any 타입은 실제로 어떠한 타입인지 알 수 없다. 따라서 강력한 type언어인 swift에서는 어떠한 메소드도 호출할 수 없으며, as 키워드를 사용하여 반드시 명시적으로 내가 아는 타입으로 변환해야 한다.

- Objective-C API와의 하위호환을 위해 존재한다. (objc에는 id라는 무엇이든 될 수 있고 거의 모든 API에 사용되는 타입이 있다.)

  

- attributes의 값이 UIColor 인지, UIFont인지 알 수 없으므로 value에는 Any가 사용된다.

  ```swift
  let attributes: [NSAttributedStringKey:Any]
  ```

  

- sender가 UIButton 인지, UITableViewCell 인지 알 수 없으므로 Any. 또한 코드상으로 segue가 발생하는 경우 nil일 가능성이 있으므로 옵셔널로 선언한다. 

  ```swift
  func prepare(for segue: UIStoryboardSegue, sender: Any?) {
  }
  ```

  

- 슈퍼 클래스를 인자로 받아서 서브 클래스로 형변환 해주는 경우가 있다. 

  ```swift
  let vc: UIViewController = ConcentrationViewController()
  // vc는 UIViewController이므로 ConcentrationViewController 클래스에 구현되어 있는 flipCard()를 사용할 수 없음.
  
  // 따라서, Down Casting
  if let cvc = vc as? ConcentrationViewController {
  	cvc.flipCard()
  }
  ```

  

## Other Interesting Classes

- **NSObject** : 루트 클래스. Objective-C Classes.
- **NSNumber**: 객체지향적으로 전달을 원할 때 씀 -> 자동으로 swift의 타입으로 연결된다.
- **Date**: 날짜는 다양하게 표현되므로 변형하여 UI에 적용한다. ex) Calendar, DateFormatter, DateComponents
- **Data**: bag of bits. 비트가 담긴 가방으로, 그것을 다양한 클래스로 바끌 수 있는 메소드가 있음. 





## View ⭐️⭐️⭐️

- View는 UIView의 하위클래스이며 사각형 화면을 나타낸다.
- 좌표계를 정의하며, 드로잉시 사용하고, 터치이벤트 핸들링 또는 멀티터치 시 사용한다.
- 계층구조가 있어  superview, subviews로 해당 뷰가 어디에 속하는지 알 수 있다.
- UIWindow: 외부 화면에 앱 띄울 때 사용한다.

```swift
// 추가할 땐 감싸고 있는 뷰에게
func addSubView(_ view: UIView)

// 제거할 땐 없앨 뷰에게 명령을 보낸다.
func removeFromSuperview()
```

- Where does the view hierarchy start?  UIView

```swift
var view: UIView // 최상위 뷰
```



### Initializing a UIView

- 두 종류의 초기화 방법

```swift
init(frame: CGRect) // 1. view가 코드에서 만들어진 경우

init(coder: NSCoder) // 2. storyboard에서 만들어진 경우 (인터페이스 빌더에서 편집하고 앱을 실행할 때 초기화)
```

```swift
// 3. 인터페이스 빌더에서 나온 모든 오브젝트에게 보내진다. (UIButton, UIViewController 등 NSObejct를 상속받는 객체들)
override func awakeFromNib() { }

// 사실 이니셜라이저는 아니며, 스토리보드로부터 UIView가 만들어졌을 때 호출된다.
```

- nib은 인터페이스빌더의 옛이름





## Custom Drawing : How We Draw?

- **CG** : Core Graphics. iOS에서 일반적인 2차원 드로잉을 하기위한 시스템.

- **CGFloat** : 부동소수점 좌표를 나타내는 기본적인 타입. UIView에 그림을 그릴 때 Float이나 Double을 사용하는 것이 아닌, CGFloat를 사용한다. 
- **CGPoint**: 위치 표현. CGFloat 타입 변수 x, y가 들어있는 구조체
- **CGSize**: 크기 표현. CGFloat 타입인 width와 height를 가진 구조체
- **CGRect**: 점과 크기의 조합. CGPoint와 CGSize를 가지고 있는 구조체


### View Coordinate System

- 화면 시작(0,0)은 화면의 왼쪽 "상단"
- 단위는 pixel이 아닌, point이며. Pixels은 디바이스가 그릴 수 있는 최소 단위이며, Points는 coordinate system에서의 단위.
- 픽셀 != 포인트
- 해상도 : 한 포인트당 픽셀(화면을 구성하는 작은 점) 개수로 대부분 2. 1, 3도 있음. 확인은 var contentScaleFactor: CGFloat로.



**bounds**:  각 뷰마다 서로 다른 좌표계를 갖는다. 

**center**: 드로잉하는 뷰의 center가 아닌, 슈퍼뷰의 중심.

**frame**: 슈퍼뷰에서 어디에 있는지를 나타낸다. 해당 뷰의 좌표계가 아닌, 슈퍼뷰에서 바라보는 뷰의 위치와 크기(좌표계).

```swift
var bounds: CGRect

var center: CGPoint

var frame: CGRect
```

-> 헷갈리지 말아라. **<u>frame & center** are where you are. **bounds** is the place you draw.</u> 



### bounds vs frame

![vs](https://user-images.githubusercontent.com/11355455/44649904-38989800-aa20-11e8-8815-7f604e716161.png)

- frame의 높이와 너비가, bounds의 것과 같을 필요 없다. 예를 들어 View B 가 회전하면 frame은 View B를 모두 감싸야하므로 rect가 더 커진다.  

- frame은 드로잉과 상관 없이 슈퍼뷰의 좌표계에서의 위치를 가리킨다. where you are. 

  (드로잉에서 frame과 center는 상관이 없다. 위치를 잡는것과 관련이 있으므로 사용하지 않는다. 이 수업에서 드로잉할 때 frame쓰면 틀린 것~)



### Creating View

```swift
let newView = UIVIew()
// frame은 (0,0,0,0)으로, 아무 크기 없이 좌측 상단에 위치한다.
```



### Custom View

- **when?** 원하는 드로잉, 터치 이벤트, 두손가락 오므리기 등이 필요할 때.

- 드로잉은 ios에 딱 한가지 방법이 있음 => UIView에서 draw(_ rect: CGRect)를 오버라이드 한다.

- NEVER, 직접 draw를 호출해선 안되고 (ios시스템만 가능), 새로 뷰를 드로잉 하고싶다면 이 메소드들을 호출해야한다.

  ```swift
  setNeedsDisplay()
  setNeedsDisplay(_ rect: CGRect) // rect : 최적화를 위한 사각형으로, 해당 부분에 대해서만 처리 가능.
  ```



- drawing context를 받아와 그 안에 그리거나, UIBezierPath 클래스를 불러와 드로잉

- **Core Graphics Concept** (only way to draw for CG)

  1. 컨텍스트 기반이다.

     컨텍스트를 얻는 것엔 여러 방법이 많다.

     UIGraphicsGetCurrentContext()는 swift 의 전역함수로 드로잉할 컨텍스트를 알려준다.

     UIBezierPath는 자동으로 컨텍스트를 얻어온다.

  2. 경로를 만든다. (line to, move to ...)

  3. 성질 설정 (색깔, 선 굵기, 질감, 폰트 ...)

  4. stroke / fill 



### UIColor

- alpha : transparency (0 : 투명, 1 : 반투명)
- 시스템은 겹쳐지는 것들을 위해 비트를 조합할 필요가 없도록 모든 것이 불투명하다고 가정하므로, opaque = false로 설정해주어야 함. (인터페이스빌더에서 가능.)



### Layers

```swift
var layer: CALayer

var cornerRadius: CGFloat
var borderWidth: CGFloat
var borderColor: CGColor?
```

- CGColor는 코어그래픽스에서 쓰는 색깔이다. not UIColor
- CALayer는 UIKit Layer 아래, CGLayer 위에 있음. 코어 애니메이션 레이어의 매커니즘이 이 사이에서 UIKit Layer 아래, CGLayer 위에서 일어나므로 UIColor 구조체 사용이 불가하다.



### Drawing Text

### Fonts

- preferred font : 사용자가 만들었거나 요청한 컨텐츠에 대해서는 선호하는 폰트를 사용한다. 
- system fonts : 버튼 제목 등에는 시스템 폰트를 사용한다.



### Drawing Image

이미지를 서브뷰로 추가해 원할 때 뷰에서 이미지를 드로잉한다.

```swift
var image: UIImage? = UIImage(named: "foo")
```

- Asset.xcassets 에 foo.jpg 파일을 넣는다. 
- 이미지를 찾지 못했을 때 nil을 리턴하기도 하므로 옵셔널
- 파일 시스템에서 이미지를 가져오기도 한다. 



### bounds change?

1. 서브뷰가 있다면, layoutSubviews나 Autolayout을 고려한다.

   - bounds가 바뀐다면 layoutSubviews라는 메시지를 받게된d다. 

     ```swift
     override func layoutSubviews() {
         super.layoutSubviews()
     }
     ```

   - 만약 Autolayout이 있는 경우, Autolayout의 제한조건이 새로운 프레임의 위치를 결정해줄 것이다. 즉, Autolayout를 안쓴 경우 저 메소드를 쓴다.

2. 드로잉 한 것이 있다면 ContentMode에서 새로 드로잉을 할 지 결정한다.

   ```swift
   var contentMode: UIViewContentMode
   ```

   - bounds가 바뀌었을 때 (기기가 회전했을 때 등) iOS는 무조건 새로 그리진 않는다.
     1. 새로 드로잉하지 않고 몇 몇 군데의 bit만 움직인다.
     2. 화면 비율을 고려하지 않고, 비트를 늘이거나 줄여서 새로운 공간에 맞춘다.
     3. 새로 그린다.



## Demo : Enum

```swift
// enum : 고정된 원시값을 각 경우마다 연관지을 수 있다.
// objc의 열거형이 정수형이었기 때문에 수많은 원시값이 하위 호환성을 지원한다.
enum Rank: CustomStringConvertible {
    var description: String
    
    case ace
    case face(String)
    case numeric(Int)
    
    var order: Int {
        switch self {
        case .ace: return 1
        case .numeric(let pips): return pips
        // where 은 가능한 모든 경우의 수를 따지지 않는다.
        case .face(let kind) where kind == "J": return 11
        case .face(let kind) where kind == "Q": return 12
        case .face(let kind) where kind == "K": return 13
        default: return 0
        }
    }
    
    static var all: [Rank] {
        var allRanks = [Rank.ace]
        for pips in 2...10 {
            allRanks.append(Rank.numeric(pips))
        }
        allRanks += [Rank.face("J"), Rank.face("Q"), Rank.face("K")]
        return allRanks
    }
}

// CustomStringConvertible 프로토콜은 콘솔에서 출력할 때 유용함 (description property 선언 필요)
var description: String { return "\(rank)\(suit)" }
    
```

