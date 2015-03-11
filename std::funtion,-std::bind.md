# std::function

- msdn에 나와 있는 std::function에 대한 소개글 Wrapper for a callable object.

- callable object를 감싸 주는 녀석.

- callable object는 무엇일까? 

- 한국말로는 함수 호출성 개체. 

- 함수 호출성 개체의 종류

	1. 함수포인터
	2. lambda 함수
	3. std::bind 반환 값
	4. 함수 객체
	5. 멤버 함수 포인터

- std::function 그래서  '어떤 함수가 가진 시그니처와 호환되는 시그니처를 갖는 함수 호출성 개체의 표현을 

  가능하게 해주는 템플릿이 된다. 

- 위의 함수 호출성 개체가 매개 변수로 사용될 때 std::function이 대신 사용될 수 있다. 

- 또 함수 호출성 개체를 받는 변수를 선언 할 때 std::function을 사용할 수 있다. 

- std::function이 좋은 점은 그 범용성 때문인데, 예와 함께 살펴 보겠다.

```c++
     void registerCallback(std::string (int)); // 콜백 함수를 등록하는 함수
                                               // 반환 값이 std::string이고 매개변수가 int인 함수를 받는다

     // std::function을 쓰면
     void registerCallback(std::function<std::string (int)> func);
               // std::string으로 암시적 형변환 될 수 있는 타입이면서  
               // 반환 값이 int로 암시적 형변환 될 수 있는 타입이면 호환 가능
``` 


# std::bind

- msdn의 설명에 따르면 다음과 같다 ''Binds arguments to a callable object.''

- std::bind는 함수 객체를 반환 한다. 

- 즉 임의의 함수, 함수 포인터, 함수 객체, 멤버 함수를 함수 객체로 만들 수 있다. 

- std::bind는 말 그대로 묶는다. 위의 callable object들을 인자가 결정된 상태로 만들어 줄 수 있다. 

```C++
   int f(int a, int b)
   {
   	return a + b;
   }
  
   int _tmain(int argc, _TCHAR* argv[])
   {
	std::tr1::function < int > ;
	auto bindFunction = std::bind(f, 1, std::placeholders::_1);
	// 함수 f는 2개의 int를 매개변수로 가지고 있다. 
        // bind를 통해서 1을 전달 했기 때문에 f(1, 미정의 변수)의 상태가 된 것이다. 
        // 이 때 palceholder::_N은 bind로 묶인 함수를 실제로 사용하게 될 때 인자의 위치가 N인 녀석을
        // 함수 f의 두 번째 위치로 넣어주겠다는 것이다. 
        // 아래의 예에서 다시 설명 한다. 

        std::cout << "input 3 to bindFuntion =" << bindFunction(3) << std::endl;
        // 결과는 input 3 to bindFunction =  4
        // f(1, 미정의 인자) 였던 함수는 f(1,3)의 함수가 된다. 아까 함수 f와 palceholder::_1를
        // bind 했으므로 bindFunction의 첫 번째 인자인 (3)이 미정의 인자 자리로 들어 갈 수 있는 것이다. 

	return 0;
   }
```

