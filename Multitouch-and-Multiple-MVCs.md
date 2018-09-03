# Lecture06 - Multitouch and Multiple MVCs

### Demo : PlayingCard 이어서

## CustomView 

- UIView 는 Cocoa Touch 나 UIKit의 서브 클래스다.

- ````swift
  /*
  // Only override draw() if you perform custom drawing.
  // An empty implementation adversely affects performance during animation.
  override func draw(_ rect: CGRect) {
      // Drawing code
  }
  */
  ````

- draw(rect)가 있다면 화면 밖에서 버퍼를 만들어 드로잉을 위한 준비를 한다. 

- draw(rect)가 없는 것? 

   ex. UIStackView - 모든 드로잉을 쌓여있는 뷰에서 한다. 즉, draw(rect)가 없다.



### Draw

**Draw 방법**
1. GetCurrentContext
2. UIBezierPath() : 객체로 만들기때문에 set 과정 필요없고, 정보가 객체에 그대로 남아있다.

````swift
override func draw(_ rect: CGRect) {
    if let context = UIGraphicsGetCurrentContext() {
        context.addArc(center: CGPoint(x: bounds.midX, y: bounds.midY), radius: 100.0, startAngle: 0, endAngle: 2*CGFloat.pi, clockwise: true)
        context.setLineWidth(5.0)
        UIColor.green.setFill()
        UIColor.red.setStroke()
        context.strokePath()
        context.fillPath()
    }

    let path = UIBezierPath()
    path.addArc(withCenter: CGPoint(x: bounds.midX, y: bounds.midY), radius: 100.0, startAngle: 0, endAngle: 2*CGFloat.pi, clockwise: true)
    path.lineWidth = 5.0
    UIColor.green.setFill()
    UIColor.red.setStroke()
    path.stroke()
}
````



- Content Mode: Scale To Fill : 뷰의 경계가 바뀔 때, 기본 설정으로 비트를 새 크기에 맞춰 늘이거나 줄인다.
- Redraw : 다시 그리므로 원을 그려두고 회전해도 원이 됨.



### 카드 만들기

<img width="200" src="https://user-images.githubusercontent.com/11355455/44712033-d3f63f80-aaea-11e8-9dc4-e3128b1a01f6.png">

````swift
override func draw(_ rect: CGRect) {
    let roundedRect = UIBezierPath(roundedRect: bounds, cornerRadius: 16.0)
    roundedRect.addClip() // 나머지가 잘려나감.
    UIColor.white.setFill()
    roundedRect.fill()
}
````



- setNeedsDisplay() : draw rect 가 호출된다. 직접 호출할 수 없으므로 시스템에게 뭔가를 보여줘야한다고 알리는 것.
- setNeedsLayout(): 서브뷰를 재배치함. 만약 서브뷰들이 배치될 필요가 없거나 rank 변동에 영향을 받지 않는다면, 굳이 할 필요 없음.

````swift
var rank: Int = 5 { didSet { setNeedsDisplay(); setNeedsLayout() } }
var suit: String = "♥️" { didSet { setNeedsDisplay(); setNeedsLayout() } }
var isFaceUp: Bool = true { didSet { setNeedsDisplay(); setNeedsLayout() } }
````



- 완전히 초기화되기 전까지는 스스로에게 메소드를 호출할 수 없다. 따라서 lazy 키워드를 사용한다. 

````swift
private lazy var upperLeftCornelLabel = createCornerLabel()
private lazy var lowerRightCornerLabel = createCornerLabel() 
````



- 레이블 초기화 방법

```` swift
private func createCornerLabel() -> UILabel {
    let label = UILabel()
	// 1. 초기값이 1. 5만 보이고 하트가 안보이므로 0으로 셋팅. 0은 줄 수를 원하는 대로 쓸 수 있음을 뜻함.
    label.numberOfLines = 0
    // 2. 서브뷰로 추가해야 드로잉 할 수 있음
    addSubview(label)
    return label
}
````



- 위치 설정

````swift
// 카드 위치 셋팅
// 경계가 바뀔 때마다 해줘야 하는 코드
override func layoutSubviews() {
    super.layoutSubviews()
    // UIView는 오토 레이아웃을 이용해서 서브뷰를 배치한다. 
    // 우리가 아닌 시스템이 호출하며, 우리가 하고싶다면 setNeedsLayout()을 사용한다.
}
````



- UIView에서는 frame이 위치와 경계를 설정한다.
- isHidden의 좋은 예시

````swift
// 카드 label 크기 조절
private func configureCornerLabel(_ label: UILabel) {
    label.attributedText = cornerString
    // 레이블의 너비가 설정되어 있었다면, sizeToFit()을 써도 너비는 그대로 두고 높이만 변화하므로, 설정을 지운다.
    label.frame.size = CGSize.zero
    // 레이블의 크기를 내용에 맞춰준다.
    label.sizeToFit()
    // 뒷면인 경우, 레이블은 숨겨진다. 서브뷰 리스트에도 있고, 원래 위치에도 남으며 그냥 숨기는 것.
    label.isHidden = !isFaceUp
}
````



- **transform** : affine 아핀 변환. 크기, 평행이동, 회전을 나타냄. 비트 단위의 변환이며, 크기를 키우면 끝처리가 부드럽게 보이지 않을 수 있음. 
- **traitCollectionDidChange**

