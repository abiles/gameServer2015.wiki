## 필자가 말하고 싶었던 것
- 0은 int이고 NULL은 정해지지 않은 타입(어떤 정수 타입, long 등)이다.
- 그러니까 얘들은 애당초 pointer가 아니다.
- 울며겨자먹는 식으로 포인터가 사용 되는 곳에서 0과 NULL을 포인터로 해석할 뿐
- nullptr을 쓰자 

## C++98에서 작동 안할 수 있는 포인터 오버로딩
```C++
   // int와 NULL 그리고 포인터와의 복합적인 사용때문에 
   // 포인터를 매개변수로 하는 오버로딩은 제 역할을 할 수 없었다.  

   void f(int);
   void f(bool);
   void f(void*);

   f(0); // 만약 f(void*)를 부르기 원했다고해도 f(int)가 불린다. 
   f(NULL); // f(void*)를 부르기 원했지만 어떤 일이 일어날지 알 수 없다. 
```

## nullptr을 쓰자

- nullptr은 어떤 하나의 포인터가 아니라 모든 class의 포인터다.
```c++
   // 위의 예에서 C++11의 경우
   f(nullptr) // f(void*)가 불린다.
```
- nullptr은 auto와 함께 쓰이면서 코드 가독성을 높여준다
```c++
   auto result = findRecord();
   
   // 사례1
   if(result == 0) // int인가 ptr인가?

   // 사례2
   if(result == nullptr) // ptr이란 것을 명확하게 알 수 있다.
```

- nullptr을 사용해야 하는 사례
```c++
   // 다음과 같은 함수 3개가 준비되어 있다. 
   int f1(std::shared_ptr<Widget> spw);
   double f2(std::unique_ptr<Widget> upw);
   bool f3(Widget* pw);

  // 뮤텍스 부분을 선언하면 아래와 같다
  std::mutex f1m, f2m, f3m
  using MuxGuard = std::lock_guard<std::mutex>;
  
  ...
  { 
    MuxGuard g(f1m);
    auto reuslt = f1(0); // 실행 가능(1번이라 하자)
  }
  ...

  ...
  { 
    MuxGuard g(f2m);
    auto reuslt = f2(NULL); // 실행 가능(2번)
  }
  ...

  ...
  { 
    MuxGuard g(f3m);
    auto reuslt = f3(nullptr); // 실행 가능(3번)
  }
  ...

  // 아래와 같은 템플릿이 준비 되어 있다.
  template<typename FuncType, typename MuxType, typename PtrType>
  auto lockAndCall(FuncType func, MuxType& mutex,
                   PtrType ptr) -> decltype(func(ptr))
  {
    MuxGuard g(mutex);
    return func(ptr);
  }

  // 함수 호출은 다음과 같다
  auto result1 = lockAndCall(f1, f1m, 0); // 에러 (4번)
  auto result2 = lockAndCall(f2, f2m, NULL); //에러 (5번)
  auto result3 = lockAndCall(f3, f3m, nullptr); // 작동 (6번)
```
### 4번 상황의 에러에 대한 설명
  - 1번 부분과는 다르게 4번은 에러가 난다. 
  - 왜냐하면 1번은 직접 f1의 인자로 0을 전달하면서
  - 컴파일러가 이를 울며겨자먹기로 포인터로 해석할 수 있었다. 
  - 그러나 4번에서는 int로 0이 전달 되면서 f1의 인자로 0이 들어 갈 수 없게 된 것이다

### 5번 상황의 에러에 대한 설명
  - 바로 위와 마찬가지다.
  - NULL은 ptr가 아니기 때문에int 혹은 int 비슷한 타입으로 전달 된다.
  - 따라서 std::unique_ptr<Widget>과 타입이 맞지 않게 된 것이다. 

### 6번의 작동 상황에 대한 설명
  - 결국 템플릿에서 컴파일러가 타입 추론에 혼란을 겪지 않도록 하려면
  - nullptr을 써야 하는 것이다. 

