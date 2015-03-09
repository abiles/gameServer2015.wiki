#Item 4: 추론 타입을 실제로 알아보기

- item 1,2,3을 통해 알게 된 여러 추론의 내용을 실제로 눈으로 확인하는 방법에 대해 이야기한다. 

## IDE Editors

- 그냥 프로그램이 보여줄 수 있다. 

```c++
const int x = 0;

auto y = x; // IDE님께서 친히 auto는 const int 라 하셨다
auto z = &x; // IDE님께서 친히 auto는 const int& 라 하셨다

// IDE 내부의 컴파일러가 auto의 값을 추론해 준다. 
// 복잡하지 않은 경우에 가능
```

## Compiler 진단술

- 우리가 알고자 하는 type을 컴파일 문제를 발생시키는 방식으로 사용하는 것

- 에러 메세지를 통해서 가시적인 type 정보를 알아낼 수 있다. 

```c++
template<typename T> // 선언만 해놓기
class TD; 

// 객체를 만들어 낼 정의 부분이 없기 때문에 위의 템플릿으로
// 객체를 만들어 내려고 할 때 error가 발생한다. 

// 하나의 예로 
TD<decltype(x)> xType; // <- 이렇게 선언하면

// error: aggregate 'TD<int> xType' has incomplete type and
// cannot be defined <- 이런 error 메세지가 뜨고
// 여기서 x의 타입이 int라는 것을 가시적으로 알 수 있다.
```