````swift
// 폰 설정이 바뀌었을 때 호출된다. 회전, 가로모드, 폰트 크기 등 드로잉을 조절하는 특성이 바뀌면 드로잉을 다시 하도록 설정한다.
override func traitCollectionDidChange(_ previousTraitCollection: UITraitCollection?) {
    setNeedsDisplay()
    setNeedsLayout()
}
````




- **constraints**

  스토리보드에서 오토레이아웃 설정 시 Safe Area가 추가되었음. 

  Safe Area - 다른 뷰에 영향을 주거나 오버라이드 하지 않고 드로잉 할 수 있는 영역. ex 아이폰 X의 노치영역

- **priority**
  constraints의 우선순위 



- **@IBDesignable** : 커스텀 뷰를 컴파일하면 실시간으로 인터페이스 빌더에서 확인 가능.

````swift
@IBDesignable
class PlayingCardView: UIView {
````

- **@IBInspectable** : 인스펙터의 확장

````swift
@IBInspectable
var rank: Int = 11 { didSet { setNeedsDisplay(); setNeedsLayout() } }
````

![image](https://user-images.githubusercontent.com/11355455/44956727-8d964b80-af03-11e8-8776-fc582c977e62.png)





## Gestures

- **UIGestureRecognizer** : iOS가 나타내는 모든 제스처. 추상클래스로, 모든 제스처를 인식할 순 없지만 서브 클래스를 이용하면 가능하다.
- 뷰는 제스처인식자를 원하는 만큼 가질 수 있다. 동시에 20개의 서로 다른 제스처를 인식해도 문제 없다. 
- 이동제스처가 발생한 경우 handler(pan메소드)가 호출된다.



### 제스처를 추가하는 방법

1. recognize : 뷰에게 제스처를 인식해달라고 부탁한다. (대부분 컨트롤러 사용) 
2. handle : 제스처를 처리한다. (컨트롤러가 영향을 준다, 보이는 방식만 영향준다면 뷰가 처리하기도 한다.)



![2018-09-03 11 53 26](https://user-images.githubusercontent.com/11355455/44965354-08954b80-af70-11e8-9bca-4998ca7e8392.png)

- @IBOulet 
  이동제스처를 인식했으면 하는 뷰에 아울렛 설정자의 didSet을 사용한다.
  (iOS가 이동제스처의 아울렛을 묶어서 뷰에 전달할 때 아울렛의 didSet이 호출된다.)
- UIGestureRecornizer() 
  UIPanGestureRecornizer() 를 사용해 UIGestureRecornizer()를 만든다.
- target
  처리했으면 하는 객체를 가리키는 target. 주로 컨트롤러나 뷰 자신이다. (여기선 컨트롤러. self)
- action
  이동 제스처를 인식하기 시작했을 때 action의 메소드가 호출된다.
- addGestureRecognizer()
  호출하여 뷰에게 인식해달라고 요청한다.



### UIPanGestureRecognizer 가 제공하는 세 가지 메소드

- translation : 인식이 시작되는 포인트
- velocity : 이동 속도
- setTranslation : 이동 초기화해서 마지막포인트에서 얼만큼 움직였는지



### state information

- 핸들러는 상태가 바뀔 때 마다 계속 호출된다.
- 연속제스처 : .possible : 인식 / .began : 시작 / .changed : 계속 움직임 / .ended : 끝 
- 불연속제스처 : .ended / .recognize  (ex. 스와이프는 불연속제스처라서 changed를 얻을 수 없다.)
- .failed : 탭과 이동이 동시발생한 경우, 아닌 하나가 fail 처리 
- .cancelled : 뭔가 시작해서 드래그&드롭 해버리면 취소되는 경우.



### Gestures

- UIPinchGestureRecognizer : 확대/축소
- UIRotationGestureRecognizer : 회전
- UISwipeGestureRecognizer : 스와이프. 불연속 제스처
  direction / numberOfTouchesRequired : 스와이프는 다른 제스처와 달라서 방향과 터치되는 손가락 수를 따로 정해두어야 한다.
  스와이프가 일어나면 .ended가 얻어진다. 핸들러는 .ended와 함께 호출된다.
- UITapGestureRecognizer : 탭. 불연속 제스처
- UILongPressRecognizer : 롱프레스. 연속 제스처 (꾹 누르는 와중에 움직일 수도 있음.)



### Demo : Swipe & Tap 

- target-action 매커니즘이  Objective-C 위에 만들어졌기 때문에, @objc 어노테이션이 붙어야 함.

````swift
@IBOutlet var playingCardView: PlayingCardView! {
    didSet {
        // 이 카드를 뒤집을 때 스와이프를 사용하는데, 모델에 영향을 주므로 컨트롤러가 처리해야 한다. 즉 target은 self.
        let swipe = UISwipeGestureRecognizer(target: self, action: #selector(nextCard))
        swipe.direction = [.left, .right]
        playingCardView.addGestureRecognizer(swipe)
    }
}

@objc func nextCard() {
    if let card = deck.draw() {
        // 변형을 위해 컨트롤러가 해야하는 일
        playingCardView.rank = card.rank.order
        playingCardView.suit = card.suit.rawValue
    }
}
````