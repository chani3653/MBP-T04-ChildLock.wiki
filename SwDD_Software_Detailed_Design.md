# SwDD - Core Functions

## 1. 도어 잠금/해제 제어

### 함수명
`toggleChildLock(buttonPressed, ignitionOn, actuatorDiag, currentState)`

### 함수 설명
운전자 버튼 입력을 기반으로 차일드락 상태를 `LOCKED` 또는 `UNLOCKED`로 전환한다. 상태 전환 시 클러스터 표시, 파워 윈도우 활성/비활성, 확인음, NVM 저장을 함께 처리한다.

### 입력값
- `buttonPressed: bool` : 운전자 차일드락 버튼 입력 여부
- `ignitionOn: bool` : 시동 ON 상태 여부
- `actuatorDiag: DiagStatus` : 액추에이터 자가진단 결과
- `currentState: LockState` : 현재 차일드락 상태

### 출력값
- `clusterIndicator` : 클러스터 표시등 제어값
- `powerWindowEnable` : 후석 파워 윈도우 활성/비활성 제어값
- `chime` : 확인음 출력 제어값
- `savedState` : NVM 저장 상태값

### 반환값
- `Std_ReturnType` : `E_OK` / `E_NOT_OK`
- `LockState` : 변경 후 상태값 (`LOCKED` / `UNLOCKED`)

### 플로우차트 사진

<img width="1553" height="841" alt="UC01_Flow drawio" src="https://github.com/user-attachments/assets/10f2c1d4-d5f3-4e35-b28f-0c4d9fa82a3d" />

---

## 2. 충돌 시 비상 해제

### 함수명
`handleCrashEmergencyUnlock(accelerationData, airbagDeployed, currentState, actuatorDiag)`

### 함수 설명
충돌 강도와 에어백 전개 여부를 기반으로 비상 해제 조건을 판단한다. 조건을 만족하면 후석 도어를 강제로 해제하고, 비상 해제 상태를 표시하며, 고장 시에는 Safe State로 진입한다.

### 입력값
- `accelerationData: CrashSignal` : 충돌 감지용 가속도/충돌 신호
- `airbagDeployed: bool` : 에어백 전개 여부
- `currentState: LockState` : 현재 차일드락 상태
- `actuatorDiag: DiagStatus` : 액추에이터 진단 결과

### 출력값
- `doorUnlockCommand` : 후석 도어 비상 해제 명령
- `clusterEmergencyMsg` : 클러스터 비상 해제 표시
- `crashLog` : 충돌 이벤트 저장 정보

### 반환값
- `Std_ReturnType` : `E_OK` / `E_NOT_OK`
- `EmergencyResult` : `EMERGENCY_RELEASED` / `SAFE_EMERGENCY`

### 플로우차트 사진

<img width="1573" height="676" alt="UC02_Flow drawio" src="https://github.com/user-attachments/assets/8dd90eb8-2869-4273-9ad2-14aab77bd2c8" />

---

## 3. 하차 안전 보조 / 후석 탑승자 감지 경고

### 함수명
`handleRearOccupantAlert(ignitionOff, vehicleLocked, radarMotion, doorOpened, unlockDetected, sensorDiag)`

### 함수 설명
시동 OFF 이후 차량 잠금 상태에서 후석 탑승자 존재를 감지한다. 탑승자가 감지되면 1차 경고를 수행하고, 일정 시간 내 해제가 없으면 2차 경고로 에스컬레이션한다. 센서 이상 시 Safe State로 진입하여 최소 경고를 유지한다.

### 입력값
- `ignitionOff: bool` : 시동 OFF 여부
- `vehicleLocked: bool` : 차량 잠금 완료 여부
- `radarMotion: RadarData` : 후석 감지 센서 데이터
- `doorOpened: bool` : 도어 열림 여부
- `unlockDetected: bool` : 잠금 해제 감지 여부
- `sensorDiag: DiagStatus` : 센서 진단 상태

### 출력값
- `clusterWarning` : 클러스터/HUD 경고 표시
- `hornCmd` : 경적 제어 명령
- `hazardCmd` : 비상등 제어 명령
- `mobilePush` : 모바일 앱 푸시 알림 제어

### 반환값
- `Std_ReturnType` : `E_OK` / `E_NOT_OK`
- `RoaAlertResult` : `ALERT_COMPLETED` / `SAFE_WARN_ONLY`

### 플로우 차트 사진

<img width="1570" height="826" alt="UC03_Flow drawio" src="https://github.com/user-attachments/assets/160e4427-1c44-4e90-9911-89c04b441ae9" />



