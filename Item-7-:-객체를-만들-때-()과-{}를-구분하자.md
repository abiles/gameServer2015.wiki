## 등호와 관련된 문제

```C++
   // C++11에서 초기화 하는 방법 

   int x(0);   // 소괄호로 초기화
   int y = 0; // 등호로 초기화
   int z{0};  // 중괄호로 초기화
   int z = {0}; // 기본적인 중괄호 초기화와 같음
```

- 초보 C++ 개발자라면 이제는 등호(=)가 ``대입이 아닌 경우``에 대해서 알아야 한다.

```C++
   Widget W1;       // 생성자 호출
   Widget W2 = W1;  // 대입 아니고 복사 생성자 호출
   w1 = w2;         // 대입, 대입연산자 호출
```

## uniform initialization

### 등장 배경
- C++98에서 개발자가 원하는 초기화가 지원되지 않는 경우가 있었기 때문에
- 이를테면 ``std::vector<int> v`` 를 ``1,2,3``으로 생성과 동시에 초기화 하는 방법
- 다양한 초기화 구문으로 인한 혼란에서 벗어나고, 이전에 다룰수 없었던 초기화까지 다루기 위해 등장
- 책에서는 ``uniform initialization``을 소개된 개념으로, ``braced initialization``을 실행 구문으로 얘기하고 있다. 

### 사용방법
```C++
   // vector의 생성과 동시에 초기화
   std::vector<int> v{1,2,3}; // 1,2,3으로 초기화 되는 vector 객체 v

   // 비상수 멤버에 대한 초기화 
   int x{0}; // 가능
   int y = 0; // 가능
   int z(0); // 불가능

   // 복사 될 수 없는 객체들에 대한 초기화 (예를 들어 우리가 item 40에서 배울 std::atomics)
   std::atomic<int> ai1{0}; // 가능
   std::atomic<int> ai2(0); // 가능
   std::atomic<int> ai3 = 0; // 불가능

  // 따라서 초기화시 {}를 사용하면 고민없이 언제나 초기화 할 수 있다.
```

## 특이사항

### built-in type에 대한 암묵적 축소 변환(implicit narrowing conversion)의 제한

```C++
   // 암묵적 축소 변환이 일어날 수 있는 상황
   double x,y,z;
   ...
   int sum1{x+y+z}; // 컴파일 에러, x+y+z가 int의 표현 범위보다 클 수 있어서
   int sum2(x+y+z); // 가능
   int sum3 = x+y+z; // 가능
```

### C++의 most vexing parse에 {}은 면역이다.

- 먼저 most vexing parse가 무엇인가? (한국말로 해석을 뭐라고해야할지..)

- c++ 컴파일러의 코드 해석 방식에 대한 내용이다.

- c++ 컴파일러는 함수 정의로 해석이 가능하면 무조건 함수 정의로 컴파일러 한다는 것이다. 

- 따라서 다음과 같은 문제가 생길 수 있다. 

```C++
   Widget w1(10);  // 인자 10과 함께 Widget의 생성자 부르기
   Widget w2();    // 의도 = 인자 없이 Widget의 생성자 부르기
                   // 실제 = 인자 없는, Widget를 반환하는 함수 선언

   // 바로 위와 같은 문제를 피하기 위해서 {}을 사용한다.

   Widget w3{};  // 인자 없는 Widget의 생성자 부르기(함수는 {}와 사용할 수 없기 때문에)
```

## {} 초기화 사용의 단점

- 기억이 나는지 모르겠지만 item 2에서 다뤘던 auto의 문제가 어렴풋이 생각날 것이다.
- auto의 문제는 auto x = {1};를 auto가 std::initial_list<int>로 추론하면서 발생했다. 
- auto와 {}의 조합은 문제를 일으킬 수 있다. 

