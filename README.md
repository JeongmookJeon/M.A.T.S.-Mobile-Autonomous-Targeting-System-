# M.A.T.S. (Mobile Autonomous Targeting System)

## 프로젝트 개요
* **프로젝트명:** M.A.T.S. (기동형 자율 조준 및 타겟 시스템)
* **주관:** 대한상공회의소 서울기술교육센터 온디바이스 AI 반도체 설계 1기
* **개발 배경:** 현대전에서 저비용 드론을 활용한 비대칭 전력 위협이 증가함에 따라, 무장 전력 및 드론을 조기에 탐지하여 우군의 피해를 최소화하는 안티드론(Anti-Drone) 시스템의 필요성이 대두되었습니다.
* **개발 목표:**
    * 작전 구역 내 적 드론 및 무장 전력의 접근을 실시간으로 즉시 탐지하여 현장 우군 병력의 안전 보호 및 유지를 목표로 합니다.
    * 적 도발 및 이상 징후 발생 시 지휘관이 즉각적으로 인지하고 신속하게 조치할 수 있는 실시간 대응 시스템을 구축합니다.

---

## ⚙️ 시스템 아키텍처 및 데이터 흐름 (Data Flow)

### 1. M.A.T.S Data Flow
![M.A.T.S Data Flow](./img/image_url_1.jpg) <!-- 슬라이드6.jpg가 들어갈 위치 -->

| 모듈 | 상세 동작 설명 |
| :--- | :--- |
| **CAM(320x240)** | 320x240 해상도의 실시간 영상 픽셀 데이터를 시스템에 제공하는 입력 단계입니다. |
| **Drone_Detector** | 카메라 픽셀을 분석해 적/아군 객체를 식별하고, Grid를 생성하여 중앙(Center) 좌표를 산출합니다. |
| **UI_Generator** | 산출된 Center 좌표를 기반으로 점선 바운딩 박스와 텍스트를 구성할 픽셀 좌표를 생성합니다. |
| **UI_Framebuffer** | 생성된 UI 데이터를 압축 저장하고, 이후 CAM 영상 데이터와 결합을 준비합니다. |
| **CAM&UI_MUX** | 카메라 원본 영상과 UI Framebuffer에서 출력된 픽셀 데이터를 멀티플렉싱하여 합성합니다. |
| **Frame_Generator** | 적(빨강)/아(초록) 판별 결과에 맞춘 상태 프레임 및 상태 문구 텍스트를 최종 렌더링합니다. |
| **VGA** | 처리된 결과물을 'ENEMY DETECT !!' 등 최종 경고 화면과 함께 디스플레이로 출력합니다. |

### 2. 전체 Block Diagram
![전체 Block Diagram](./img/image_url_2.jpg) <!-- 슬라이드7.JPG가 들어갈 위치 -->

| 구성 요소 | 상세 동작 설명 |
| :--- | :--- |
| **TOP & Hand Shake** | 각 하드웨어 블록은 VALID 신호를 통한 Hand Shake 방식으로 픽셀 데이터를 동기화하여 전송합니다. |
| **OV7670 Process** | 이미지 센서 제어 및 픽셀 데이터를 추출하여 CAM Framebuffer로 전달합니다. |
| **CAM_Framebuffer** | 카메라로부터 수신한 실시간 영상 데이터를 일시 저장하는 버퍼 역할을 수행합니다. |
| **VGA_DECODER** | VGA 출력 타이밍을 제어하며, 현재 렌더링 중인 Position 정보를 각 모듈에 제공합니다. |
| **UART_Set** | 드론 탐지기에서 산출된 적·아군 정보 및 좌표(Info) 데이터를 외부 PC나 관제 시스템으로 전송합니다. |

---

## 🛠 핵심 모듈 상세 설명

### 1. Drone_Detector (드론 탐지 모듈)
![Drone_Detector Block Diagram](./img/image_url_3.jpg) <!-- 슬라이드9.jpg가 들어갈 위치 -->

