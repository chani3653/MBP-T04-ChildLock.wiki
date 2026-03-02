# UsecaseDiagram
 
![KakaoTalk_20260302_155813068_03](https://github.com/user-attachments/assets/9b4251ad-bec7-437e-b921-a77834936d3a)

***

<img width="1718" height="1331" alt="uml_diagram-페이지-11 drawio" src="https://github.com/user-attachments/assets/e15f71dc-2893-4118-9255-3d0b562e2a89" />

***

## UC-001: 도어 잠금/해제 제어 (ECL) — Main Success Scenario
**관련 요구사항:** [REQ-F001], [REQ-NF003], [REQ-NF004], (연계) [REQ-F005], [REQ-F012]

### 개요
운전자가 운전석 차일드락 버튼을 1회 누르면 BCM/IBU(ECLController)가 현재 잠금 상태를 확인한 뒤 후측 도어(좌/우) 잠금/해제 명령을 CAN으로 전달하고, 각 도어 DCU가 래치 액추에이터를 구동하여 상태를 변경한다. 변경 결과는 클러스터/HUD에 표시된다.

### 선행 조건
- 차량 전원이 ON(IGN ON) 상태이다.
- BCM/IBU, CAN 통신, 후측 도어 DCU, 클러스터 표시 기능이 정상 동작한다.

### 기본 흐름 (Basic Flow)
1. 운전자가 차일드락 버튼을 1회 누른다.  
2. DriverButtonIF가 ECLController(BCM/IBU)에 `buttonPressed(toggle_signal)`을 전달한다.  
3. ECLController는 LockState에 `getCurrentState()`로 현재 상태를 조회한다.  
4. LockState는 `currentState(UNLOCKED/LOCKED)`를 반환한다.  
5. ECLController는 토글 로직으로 목표 상태를 결정한다.  
6. ECLController는 CANBusIF에 `sendCommand(LOCK/UNLOCK, target=LEFT+RIGHT)`를 전송한다.  
7. CANBusIF는 좌측 도어 DCU에 `actuateLatch(LOCK/UNLOCK, doorLeft)`를 전달한다.  
8. CANBusIF는 우측 도어 DCU에 `actuateLatch(LOCK/UNLOCK, doorRight)`를 전달한다.  
9. 각 도어 DCU는 래치 액추에이터를 기계적으로 구동한다.  
10. 좌측 DCU는 `ACK(left_OK)`를 반환한다.  
11. 우측 DCU는 `ACK(right_OK)`를 반환한다.  
12. CANBusIF는 `doorACK(left_OK, right_OK)`를 ECLController에 전달한다.  
13. ECLController는 LockState에 `updateState(newState)`로 상태를 갱신한다.  
14. ECLController는 ClusterIF에 `displayStatus(state, indicator=ON/OFF)`를 호출한다.  
15. 클러스터는 표시등 및 메시지를 출력한다.

### 대안 흐름 (Alternative Flow)
**EF-001.1 시스템 OFF**
1. 조작 불가 상태로 판단된다.  
2. 입력을 무시한다.  
3. 클러스터에 “조작 불가” 메시지를 3초 표시한다.  

**EF-001.2 DCU ACK 미수신**
1. 좌/우 도어 DCU로부터 응답이 없다.  
2. BCM/IBU는 DTC를 기록한다.  
3. 클러스터에 “차일드락 시스템 점검 요망” 표시한다.  

**EF-001.3 액추에이터 걸림(Jamming)**
1. 도어 DCU가 과전류/과토크를 감지한다.  
2. NACK를 반환한다.  
3. BCM/IBU가 오류를 기록하고 경고 표시한다.  

### 사후 조건
- 성공 시: 도어 잠금 상태가 변경되고 표시와 실제 상태가 일치한다.  
- 실패 시: 상태 변경이 보장되지 않으며 DTC가 기록된다.

![KakaoTalk_20260302_155813068](https://github.com/user-attachments/assets/6e1b7d28-c056-4da7-9857-e820ccdba5d3)

### Failure Mode
- **상황 A**: 주행 중(속도 > 3km/h)인데 실수로 차일드 락 해제 버튼이 눌린다면?
- **상황 B**: 버튼이 물리적으로 고착(Stuck)되어 토글 신호가 계속 발생한다면?
- **상황 C**: CAN 통신이 끊겨서 DCU로부터 ACK를 못 받는다면?
- **상황 D**: 액추에이터가 기계적으로 걸려서(Jamming) 래치가 동작하지 않는다면?
- **상황 E**: 시동 OFF 후 3분이 지났는데 운전자가 버튼을 누른다면?

| UC | 위험 시나리오 | Failure Mode | 상세 설명 | 대응 방안 (Safety Design) |
|---|---|---|---|---|
| 도어 잠금/해제 | 상황 A | Unintended Operation (의도치 않은 해제) | 주행 중(3km/h 이상)인데 의도치않게 잠금이 해제됨 | 속도 센서 값을 체크하여 주행 중 해제 명령 무시 로직 추가 (Step 4 토글 로직 앞에 Guard 조건 삽입) |
| 도어 잠금/해제 | 상황 B | Button Stuck (버튼 고착) | 버튼이 눌린 채 고착되어 반복 토글 신호가 연속 발생 | 디바운싱 처리(최소 300ms 간격) + 연속 5회 이상 입력 시 입력 무시 및 DTC 기록 |
| 도어 잠금/해제 | 상황 C | Loss of Communication (CAN 통신 두절) | 양쪽 DCU ACK 미수신 — CAN 버스 단선 또는 ECU 무응답 | DTC 기록 + 클러스터 "차일드락 시스템 점검 요망" 경고. **Fail-Safe: 현재 잠금 상태 그대로 유지** |
| 도어 잠금/해제 | 상황 D | Mechanical Jamming (기계적 걸림) | 액추에이터 과전류 감지 — 래치 물리적 걸림 | DCU: 모터 즉시 정지 + NACK+오류코드 회신 → BCM/IBU DTC 기록, 클러스터 경고 |
| 도어 잠금/해제 | 상황 E | Out-of-Time Operation (시간 초과 조작) | 시동 OFF 후 3분 초과 상태에서 버튼 입력 발생 | BCM/IBU가 버튼 입력 Discard. 클러스터에 "조작 불가" 메시지 3초간 표시 |

<img width="1771" height="2302" alt="uml_diagram-UC-001 도어 잠금_해제 drawio" src="https://github.com/user-attachments/assets/839c3f07-99f5-49ea-8abd-74ad7a99fcd9" />

---

## UC-002: 충돌 시 비상 해제 (Emergency Unlock) — Main Success Scenario
**관련 요구사항:** [REQ-F004], (연계) [REQ-F003], [REQ-F012], [REQ-NF001]

### 개요
에어백 ECU가 충돌 이벤트를 감지하면 BCM/IBU(EmergencyController)가 후측 도어 잠금 상태를 확인하고 비상 해제 명령을 CAN으로 전송하여 좌/우 도어 DCU가 래치를 강제 해제한다.

### 선행 조건
- 에어백 ECU 충돌 감지 신호가 유효하다.  
- BCM/IBU 및 CAN 통신 경로가 사용 가능하다.  

### 기본 흐름 (Basic Flow)
1. Airbag ECU가 `broadcastCrashEvent(airbagDeployed=true)`를 발생시킨다.  
2. EmergencyController가 충돌을 감지한다.  
3. `storeCrashInfo()`로 충돌 정보를 저장한다.  
4. `getCurrentState()`로 잠금 상태를 조회한다.  
5. 잠금 상태일 경우 Emergency Unlock 명령을 생성한다.  
6. `sendEmergencyUnlock(PRIORITY=HIGHEST, target=ALL_REAR)` 전송한다.  
7. 좌측 DCU에 `forceUnlatch(doorLeft)` 전달한다.  
8. 우측 DCU에 `forceUnlatch(doorRight)` 전달한다.  
9. 도어 DCU는 래치를 강제 해제한다.  
10. `ACK(UNLOCKED)`를 반환한다.  
11. LockState를 `EMERGENCY_RELEASED`로 갱신한다.  

### 대안 흐름 (Alternative Flow)
**AF-002.1 CAN 단선**
- Airbag ECU가 직접 신호로 도어 DCU 해제를 시도한다.

**AF-002.2 경미한 충돌**
- 5~20초 지연 후 비상 해제 수행한다.

### 예외 흐름 (Exception Flow)
**EF-002.1 액추에이터 파손**
- 해제 실패 → 구조 요청(eCall) 수행

**EF-002.2 전자 경로 실패**
- 기계식 비상 레버 사용 (Out-of-Scope)

### 사후 조건
- 성공 시: 후측 도어가 비상 해제 상태가 된다.

### Failure Mode
- **상황 A**: 충돌로 CAN 버스가 단선되거나 BCM/IBU가 무응답이라면?
- **상황 B**: 심각한 충돌 직후 즉시 도어를 열면 2차 충돌로 탑승자가 방출될 위험이 있다면?
- **상황 C**: 충돌 충격으로 도어 액추에이터 자체가 물리적으로 파손되었다면?
- **상황 D**: CAN 통신과 아날로그 백업 경로 모두 두절되었다면?

![KakaoTalk_20260302_155813068_01](https://github.com/user-attachments/assets/21d10646-abd1-455c-ad61-d53b791fd9ae)

| UC | 위험 시나리오 | Failure Mode | 상세 설명 | 대응 방안 (Safety Design) |
|---|---|---|---|---|
| 충돌 시 비상 해제 | 상황 A | CAN Bus Failure + ECU 무응답 | CAN 단선으로 BCM→DCU 명령 전달 불가, BCM/IBU 전원 상실 | Redundant Path: 에어백 ECU → 아날로그 펄스(+방향)를 직접 DCU에 전송하여 강제 해제 (Continental 특허 US9334681B2) |
| 충돌 시 비상 해제 | 상황 B | Secondary Crash Risk (2차 충돌 위험) | 심각한 충돌 직후 즉시 해제 시 후속 차량에 의한 탑승자 방출 위험 | BCM/IBU가 가속도 센서 데이터 기반 **5~20초 지연** 후 해제 명령 전송 (Continental 특허 기반) |
| 충돌 시 비상 해제 | 상황 C | Actuator Physical Damage (물리적 파손) | 충돌 충격으로 액추에이터 파손 — 전기적 해제 불가 | DCU NACK → BCM/IBU가 eCall에 "도어 해제 실패" 정보 포함하여 **긴급 구조 요청** |
| 충돌 시 비상 해제 | 상황 D | Total Communication Loss (전 경로 두절) | CAN + 아날로그 하드와이어 모두 두절 | 탑승자가 **수동 비상 해제 레버(기계식)** 사용 (Out-of-Scope: SW 범위 밖, 기구 설계 영역) |

<img width="1740" height="2152" alt="uml_diagram-UC-002 충돌 시 비상 해제 drawio" src="https://github.com/user-attachments/assets/8e96ecc4-0c22-4603-8380-5514bff7a52a" />

---

## UC-003: 후석 탑승자 감지 경고 (ROA) — Main Success Scenario
**관련 요구사항:** [REQ-F008]~[REQ-F011], [REQ-NF005], (연계) [REQ-F012]

### 개요
차량 시동 OFF 후 잠금 상태에서 ROA 레이더가 미세 움직임과 호흡을 감지하여 탑승자를 판단하고 단계적 경고(클러스터 → 경적/비상등 → 모바일 알림)를 수행한다.

### 선행 조건
- 시동 OFF + 차량 잠금 상태
- ROA 레이더 및 경고 장치 정상 동작

### 기본 흐름 (Basic Flow)
1. `startDetectionMode()` 수행  
2. `activateRadar(57~66GHz)` 실행  
3. 모니터링 루프 시작 (ICE 24h / EV 약 10min)  
4. `rawSignal(breathAmplitude, bodyMotion)` 수신  
5. FFT 및 필터링 처리  
6. `occupantDetected(confidence=HIGH)` 판정  
7. `storeDetection()`으로 결과 저장  
8. 1차 경고: 클러스터에 “뒷좌석 탑승자 확인” 표시  
9. 조치 없으면 2차 경고 진입  
10. 경적 + 비상등 작동(25초)  
11. 모바일 알림(SMS/PUSH) 전송  
12. 반복 모니터링 수행  

### 대안 흐름 (Alternative Flow)
**AF-003.1 운전자 즉시 대응**
- 도어 열림/잠금 해제 시 경고 종료

### 예외 흐름 (Exception Flow)
**EF-003.1 센서 자가진단 실패**
- DTC 기록 후 시스템 비활성화

**EF-003.2 통신 실패**
- 모바일 알림 실패 시 차량 경고만 반복

**EF-003.3 배터리 저전압(EV)**
- 마지막 2차 경고 1회 후 종료

### 사후 조건
- 성공 시: 단계적 경고 수행 및 감지 기록 저장
- 실패 시: 경고 제한 및 DTC 기록

### Failure Mode

- **상황 A**: ROA 레이더 센서가 자가진단에서 실패한다면?
- **상황 B**: 탑승자(특히 체격이 작은 유아)가 있는데 레이더가 감지하지 못한다면?
- **상황 C**: 블루링크/Kia Connect 서버와 통신이 안 되어 SMS/PUSH를 보낼 수 없다면?
- **상황 D**: EV 차량에서 보조 배터리가 고갈되어 ROA 모니터링을 지속할 수 없다면?
- **상황 E**: 하차하려는데 뒤에서 자전거가 오고 있다면? (하차 안전 보조)

![KakaoTalk_20260302_155813068_02](https://github.com/user-attachments/assets/7fe49b99-cc5c-40d8-8fb1-986e189641fb)

| UC | 위험 시나리오 | Failure Mode | 상세 설명 | 대응 방안 (Safety Design) |
|---|---|---|---|---|
| 후석 탑승자 감지 (ROA) | 상황 A | Sensor Failure (센서 고장) | ROA mmWave 레이더 자가진단 실패 — 탑승자 감지 불가 | DTC 기록, 다음 시동 시 '시스템 점검 요망' 경고. **ROA 비활성화** |
| 후석 탑승자 감지 (ROA) | 상황 B | False Negative (미감지 오류) | 탑승자 있으나 레이더가 감지 못함 (체격이 작은 유아, 수면 중 미세 호흡) | 감지 임계값 하향 조정 + 초음파 센서 보조 융합. confidence=LOW 상태가 일정 시간 지속 시에도 **최소 1차 경고 실행** |
| 후석 탑승자 감지 (ROA) | 상황 C | Communication Failure (모바일 통신 불가) | 블루링크/Kia Connect 서버 연결 불가 — SMS/PUSH 전송 실패 | SMS/푸시 건너뜀, **2차 경고(경적 25초 + 비상등)만 최대 8회 반복** 수행 |
| 후석 탑승자 감지 (ROA) | 상황 D | Power Depletion (배터리 고갈) | EV 보조 배터리 잔량 부족 — ROA 모니터링 지속 불가 | ROA 조기 종료, **마지막 2차 경고 1회 강제 실행** 후 종료 |
| 후석 탑승자 감지 (ROA) | 상황 E | Unintended Door Open Risk (하차 시 후방 위험) | 하차 시 도어 열림 직전 후방에서 자전거 등 접근 | 후방 레이더/BSM 센서 연동: 후방 접근 물체 감지 시 **도어 열림 경고 + 전자식 래치 일시 잠금 유지** (하차 안전 보조 연계) |

<img width="1631" height="2542" alt="uml_diagram-UC-003 후석 탑승자 감지 (ROA) drawio" src="https://github.com/user-attachments/assets/fb470cb7-6355-47bd-825e-79a18996f8a1" />

## 공통
- **상황 F**: 제어기 전원이 갑자기 나간다면 도어는 잠겨야 할까, 풀려야 할까?

| UC | 위험 시나리오 | Failure Mode | 상세 설명 | 대응 방안 (Safety Design) |
|---|---|---|---|---|
| 전체 (State Diagram) | 상황 F | ECU Reset / Power Loss (전원 순단) | BCM/IBU 갑작스러운 리셋 또는 전원 순단 — 현재 잠금 상태 소실 위험 | NVM에 현재 잠금 상태 주기적 저장 → 재시동 시 S0(초기화)에서 NVM 복원. **Fail-Safe 원칙: 마지막 잠금 상태 유지** (잠금이면 잠금, 해제면 해제) |
