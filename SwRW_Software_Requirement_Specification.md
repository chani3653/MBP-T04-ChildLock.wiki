# UsecaseDiagram
 
![KakaoTalk_20260302_155813068_03](https://github.com/user-attachments/assets/9b4251ad-bec7-437e-b921-a77834936d3a)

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

![KakaoTalk_20260302_155813068_01](https://github.com/user-attachments/assets/21d10646-abd1-455c-ad61-d53b791fd9ae)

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

![KakaoTalk_20260302_155813068_02](https://github.com/user-attachments/assets/7fe49b99-cc5c-40d8-8fb1-986e189641fb)
