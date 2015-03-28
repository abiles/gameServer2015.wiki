```c++
//nagle 알고리즘

#include <winsock2.h>

// ```

int opt_val = 1; // 내가 변경하고자 하는 opt을 TRUE로 설정할 때 사용

setsockopt(socket // 설정하고자 하는 socket
         , IPPROTO_TCP // 프로토콜 레벨
         , TCP_NODELAY // NAGLE 알고리즘을 사용하지 않겠다
         , (void*)&opt_val // 앞서 1을 넣었으므로 NO_DELAY가 적용된다. 
                           // 0을 넣었다면 NAGLE 알고리즘이 적용
                           // 기본적으로 SOCKET은 NAGLE 알고리즘이 적용되어 있다
         , &opt_len);
```

```c++
rc = WSAAsyncSelect(s, hWnd, wMsg1, FD_READ | FD_WRITE);

rc = WSAAsyncSelect(s, hWnd, wMsg1, FD_READ);
rc = WSAAsyncSelect(s, hWnd, wMsg2, FD_WRITE);
```