| 구성 요소 | 상세 동작 설명 |
| :--- | :--- |
| **동작 원리** | Pixel Data를 분석하여 해당 객체의 Type(적·아)을 식별하고, Pixel Addr을 바탕으로 화면을 Grid로 분할하여 Pixel을 누적함으로써 Grid 위치를 산출합니다. 이후 Type과 Grid Addr을 종합하여 바운딩 박스 크기 및 중앙 좌표(Target W, H / Center X, Y)를 생성해 UI_Generator로 전달합니다. |

![Drone_Detector 모듈 별 동작 설명](./img/image_url_4.jpg) <!-- 슬라이드10.jpg가 들어갈 위치 -->

| 순서 | 모듈명 | 상세 동작 설명 |
| :--- | :--- | :--- |
| **1** | **Classification_Color** | CAM 출력에 따른 Color Data를 분석하여 객체의 적·아 Type을 1차적으로 분류합니다. |
| **2** | **Pixel_Counter** | CAM 출력에 따른 Pixel의 Data를 Count하여 임계값 50을 넘을 경우 '1'로 인식, Grid 생성을 활성화합니다. |
| **3** | **Posit_Size** | 생성된 Grid를 바탕으로 객체의 Bounding Box Outline을 잡고, 이를 기준으로 Center coordinate(중심 좌표)를 추출하여 출력합니다. |

### 2. UI_Generator (UI 생성 모듈)
![UI_Generator Block Diagram](./img/image_url_5.jpg) <!-- 슬라이드11.JPG가 들어갈 위치 -->

| 구성 요소 | 상세 동작 설명 |
| :--- | :--- |
| **동작 원리** | Drone_Detector 모듈로부터 넘겨받은 중심 좌표, 크기, 종류 정보(Target_W, H / Center_X, Y / TYPE)를 입력받아 화면 출력을 위한 Bounding Box Border와 경고 Text 출력 명령(Instruction)을 생성합니다. 생성된 명령을 점선 테두리와 문자에 해당하는 실제 Pixel Coordinate로 변환하여 출력합니다. |

![UI_Generator 모듈 별 동작 설명](./img/image_url_6.jpg) <!-- 슬라이드12.jpg가 들어갈 위치 -->

| 순서 | 모듈명 | 상세 동작 설명 |
| :--- | :--- | :--- |
| **1** | **Detector_input_fifo** | Detector에서 입력되는 데이터를 FIFO 메모리에 임시 저장하여 처리 속도 차이로 인한 Data Loss를 방지합니다. |
| **2** | **Box_coord_calc** | Center Coordinate와 Box Size 데이터를 기반으로 박스의 네 모서리 꼭짓점 좌표를 수학적으로 계산합니다. |
| **3** | **Instruction_generator** | 모서리 좌표를 바탕으로 Bounding Box 테두리와 Text를 출력하기 위한 그리기 명령(Instruction)을 생성합니다. |
| **4** | **Pixel_render** | Instruction을 해독하여 점선 테두리 및 문자를 구성하는 각 점의 Pixel Coordinate 값으로 최종 변환하여 출력합니다. |

### 3. UI_Framebuffer (UI 프레임 버퍼 모듈)
![UI_FrameBuffer Block Diagram](./img/image_url_7.jpg) <!-- 슬라이드13.JPG가 들어갈 위치 -->

| 구성 요소 | 상세 동작 설명 |
| :--- | :--- |
| **동작 원리** | 적·아군 정보 및 UI 좌표를 입력받아 메모리 효율을 위해 12-bit RGB를 2-bit 데이터로 압축 변환하여 Bitmap_BRAM에 저장합니다. 이후 정보에 따라 원본 CAM 영상 또는 UI 오버레이를 선택(SCREEN_MUX)하여 디스플레이로 출력하며, 출력된 픽셀 단위로 데이터를 즉시 초기화(Clear)하여 잔상을 방지합니다. |

![UI_FrameBuffer 모듈 별 동작 설명](./img/image_url_8.jpg) <!-- 슬라이드14.jpg가 들어갈 위치 -->

