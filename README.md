# Smart Window — Final Capstone Snapshot

센서 데이터를 조회하는 Node.js 서버, 웹 화면, Raspberry Pi용 Flask·직렬 통신 코드를 보관한 캡스톤 작업본입니다.

## 파일 구성

| 위치 | 역할 |
| --- | --- |
| [server/server.js](server/server.js) | Express 서버, 정적 파일 제공, MySQL 조회 |
| [index.html](index.html), [index.css](index.css), [index.js](index.js) | 웹 화면 |
| [flask_server.py](flask_server.py) | Raspberry Pi의 창문 상태·모터 제어 API |
| [usb_serial_class.py](usb_serial_class.py) | 직렬 통신 처리 |
| [db.py](db.py) | DB 관련 코드 |

## Node.js 서버

Node.js와 npm을 설치하고, `server/server.js`의 MySQL 설정과 테이블을 먼저 준비합니다. 서버는 시작 시 DB 연결을 확인합니다.

```sh
npm ci
npm start
```

기본 서버 포트는 `8080`입니다.

## Raspberry Pi 구성

`flask_server.py`는 Flask, PyMySQL과 하드웨어용 `if_mt_control_class.WindowControl`을 사용합니다. `if_mt_control_class.py`는 이 저장소에 포함되어 있지 않으므로 원래 하드웨어 구성에서 준비해야 합니다. DB 스키마, GPIO·모터 설정도 장비와 일치해야 합니다.

소스 구성과 개발 이력 전체는 [IoT 스마트 창문 저장소](https://github.com/0dina/IoT_Indoor_Environment_Control_System_Using_Solar-MPPT)에서 함께 확인할 수 있습니다.
