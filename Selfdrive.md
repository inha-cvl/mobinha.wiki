```mermaid
graph TD
  selfdrive --> manager
  selfdrive --> message
  selfdrive --> car 
  selfdrive --> control
  selfdrive --> perception
  selfdrive --> planning
  selfdrive --> visualize
```

# Manager

# Message

# Car
    .
    ├── dbc
        ├── niro ( 사용 x )
            ├── cankey.py : For successful connection between SCC and CCAN
            └── hyundai_can.dbc : Hyundai NIRO dbc file
        └── ioniq
            └── can.dbc : Hyundai IONIQ5 gateway dbc file
    ├── odometry : ?  
    ├── car.py : 차 종류에 따라 Transceiver를 컨트롤하는 main
    ├── ioniq_transceiver.py : 제어 값들을 받고 실제로 하위 제어기(gateway)에 넘겨주는 Transceiver
    ├── niro_transceiver.py : 제어 값들을 받고 실제로 하위 제어기(gateway)에 넘겨주는 Transceiver
    ├── simulator_transceiver.py : 제어 값들을 받고  Simulator의 Vehicle을 움직이는 Transceiver
    ├── morai_transceiver.py : MORAI시뮬레이터에서 제어 값들을 받고 시스템에서 쓰는 제어 값과 맞춰주는 Transceiver
    ├── lat_test.py : gateway에 can제어 값이 제대로 넘어가는지 테스트 하는 Script
    ├── long_test.py : gateway에 can제어 값이 제대로 넘어가는지 테스트 하는 Script
    └── test_control.py : gateway에 can제어 값이 제대로 넘어가는지 테스트 하는 Script

* [Car](../wiki/selfdrive/car)
* [Transceivers](../wiki/selfdrive/car/transceiver)
* [Tests](../wiki/selfdirve/car/test)

# Control
# Perception
# Planning
# Visualize