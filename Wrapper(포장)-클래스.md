### 포장 클래스 (p198)
자바는 기본 타입(byte, char, short, int, long, float, double, boolean)의 값을 갖는 객체를 생성할 수 있다. 이런 객체를 포장(Wrapper) 객체라고 하는데, 그 이유는 기본 타입의 값을 내부에 두고 포장하기 때문이다.  
* 포장 객체의 특징
> 포장하고 있는 기본 타입 값은 외부에서 변경할 수 없다  
``` 만약 내부의 값을 변경하고 싶다면 새로운 포장 객체를 만들어야 한다. ```   

포장 객체는 주로 컬렉션 프레임워크에서 기본 타입 값을 객체로 생성해서 관리할 때 사용된다.  
| 기본 타입 | 포장 클래스 |
|:--------:|:-----------:|
| byte | Byte |
| char | Character |
| short | Short |
| int | Integer |
| long | Long |
| float | Float |
| double | Double |
| boolean | Boolean |  
***
### Boxing & Unboxing  
기본 타입의 값을 포장 객체로 만드는 과정을 박싱이라고 하고, 반대로 포장 객체에서 기본 타입의 값을 얻어내는 과정을 언박싱이라고 한다.  

생성자를 이용하지 않아도 각 포장 클래스마다 가지고 있는 정적 valueOf() 메소드를 사용할 수도 있다.  

[Boxing&Unboxing 사용 이유](https://ammff.tistory.com/20) 