| 순서 | 모듈명 | 상세 동작 설명 |
| :--- | :--- | :--- |
| **1** | **Ui_Framebuffer** | UI 좌표를 수신하여 디스플레이 해상도에 맞게 변환하고 BRAM에 대한 쓰기(Write) 및 소거(Clear) 제어 신호를 생성합니다. |
| **2** | **Bitmap_Bram** | Dual-Port 영역 구성을 통해 한 포트에서는 UI 데이터(2-bit)를 독립적으로 지속 저장(Write)하고, 다른 포트에서는 디스플레이로 데이터를 제공(Read&Clear)합니다. |
| **3** | **Screen_Mux** | CAM Framebuffer에서 넘어오는 원본 카메라 영상 데이터와 BRAM에서 읽어온 UI 데이터를 결합하여 실시간 12-bit RGB 화면으로 합성합니다. |

---

## ✅ 검증 (Verification)

### 1. UVM 기반 검증 (Drone_Detector)
![Drone_Detector UVM Verification 1](./img/image_url_9.jpg) <!-- 슬라이드21.jpg가 들어갈 위치 -->

| 구성 요소 | 상세 동작 설명 |
| :--- | :--- |
| **UVM_Driver** | Testbench 환경의 Driver로, 16x12 Grid 해상도(실제 320x240 환경)에 맞게 객체 데이터를 주입합니다. |
| **Random Transaction** | 드론 타입(적/아군), 드론 크기(20~60 Pixel), 드론 좌표(320x240 내 임의 위치)를 무작위로 생성하여 100회 주입하는 테스트를 수행합니다. |
| **Driver Log Capture** | 주입된 트랜잭션 정보(`Type=0, Pos=(212,74), Size=39x28`)를 Log로 기록하여 검증의 기준 데이터로 활용합니다. |

![Drone_Detector UVM Verification 2](./img/image_url_10.jpg) <!-- 슬라이드22.jpg가 들어갈 위치 -->

| 구성 요소 | 상세 동작 설명 |
| :--- | :--- |
| **UVM_Monitor** | DUT(Design Under Test)를 거쳐 출력된 Grid X, Y 축 좌표 기준 픽셀 누적치와 계산된 중심(Center) 데이터를 실시간 모니터링합니다. |
| **거리 측정 및 Center 검출** | `X축: 212+74/2=249`, `Y축: 74+21/2=84.5`와 같은 좌표 계산 수식을 통해 최종 검출된 Center 값이 도출되는 과정을 검증합니다. (단위 20Pixel 기준 보정) |
| **Scoreboard Result** | Driver가 주입한 기댓값과 Monitor가 추출한 실제 계산 결과값이 일치하는지 비교 검증하여 Scoreboard에서 `pass_cnt = 100/100` 결과를 확인합니다. |

---

## 🎯 트러블슈팅 및 성능 개선 (Trouble Shooting)

### 1. 객체 인식(탐지) 오류 개선
* **문제점:** 기존 고정된 RGB 모델은 조명 변화에 취약하여 임계값 보정의 한계로 오탐지 및 미탐지가 잦았습니다.
* **해결 방안:** 조도(V)와 분리된 순수 채도(S) 중심의 **HSV 색상 모델**로 알고리즘을 변경하여 외부 환경 변화에도 안정적인 피아식별 성능을 확보했습니다.

### 2. UI 표시 오류 최적화
* **문제점:** 아군 식별 색상 표시 오류 및 화면 동기화 불량 현상 발생.
* **해결 방안:** 카메라 접근 임계값을 재조정하고, UART 통신 데이터 샘플링 주기를 최적화하여 화면 표시 오류를 수정했습니다.

---

## 📈 결론 및 기대 효과
* **신속한 방어 체계 구축:** 미확인 드론 접근 시 실시간 좌표 산출을 통해 자동화된 방공 요격 체계와 연동이 가능합니다.
* **다중 객체 추적 강화:** 공간 분할(Grid) 및 알고리즘 최적화를 통해 영상 노이즈를 감소시키고 추적 정확도를 향상시켰습니다.
* **효율적인 메모리 관리:** Bitmap 방식을 도입하여 12-bit 컬러를 2-bit로 압축, BRAM 메모리 사용량을 획기적으로 절감했습니다.