# WebRTC의 secure origin 문제
 - `Chrome`에서 보안을 위해 신뢰가능한 origin 에서만 navigator.mediaDevices에 접근이 가능하도록 하였다.
 - 해결방법 
  * chrome 실핼할 때 옵션을 준다.
  * window : ` start chrome --user-data-dir=./projecttest/only/profile/dir --unsafely-treat-insecure-origin-as-secure="http://origin" `
***
[출처](https://www.baeldung.com/webrtc)
[출처 - 해결방법](https://stackoverrun.com/ko/q/9417056)