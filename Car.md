ROSPARAM으로 설정된 Car에 따른 Transceiver를 실행하는 Car의 최상위 실행 모듈

***

### main()
ROSNODE 초기화, Transceiver 클래스 호출 및 동작, Try-Except으로 예외처리
***
### transceiver()
car.py 의 클래스 실행 함수

> Args

> Returns

> Operation Process

mobinha의 시스템의 상태가 OVER 가 될 때 까지 While 반복문이 실행

    1-1. INITIALIZE: ControlMaster와 Transceiver 종류, Timer를 초기화
    1-2. START: ControlMaster를 업데이트 하고, Transceiver의 run() 함수를 Hz에 맞춰 실행
    1-3. OVER: 함수를 종료

***
### init()
Car 초기화 함수

> Args

> Returns

  ControlMaster, Transceiver, Timer
> Operation Process

INITIALIZE 상태일 때 차량, 지도,  ControlMaster, Transceiver, Timer를 설정

    1. 차량과 지도는 ROSPARAM으로 부터 받아옴
    2. 차량과 지도로 CarParams를 초기화 하여 car_param Message를 가져옴
    3. ControlMaster를 초기화
    4-1. 차량의 종류(IONIQ, SIMULATOR, MORAI)에 따라 다른 Transceiver를 가져옴
    4-2. 차량의 종류에 따른 Timer를 가져옴 
    5. ControlMaster, Transceiver, Timer 반환

***
### state_cb(msg)
mobinha 시스템 상태의 토픽의 콜백함수

> Args

msg(String): mobinha 시스템 상태에 대한 문자열 ( INITIALIZE / START / PAUSE / OVER )
> Returns

> Operation Process

시스템 상태를 받아서 private 변수로 할당
