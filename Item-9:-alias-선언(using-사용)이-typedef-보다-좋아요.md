## alias declaration 소개
```c++
  // 손목 터널 증후군을 만나지 않기 위해서라도
  // typedef를 써주는게 미덕이다
  typedef std::unique<<std::unordered_map<std::string, std::string>> 
  UPtrMapSS;
  
  // typedef는 c++98 스타일
  // using은 c++11 스타일
  // 둘은 의미하는 바가 같다.
  using UPtrMapSS = std::unique<<std::unordered_map<std::stirng, std::string>>;
```

## alias declaration 사용시 장점
### 함수포인터가 포함될 때 이해하기 쉽다
```c++
  typedef void(*FP)(int, const std::string&); 
  using FP = void (*)(int, const std::string&);

  // 같은 FP도 위치에 따라 이해하기 쉬운 쪽이 있다. 
```

### alias templates
```c++
  // 템플릿을 표현 할 때 using은 typedef보다 쉽다.

  // typedef를 사용하는 경우
  template<typename T>
  struct MyAllocList{
   typedef std::list<T, MyAlloc<T>> type;
  };
  //typedef로 정의한 타입 사용시
  MyAllocList<Widget>::type lw;

  // using을 사용하는 경우
  template<typename T>
  using MyAllocList = std::list<T, MyAlloc<T>>;
  // using으로 정의한 타입 사용시
  MyAllocList<Widget> lw;

```

- 클래스에서 _dependent type_을 정의할 때의 예
```c++
  // typedef를 쓰는 경우 
  template<typename T>
  class Widget {
  private:
   typename MyAllocList<T>::type list; // typename에 대한 설명은 아래에
   ...
  }

  // c++에는 T에 의해서 정해지는 타입을 dependent type이라고 한다. 
  // c++에서는 이 dependent 타입의 경우 typename을 앞에 붙여주게 했다. 
  // 규칙이다.

  // using을 쓰는 경우
  template<typename T>
  class Widget {
  private:
   MyAllocList<T> list; // no "typename", no "::type"
   ...
  };
  // MyAllocList<T>는 typedef의 예에서처럼 의존 타입으로 보인다. 
  // 하지만 그건 우리한테만 그렇고 컴파일러는 그렇게 생각하지 않는다. 
  // 컴파일러는 MyAllocList<T>가 타입의 이름이 확실하다는 것을 안다. 
  // alias declaration은 타입 지정에만 쓰이기 때문이다. 
  // 따라서 typename이라는 지정자는 쓰이지 않아도 된다. 
```

### type_traits
- 템플릿에 사용되는 T에 대해서 const를 붙이거나 참조를 붙이고 싶을 때
- 혹은 떼고 싶을 때 사용하는 tool이 있다. 
```c++
  // type_traits
  std::remove_const<T>::type // C++11: const T → T
  std::remove_const_t<T> // C++14 equivalent

  std::remove_reference<T>::type // C++11: T&/T&& → T
  std::remove_reference_t<T> // C++14 equivalent

  std::add_lvalue_reference<T>::type // C++11: T → T&
  std::add_lvalue_reference_t<T> // C++14 equivalent

  // C++11과 C++14의 사용법이 다르다. 
  // C++11은 내부적으로 typedef를 사용하고 있기 때문이다. 
  // 사용법만 알아두자

  // 그리고 C++11에서 C++14처럼 사용하고 싶다면 아래와 같이 하자
  template <class T>
  using remove_const_t = typename remove_const<T>::type;

  template <class T>
  using remove_reference_t = typename remove_reference<T>::type;
```