```C++
   class Widget {
   public:
    Widget(int i, bool b); // 1번 생성자라고 하자
    Widget(int i, double d); // 2번 생성자라고 하자
    Widget(std::initializer_list<long double> il); // 3번 생성자라고 하자
    operator float() const;
    ...
   };

   Widget w1(10, true); // 1번 생성자 호출
 
   Widget w2{10, true}; // 10과 true를 long double형으로 바꾸면서 
                        // 3번 생성자 호출(3번 생성자가 없었다면 1번 호출)
 
   Widget w3(10, 5.0);  // 2번 생성자 호출
 
   Widget w4{10, 5.0};  // 10번과 5.0을 long double형으로 바꾸면서
                        // 3번 생성자 호출(3번 생성자가 없었다면 2번 호출)

   Widget w5(w4); // uses parens, calls copy ctor
   Widget w6{w4}; // uses braces, calls
                  // std::initializer_list ctor
                  // (w4 converts to float, and float
                  // converts to long double)

   Widget w7(std::move(w4)); // uses parens, calls move ctor
   Widget w8{std::move(w4)}; // uses braces, calls
                             // std::initializer_list ctor
                             // (for same reason as w6)
```

- 위의 예에서 본 3번 생성자가 다른 형태일 경우 컴파일 에러가 생길 수도 있다.

```C++
   // 축소 변환에 따른 컴파일 에러 
  class Widget {
   public:
    ...
    Widget(std::initial_list<bool> il); // 아까와 다르게 bool을 T의 타입으로 갖는다
    
    ...
   };
   
   Widget w{10, 5.0}; // 컴파일 실패, 축소 변환은 안됨

   // 암묵적 형변환이 불가능한 타입이라면 기본의 
   class Widget {
   public:
    Widget(int i, bool b); // 1번 생성자라고 하자
    Widget(int i, double d); // 2번 생성자라고 하자
    Widget(std::initial_list<std::string> il); // 이번에는 std::string을 T의 타입으로 갖는다
    
    ...
   };

   Widget w{10, 5.0}; // std::string으로의 변환 불가
                      // 이 경우에는 2번 생성자를 호출한다. 
                      // 즉 T타입으로 변환이 안되면 다른 생성자를 찾는다. 
```

## {} 사용의 edge case
```C++
   class Widget {
   public:
     Widget(); // 기본 생성자

     Widget(std::initializer_list<int> il); // initializer_list 생성자
     ...
   };
   
   Widget w1; // 기본생성자가 불린다. 
   Widget w2{}; // 역시 기본생성자가 불린다. 
   Widget w3(); // most vexing parse! 함수가 생성된다.

   Widget w4({}); // empty list로 initializer_list 생성자가 불린다. 
   Widget w5{{}}; // w4와 같다.
```

## std::initializer_list와 vector
```C++
   std::vector<int> v1(10,20); // STL문법에 따라 
                               // 20을 값으로 가지는 10개의 원소가 생성
   std::vector<int> v2{10,20}; // std::initializer_list로 만들어진 원소 2개
                               // 그 값은 각각 10, 20이다.

   // 마지막으로 뒤에 다룰 내용 미리보기
   // 템플릿 함수 안에서 ()와 {}가 쓰이는 상황이 있다. 
   template<typename T, typename ... Ts>
   void doSomeWork(Ts&&...param)
   { 
     // 여기서 어떤 T 객체를 만든다.
   };
   
   // 이 때 호출자가 선택할 수 있는 vector를 쓰는 방식은 두 가지가 될 수 있다. 
   1. T localObject(std::forward<Ts>(Params)...); // 소괄호를 쓰는 경우
   2. T localObject{std::forward<Ts>(Params)...}; // 중괄호를 쓰는 경우

   1 번의 경우 예 :  doSomeWork<std::vector<int>>(10,20); // 원소 10개 생김
   2 번의 경우 예 :  doSomeWork<std::vector<int>>{10,20}; // 원소 2개 생김
  
   // 이를 함수 만드는 사람이 미리 알 수 있는가? -> 알 수 없다. 
   // 오직 호출자만이 알 수 있다. 
   // 그러나 뒤쪽 item 21에서 이 문제를 다루도록 할 것이다. 
```

