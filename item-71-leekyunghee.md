# 필요 없는 검사 예외 사용은 피하라 
https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcCoRfv%2FbtqyGd7HANT%2FTNQPOSMBCCunOdqH2DikaK%2Fimg.png

* JAVA의 예외처리 Class들의 상속체계이다. 가장 super 위치에 Throwable 이 자리 잡고 (있다. 그렇다 모든 예외 처리 Class의 super base이다. 모든 예외나 에러가 이 Class로부터 파생이 된다. 
* 이를 상속받은 Exception과 Error가 존재한다. Error 시스템적인 예외를 의미한다. 해서 Effective JAVA와 같은 책에서는 이 클래스를 개발자가 상속받지도 잡지도(catch사용) 말라한다.