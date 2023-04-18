Car specific code to read states and control actuators

    .
    ├── dbc
        ├── niro ( 사용 x )
            ├── cankey.py : For successful connection between SCC and CCAN
            └── hyundai_can.dbc : Hyundai NIRO dbc file
        └── ioniq
            └── can.dbc : Hyundai IONIQ5 gateway dbc file
    ├── odometry : ?  
    ├── car.py : SCC-CCAN 을 linking을 통한 차량 제어 ( 임시 면허용 )
    
