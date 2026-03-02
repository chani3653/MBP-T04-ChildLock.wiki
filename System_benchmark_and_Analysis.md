## 1. 문서 개요

### 1.1 목적

차량 전자식 차일드락(ECL) 및 유사 안전 하차 시스템을 벤치마킹하고, 사용자 시나리오·한계점·개선 사항을 소프트웨어 요구사항으로 명세한다.

### 1.2 소프트웨어 범위

**In-Scope**

| 구분 | 항목 |
|------|------|
| UI | 잠금/해제 버튼 입력 처리, 계기판·HUD 상태 표시, 경고음 출력 |
| 센서 처리 | 57–66 GHz ISM 대역 mmWave 레이더 신호 수신 및 탑승자 감지 알고리즘 [[1]](https://www.hyundai.co.kr/story/CONT0000000000002988) |
| 제어 로직 | 잠금/해제 조건 판단, 비상 해제 판단, SEA 연동 판단 |
| 경고 | 단계별 시각·청각 경고 스케줄링, 외부 경보(비상등·경적) 제어 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |
| 외부 연동 | 모바일 앱 알림, eCall 트리거, OTA 수신 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |

**Out-of-Scope**

| 구분 | 항목 |
|------|------|
| 기계 구조 | 도어 래치·힌지·스트라이커 물리 설계 [[3]](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE09306310), 수동 비상 해제 레버 |
| 전원 HW | 12 V 배터리, 보조 전원, 배선 하네스 |
| 센서 HW | 레이더 안테나 모듈, 초음파 트랜스듀서, UWB 물리 계층 [[4]](https://www.continental.com/en/press/press-releases/20230412-continental-cpd/) |
| 차체 | 캐빈 단열, 윈도우 틴팅(투과율 70 % 이상) [[5]](https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=690&ccfNo=1&cciNo=2&cnpClsNo=2), 환기 구조 |

### 1.3 용어 정의

| 약어 | 정의 |
|------|------|
| ECL | Electronic Child Lock — 현대/기아/제네시스 공식 명칭. 타 브랜드: Child Safety Lock, 어린이 보호 잠금 등 |
| SEA | Safe Exit Assist — 후측방 위험 감지 시 도어 개방을 능동 차단 [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027) |
| SEW | Safe Exit Warning — 경고만 제공, 도어 물리 차단 없음 [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027) |
| ROA | Rear Occupant Alert — 현대/기아/제네시스 고유 명칭. 시동 OFF 후 뒷좌석 탑승자 감지·경고 [[7]](https://www.hyundai.co.kr/story/CONT0000000000000750). **제조사 상품명**이며 Euro NCAP CPD와 적용 범위·시험 기준이 다름 |
| CPD | Child Presence Detection — **Euro NCAP 평가 프로토콜(v1.3)** 용어. 차량 잠금 후 어린이 직접 감지→경고→개입 전 과정을 시간 기준으로 평가 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |
| SCC | Sleeping Child Check — 도로교통법 기반 어린이통학버스 하차확인장치 [[8]](https://www.law.go.kr/LSW/lsInfoP.do?lsiSeq=202947) |

**규제 계층**

| 계층 | 표준 | 성격 |
|------|------|------|
| **강제 법규** | KMVSS [[9]](https://www.law.go.kr/LSW/lsInfoP.do?lsId=007939), FMVSS [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206), ECE R11 [[30]](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354) | 해당 시장 판매 법적 의무 |
| **소비자 평가** | Euro NCAP CPD [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf), KNCAP [[11]](https://katri.or.kr/web/contents/katri10201.do) | 법적 강제력 없음, 5성 등급·판매에 사실상 큰 영향 |

> §8 요구사항에서 REQ-C001~C003(강제)과 REQ-C004(소비자 평가)를 이 계층에 따라 구분한다.

---

## 2. 벤치마킹

### 2.1 비교 총괄표

| 항목 | 현대/기아/제네시스 | 테슬라 | BMW | 메르세데스-벤츠 | 아우디 | 볼보 |
|------|-------------------|--------|-----|---------------|--------|------|
| 명칭 | 전자식 차일드 락 + SEA + ROA [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027)[[7]](https://www.hyundai.co.kr/story/CONT0000000000000750) | 어린이 보호 잠금 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html) | Child Safety Lock [[13]](https://www.bmwusa.com/owners-manuals.html) | Child Safety Lock [[14]](https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors) | Child Safety Lock (e-lock) [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf) | Power Child Lock [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| 조작 | 운전석 물리 버튼 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) | 터치스크린 전용 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html) | iDrive/물리 버튼 [[13]](https://www.bmwusa.com/owners-manuals.html) | 뒷문 끝단 기계식 레버 [[14]](https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors) | 운전석 도어 버튼 2개 [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf) | 운전석 버튼 / 중앙 디스플레이(EX90) [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| 좌우 개별 | ✗ (양쪽 동시) [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) | ✓ [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html) | ✓ [[13]](https://www.bmwusa.com/owners-manuals.html) | ✓ [[14]](https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors) | ✓ [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf) | ✓ [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| 전원 차단 시 | 시동 OFF 3분 후 조작 불가 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) | 12 V 저전압 시 도어 핸들 불가 [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf) | 잠금 모듈 의존 [[13]](https://www.bmwusa.com/owners-manuals.html) | 기계식, 전원 무관 [[14]](https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors) | 완전/반전자식 [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf) | 시동 OFF 2분 유지 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| 비상 해제 | 에어백 전개 시 자동 해제 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) | 수동 케이블 (접근 제한) [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf) | 내부 핸들 2회 당김 [[13a]](https://www.nhtsa.gov/interpretations/11345wkm) | 기계식 레버 직접 해제 [[14]](https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors) | 내부 핸들 2회 당김 [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf) | 내부 도어 레버 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| CPD | ROA 레이더 기반 [[1]](https://www.hyundai.co.kr/story/CONT0000000000002988) | 캐빈 레이더 [[19]](https://www.tesla.com/ownersmanual/model3/en_is/GUID-61E5B0E4-3595-4D66-AA4A-188F3ED6DD49.html) | ✗ | ✗ | ✗ | ✗ |
| SEA | 후측방 레이더 연동 [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027) | ✗ | ✗ | ✗ | ✗ | ✗ |
| 메커니즘 | BCM/IBU → DCU → CAN 제어 [[P1]](https://patents.google.com/patent/US20140081529A1/en)[[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) | 전자 래치 SW 제어 [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf) | 모터 구동 모듈 [[13b]](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V106-5920.PDF) | 기계식 레버 [[14]](https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors) | 전용 DC 모터 (B14FF29) [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf) | 전동 액추에이터 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |

### 2.2 현대/기아/제네시스

운전석 버튼으로 조작하며, 표시등 점등 시 뒷좌석 도어·파워 윈도우가 동시 잠금된다 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988). 시동 OFF 후 약 3분 경과 시 조작 불가, 에어백 전개 시 자동 해제 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988). 전자식 차일드락 장착 차량에는 수동 차일드 잠금이 없다 [[17a]](https://ownersmanual.kia.com/full_webhelp/DL3/2024/ko_KR/topics/t00436.html).

**특허(US20140081529A1):** 제어부(controlling unit)가 차일드락 설정부 입력을 받아 각 뒷문 래치 내 액추에이터를 구동한다 [[P1]](https://patents.google.com/patent/US20140081529A1/en). 정비매뉴얼에서는 이 제어부를 BCM/IBU로 지칭하며, CAN 버스를 통해 각 도어 DCU에 명령을 전달한다 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988).

**ROA (후석 승객 알림):** 2018년 싼타페에 초음파 기반 ROA 최초 적용 [[7]](https://www.hyundai.co.kr/story/CONT0000000000000750). GM이 2017년 GMC Acadia에 도어 로직 기반 Rear Seat Reminder를 먼저 양산하였으므로, 현대 ROA는 **센서 기반 직접 감지 방식으로는 양산 최초**이다 [[7]](https://www.hyundai.co.kr/story/CONT0000000000000750). 이후 57–66 GHz 레이더 기반으로 전환되어 담요 아래 호흡까지 감지 가능 [[1]](https://www.hyundai.co.kr/story/CONT0000000000002988)[[1a]](https://www.etnews.com/20210816000062). ROA 경고 흐름: 1차(클러스터 경고) → 2차(경적+비상등 25초 × 최대 8회, 블루링크/Kia Connect SMS) [[1]](https://www.hyundai.co.kr/story/CONT0000000000002988)[[6d]](https://ownersmanual.kia.com/docview/webhelp/doc/3b9297d9-9fa6-4708-b13c-fe72d65abdd0/topics/chapter4_5.html)[[6e]](https://connect.kia.com/kr/01_service/bseat.html). 2차 알림 모니터링: 내연기관 24시간 [[6e]](https://connect.kia.com/kr/01_service/bseat.html), 전기차(EV6) 약 10분 [[6d]](https://ownersmanual.kia.com/docview/webhelp/doc/3b9297d9-9fa6-4708-b13c-fe72d65abdd0/topics/chapter4_5.html).

**SEA (안전 하차 보조):** 싼타페에 세계 최초 적용 [[6a]](https://www.hyundaimotorgroup.com/ko/news/CONT0000000000104603). 아우디가 2015년 Q7/A4에서 Exit Warning(LED 경고)을 먼저 출시하였으나, 현대 SEA는 **전자식 차일드락으로 도어 개방을 물리적으로 차단하는 능동 방식으로는 양산 최초** [[6a]](https://www.hyundaimotorgroup.com/ko/news/CONT0000000000104603). 특허(US10704301B2): BSD 레이더 → TTC 산출 → BCM → DCU Unlock Inhibit 명령. 위험 해소 시 사이드미러 LED, 클러스터 경고, 도어 해제 지연으로 알림 [[P2]](https://patents.google.com/patent/US10704301B2/en)[[6]](https://www.hyundai.co.kr/story/CONT0000000000005027). 제네시스 G90 [[7c]](https://www.genesis.com/kr/ko/models/luxury-sedan-genesis/g90/highlights.html), G80 [[7d]](https://www.genesis.com/kr/ko/models/luxury-sedan-genesis/g80/safety.html), GV70(레이더 ROA 최초 탑재) [[7e]](https://www.genesis.com/kr/ko/models/luxury-suv-genesis/gv70/highlights.html)[[7f]](https://newsroom.genesis.com/ko-ko/genesis-gv70-kr/)에도 동일 적용.

### 2.3 테슬라

터치스크린(컨트롤 > 잠금장치 > 어린이 보호 잠금)에서 좌/우/양쪽 개별 설정 가능. 물리 스위치 없음 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html). 모든 도어가 전자 래치 방식이며, 차일드락은 SW 상태 변경으로 내부 도어 버튼 언래치 신호를 차단한다 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html). 비상 시 수동 해제 케이블이 있으나 접근이 제한적 [[18b]](https://static.nhtsa.gov/odi/inv/2025/INOA-DP25002-34954.pdf).

**NHTSA 조사/리콜:**
- **PE25010** (2025.9): Model Y 174,290대 — 12 V 저전압으로 전자식 도어 핸들 작동 불가. 초기 9건 중 4건에서 보호자가 창문을 깨고 아이를 구조 [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf). 2025.10까지 16건 보고 [[18a]](https://static.nhtsa.gov/odi/inv/2025/INIM-PE25010-23199.pdf).
- **DP25002** (2025.12): Model 3 179,071대 — 기계식 비상 해제 장치가 "숨겨져 있고, 비상 시 직관적이지 않다"고 지적 [[18b]](https://static.nhtsa.gov/odi/inv/2025/INOA-DP25002-34954.pdf).
- **23V-862** (리콜): Model S/X 120,423대 — SW 릴리즈 2021.36 이후 충돌 시 도어 잠금 해제(lockout functionality) 누락. FMVSS 206 및 **FMVSS 214 S7**(측면 충돌 시 도어 해제 요건)과 관련. OTA 2023.44.30으로 수정 [[20]](https://www.tesla.com/support/vehicle-firmware-correct-door-lockout-functionality)[[20a]](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23V862-1183.PDF).

**Child Left Alone Detection:** 캐빈 레이더로 호흡 감지, 잠금 후 15초 이내 감지 시작. 에어컨 자동 가동, 경보 에스컬레이션, 모바일 알림. 2025.5 EEA 최초 배포 후 미국·영국 확대 [[19]](https://www.tesla.com/ownersmanual/model3/en_is/GUID-61E5B0E4-3595-4D66-AA4A-188F3ED6DD49.html).

### 2.4 BMW

한국어 웹 페이지 미제공. Driver's Guide 앱 또는 BMW USA 포털(VIN 인증)으로 매뉴얼 확인 [[13]](https://www.bmwusa.com/owners-manuals.html).

- **리콜 25V-106:** X3 40,736대 — 뒷문 잠금 모듈 FMVSS 206 §S4.3.1 미충족. 단일 동작으로 잠금 해제+래치 해제 동시 발생 [[13b]](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V106-5920.PDF).
- **해석서 11345WKM:** 2단계 핸들(1회 잠금 해제, 2회 도어 개방)이 FMVSS 206을 충족하나, "어린이가 핸들을 가지고 놀면서 잠금을 해제할 수 있다는 **심각한 안전 우려**"를 명시 [[13a]](https://www.nhtsa.gov/interpretations/11345wkm).
- **특허(EP0978614A2, 철회):** 중량 센서로 어린이 판단 → 자동 차일드락. 양산 미적용이며, NHTSA 안전 우려와 함께 **안전 한계를 보여주는 사례**로 이해해야 한다 [[P4]](https://patents.google.com/patent/EP0978614A2/en).

### 2.5 메르세데스-벤츠

한국어 용어: "어린이 보호 장치" [[14c]](https://www.mercedes-benz.co.kr/passengercars/services/manuals.html). **대부분의 차종(C/E/S-Class, GLE, GLS)은 뒷문 끝단 기계식 레버** 방식 [[14]](https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors). MBUX 전자식 제어가 일부 최신 모델에 도입되었을 가능성이 있으나, 공개 문헌에서는 확인되지 않음 [[14b]](https://static.oneweb.mercedes-benz.com/css-oom-assets/en-is/pdf/mercedes-t-class-fjolnota-b%C3%ADll-2023-september-t420-mbux-owners-manual-1.pdf).

- **리콜 17V-816:** GLE/GLE-Coupe/GLS/S-Class 8,696대 — 좌측 뒷문 잠금 위치 표시와 실제 잠금 불일치. FMVSS 206 위반 [[14a]](https://static.nhtsa.gov/odi/rcl/2017/RCMN-17V816-7362.pdf).
- **특허 EP1207254A1:** 도어 잠금 폼 댐핑 구조로, 차일드락 전용이 아님 [[P5]](https://patents.google.com/patent/EP1207254A1/en).

### 2.6 아우디

한국어 페이지 미제공. A8(D5)은 완전전자식("e-lock"), A6/A7/Q8/e-tron/e-tron GT는 반전자식 [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf). 운전석 도어 패널 버튼 2개(좌/우 개별), 표시등으로 상태 확인. 차일드락 활성 시 뒷좌석 윈도우 비활성화 [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf).

- **TSB MC-10241239:** Q3 DTC B14FF29 "Motor for child safety lock" 오작동 → SVM 업데이트로 수정 [[15a]](https://static.nhtsa.gov/odi/tsbs/2023/MC-10241239-0001.pdf).
- **TSB MC-10250561:** 도어 잠금 아키텍처 상세. 비상 시 내부 핸들 "정상 각도 이상 2회 당김"으로 기계적 해제 [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf).

### 2.7 볼보

한국어 용어: "어린이 안전 잠금장치" [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/). 현행 모델(XC60, XC90, V60 등)은 운전석 도어 버튼 조작, EX90은 중앙 터치스크린 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/)[[16a]](https://www.volvocars.com/us/cars/ex90-electric/features/). **시동 OFF 후 2분간 조작 가능**, 이후 불가 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/). 시동 재시작 시 **이전 설정 유지** (REQ-F005 양산 선례) [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/). 차일드락 활성 시 뒷좌석 윈도우 비활성화 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/). 전자식 장착 차량에는 수동 키블레이드 없음 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/).

- **리콜 19V-849:** 2011~2017 볼보 144,937대 — 극한 온도에 의한 도어 래치 스프링 파손 [[16d]](https://static.nhtsa.gov/odi/rcl/2019/RCLRPT-19V849-4591.PDF).

---

## 3. 작동 메커니즘 (특허 기반)

### 3.1 액추에이터 유형

| 유형 | 원리 | 대표 특허 | 양산 현황 |
|------|------|----------|-----------|
| 솔레노이드 | 코일 자기력 → 로드 변위, 스프링 복귀 [[P6]](https://patents.google.com/patent/US6157090A/en) | US6157090A (FCA) | 양산 (구체적 차종 미확인) |
| DC 모터 + 감속기 | 모터 → 캠/스크류 구동 [[P7]](https://patents.google.com/patent/US6764113B1/en) | US5054300A, US6764113B1 | **양산 확인** (아우디 e-lock [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf)) |
| SMA 와이어 | Nitinol 와이어 전류 인가 시 수축 [[P8]](https://patents.google.com/patent/US7364211B2/en) | US7364211B2 (Magna) | **특허 단계** (양산 미확인) |
| 전자 래치 통합 | SW 상태로 내부 해제 신호 차단 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html) | US10099639B2 (GM) | **양산 확인** (테슬라) |

> SMA는 소형화·무소음이 장점이나 양산 사례 미확인. 참고 자료로 포함.

### 3.2 충돌 시 자동 해제

Continental 특허(US9334681B2): 에어백 전개·가속도 감지 → CAN → 차일드락 ECU 해제 명령. 아날로그 펄스 방향(양/음)으로 잠금/해제 구분, 심각한 충돌 시 5~20초 지연 [[P9]](https://patents.google.com/patent/US9334681B2/en).

---
## 4. 사용자 시나리오  *(수정 반영)*

### 4.1 정차 시

| ID | 시나리오 | 기대 결과 | 실제 문제 |
|----|---------|-----------|-----------|
| SC-01 | 차일드락 ON, **성인**이 내부 핸들 당김 | 성인은 필요 시 해제 가능(운전자 즉시 제어), 또는 “성인 모드/일시 해제” 제공 | 좌우 개별 불가 시 성인도 못 열어 불편 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) |
| SC-02 | 차일드락 해제 시 **후측방 차량 접근(SEA)** | 해제 차단 → 위험 해소 후 허용 [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027) | 고정물 오탐지 가능 [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027) |
| SC-03 | 뒷좌석(아이/어르신)이 **차도 방향**으로 내리려는 상황(인도 반대편) | 운전자가 즉시 ECL ON, 또는 SEA가 후측방 위험 연계 시 개문 차단 | “인도/차도 방향” 직접 판단은 어려워 운전자 인지·UX 안내 의존 |
| SC-04 | 차일드락이 **수동 레버/키 회전 방식**인 차량에서 설정/해제를 위해 운전자가 뒷문을 직접 열어 조작 | 실내에서 전자 제어로 즉시 설정/해제(운전자 이동 최소화) | 도어를 직접 열고 조작해야 해 **정차 중 개문사고/인사사고** 위험 및 불편 발생 |

### 4.2 주행 중

| ID | 시나리오 | 기대 결과 | 실제 문제 |
|----|---------|-----------|-----------|
| SC-05 | 주행 중 차일드락 설정 변경 | 시선 이탈 없이 조작(물리 버튼/음성/핵심 기능 단축 접근) | 테슬라: 터치스크린 3단계 진입 필요 → 주행 중 시선 이탈 우려 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html) |
| SC-06 | 반려견 동승 시 뒷좌석에서 **윈도우 스위치가 눌리는 상황**(의도치 않은 개방) | 윈도우락 포함 시 창문 오작동 방지, 또는 창문 제한 개방/자동 복귀로 안전 확보 | 차일드락과 윈도우락이 강결합이면 환기 불가/불편(LIM-06과 연계) [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) |

### 4.3 시동 OFF / 전원 차단

| ID | 시나리오 | 기대 결과 | 실제 문제 |
|----|---------|-----------|-----------|
| SC-07 | 시동 OFF 3분 경과, 뒷좌석 탈출 시도 | 비상 해제로 탈출 | 현대: 3분 후 조작 불가 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988). 배터리 방전 시 동일 |
| SC-08 | 사고 후 전원 차단, 뒷좌석 탈출 | 자동 해제 또는 기계적 해제 | 에어백 미전개 사고 시 자동 해제 무력화 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988). 테슬라: 12 V 저전압 시 도어 핸들 자체 불가 [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf) |

### 4.4 어린이 방치

| ID | 시나리오 | 기대 결과 | 실제 문제 |
|----|---------|-----------|-----------|
| SC-09 | 차량 잠금, 어린이 방치, 온도 상승 | CPD: 15초 이내 경고 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf), 10분 이내 개입 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) | CPD 미장착 시 감지·경고·개입 불가. 10분 내 약 11 °C 상승 [[22]](https://www.nhtsa.gov/campaign/heatstroke) |
| SC-10 | 어린이(2~4세)가 스스로 진입 후 갇힘 | CPD 감지 → 경고·개입 | 미국 열사병 사망의 23.8%가 이 유형 [[23]](https://www.noheatstroke.org/). Euro NCAP CPD 시나리오 3 시험 조건 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |

---

## 5. 통계 및 배경 데이터

### 5.1 미국 어린이 차량 내 열사병 사망

1998~2025년 누적 1,041명, 연평균 약 37명 [[23]](https://www.noheatstroke.org/). 54%가 2세 미만 [[23]](https://www.noheatstroke.org/).

| 유형 | 비율 | 특징 |
|------|------|------|
| 보호자 망각 방치 | 52.9% | 47%가 어린이집 등하원 중 [[23]](https://www.noheatstroke.org/) |
| 어린이 자발적 진입 | 23.8% | 2~4세 남아 75% [[23]](https://www.noheatstroke.org/) |
| 보호자 의도적 방치 | 21.9% | "금방 올게" 판단 오류 [[23]](https://www.noheatstroke.org/) |

### 5.2 한국

2018년 동두천 어린이집 통학차량 4세 여아 사망 → 도로교통법 개정(법률 제15807호) → SCC 의무화 [[8]](https://www.law.go.kr/LSW/lsInfoP.do?lsiSeq=202947)[[8a]](https://www.korea.kr/news/policyNewsView.do?newsId=148860134). 2023년 스쿨존 사고 486건(사망 2명, 부상 523명), 오후 2~6시 집중(52.9%) [[24]](https://taas.koroad.or.kr/sta/acs/gus/selectChildTfcacd.do?menuId=WEB_KMP_OVT_MVT_TAS_CHT).

### 5.3 차량 실내 온도

McLaren et al.(2005, *Pediatrics* 116(1):e109-e112): 평균 5분당 약 3.2 °F 상승, 전체 상승의 80%가 최초 30분 내 [[21]](https://pubmed.ncbi.nlm.nih.gov/15995010/). NHTSA 해석: 최초 10분간 약 11.1 °C(~20 °F) 상승 (미국 고온 지역 최대치) [[22]](https://www.nhtsa.gov/campaign/heatstroke). 어린이 체온은 성인보다 3~5배 빠르게 상승 [[22]](https://www.nhtsa.gov/campaign/heatstroke). 외부 14 °C에서도 사망 발생 기록 [[23]](https://www.noheatstroke.org/).

### 5.4 한국 자동차 등록 (2024년 말)

누적 26,298천대(+1.3%). 친환경차 2,746천대(전체 10% 최초 돌파), BEV 684천대 [[25]](https://www.index.go.kr/unity/potal/main/EachDtlPageDetail.do?idx_cd=1257).

---

## 6. 규제 및 표준

### 6.1 한국 법규

| ID | 규제 | 내용 |
|----|------|------|
| CON-01 | KMVSS 제33조 | 도어 잠금장치 안전기준. 전자식 차일드락 독립 조항 없음 [[9]](https://www.law.go.kr/LSW/lsInfoP.do?lsId=007939) |
| CON-02 | 도로교통법 제50조 | 만 6세 미만 카시트 의무. 위반 시 과태료 6만 원 [[26]](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EB%8F%84%EB%A1%9C%EA%B5%90%ED%86%B5%EB%B2%95/%EC%A0%9C50%EC%A1%B0)[[27]](https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=690&ccfNo=1&cciNo=2&cnpClsNo=1) |
| CON-03 | 도로교통법 제52~53조 | 어린이통학버스 안전 설비 (SCC, DTG, 동승보호자 등). 위반 시 최대 30만 원 [[5]](https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=690&ccfNo=1&cciNo=2&cnpClsNo=2)[[28]](https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=690&ccfNo=1&cciNo=2&cnpClsNo=3) |
| CON-04 | SCC 의무화 | 법률 제15807호(2018.10 공포, 2019.4 시행). 시동 종료 후 3분 이내 확인 버튼 미조작 시 경보 [[8]](https://www.law.go.kr/LSW/lsInfoP.do?lsiSeq=202947) |
| CON-05 | KNCAP | 소비자 평가. 충돌 시 도어 잠금 유지 여부 포함 [[11]](https://katri.or.kr/web/contents/katri10201.do)[[29]](https://www.kncap.org/) |

### 6.2 미국 법규

**CON-06: FMVSS 206** — §S4.1.3.2 뒷문 차일드락, §S4.3.1 2단계 동작 요건 [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206).

> 아래 하중값은 **래치/힌지 시스템 전체** 기준이며, 차일드락 액추에이터 단독 시험이 아니다.

| 시험 | 기준값 | 비고 |
|------|--------|------|
| 종방향 하중 | 11,000 N | 래치/힌지 전체 [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206) |
| 횡방향 하중 | 9,000 N | GTR No.1 조화 이후 값 [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206) |
| 관성력 | 30 g, ≥30 ms | 양축, 30~36 g 범위 [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206) |

**CON-07: NHTSA 진행 중 조사** — PE25010(Model Y 174,290대 [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf)), DP25002(Model 3 179,071대 [[18b]](https://static.nhtsa.gov/odi/inv/2025/INOA-DP25002-34954.pdf)).

### 6.3 유럽

**CON-08: ECE R11** — 차일드 안전 잠금을 "다른 잠금장치와 독립적으로 작동·해제 가능, 내부 핸들 조작 방지"로 정의 [[30]](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354). GTR No.1로 FMVSS 206과 하중 기준 조화 [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206)[[30]](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354).

**CON-09: Euro NCAP CPD** (소비자 평가 — 법적 강제력 없음)

Euro NCAP CPD v1.3(2024.9) 기준 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf). §8 CPD 관련 요구사항(REQ-F008~F011, REQ-C004)은 **소비자 평가 대응 요건**으로 분류.

| 항목 | 2025년 | 2026년 |
|------|--------|--------|
| 배점 | 4점 (Child Occupant Protection) [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) | Occupant Monitoring 신설, CPD 최대 5점 [[31]](https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf) |
| 간접 감지 | 0점 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) | 0점 [[31]](https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf) |
| 직접 감지 | 심박·호흡·움직임만 인정 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) | 동일 [[31]](https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf) |
| 5성 요건 | 권장 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) | CPD 포함 Occupant Monitoring 필수 [[31]](https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf) |

**CPD 경고 타이밍 (v1.3 §4.1~§5.2):**

| 단계 | 요건 |
|------|------|
| 초기 경고 | 잠금 후 15초 이내 시각+청각 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |
| 단계적 경고 | 초기 종료 후 90초 이내 시작, 1분 간격, 20분 이상 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |
| 개입 | 잠금 후 10분 이내 또는 최초 단계적 경고 후 5분 이내 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |
| 위험 온도 | 즉시 개입 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |

### 6.4 규제 사각지대

한국은 어린이통학버스 규제(SCC, DTG)는 구축되어 있으나, **일반 승용차** 전자식 차일드락에 대한 독립 규제(비상 해제 의무화, 좌우 제어 표준, CPD 연동)가 부재 [[9]](https://www.law.go.kr/LSW/lsInfoP.do?lsId=007939).

---

## 7. 기존 시스템 한계점

| ID | 한계점 | 근거 |
|----|--------|------|
| LIM-01 | 전원 차단 시 잠금 해제 불가 (현대 3분, 볼보 2분) | [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988)[[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| LIM-02 | 좌우 개별 제어 불가 (현대/기아/제네시스) | [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) |
| LIM-03 | 터치스크린 전용 조작 (테슬라) — 주행 중 시선 이탈 | [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html) |
| LIM-04 | 뒷문 잠금 모듈 FMVSS 206 미충족 (BMW X3) | [[13b]](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V106-5920.PDF) |
| LIM-05 | 차일드락 모터 오작동 DTC B14FF29 (아우디) | [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf)[[15a]](https://static.nhtsa.gov/odi/tsbs/2023/MC-10241239-0001.pdf) |
| LIM-06 | 윈도우락 연동 → 환기 불가 (현대/기아/아우디) | [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) |
| LIM-07 | 시동 재시작 시 설정 초기화 → 매번 수동 활성화 | [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) |
| LIM-08 | 12 V 저전압 시 도어 핸들 전체 불가 (테슬라 Model Y) | [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf) |
| LIM-09 | 충돌 시 도어 해제 SW 누락 (테슬라 Model S/X) | [[20]](https://www.tesla.com/support/vehicle-firmware-correct-door-lockout-functionality) |
| LIM-10 | 잠금 표시 ↔ 실제 잠금 불일치 (메르세데스 GLE/GLS/S-Class) | [[14a]](https://static.nhtsa.gov/odi/rcl/2017/RCMN-17V816-7362.pdf) |
| LIM-11 | 비상 해제 장치 접근 제한 (테슬라) | [[18b]](https://static.nhtsa.gov/odi/inv/2025/INOA-DP25002-34954.pdf) |

---

## 8. 요구사항 명세

### 8.1 기능 요구사항

**[REQ-F001]** 좌/우 개별 제어 — 운전석 물리 버튼으로 1초 이내 개별 활성화/비활성화.
- 대응: LIM-02 | 근거: 테슬라·아우디·볼보 선례 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html)[[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf)[[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/)

**[REQ-F002]** 시동 OFF 후 최소 10분간 해제 조작 허용.
- 대응: LIM-01 | 근거: 현대 3분 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988), 볼보 2분 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/)은 불충분.
- 정량 근거: NHTSA 해석 — 최초 10분간 약 11 °C 상승 가능 [[22]](https://www.nhtsa.gov/campaign/heatstroke). 원논문 평균은 5분당 3.2 °F [[21]](https://pubmed.ncbi.nlm.nih.gov/15995010/). 이 값은 미국 고온 지역 최대치이며 모든 기후에 적용되는 절대 기준은 아님.

**[REQ-F003]** 배터리 9 V 이하 시 기계적 비상 해제로 도어 개방 가능.
- 대응: LIM-01, LIM-08 | 근거: ECE R11 독립 해제 요건 [[30]](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354), PE25010 [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf), 아우디 "2회 당김" 모범 사례 [[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf)

**[REQ-F004]** 에어백 전개 시 500 ms 이내 자동 해제.
- 대응: SC-05 | 근거: 리콜 23V-862 (FMVSS 214 S7) [[20]](https://www.tesla.com/support/vehicle-firmware-correct-door-lockout-functionality), Continental 특허 [[P9]](https://patents.google.com/patent/US9334681B2/en)

**[REQ-F005]** NVM 저장 → 시동 재시작 후 설정 유지.
- 대응: LIM-07 | 양산 선례: 볼보 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/)

**[REQ-F006]** 차일드락/윈도우락 독립 제어 옵션.
- 대응: LIM-06 | 근거: 환기 불가 불만 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988)
- ⚠️ 위험: 어린이가 창문으로 신체를 내밀 위험. 구현 시 윈도우 개방 범위 제한(예: 50 mm) 및 이상 감지 자동 닫힘 병행 필요.

**[REQ-F007]** SEA 연동 — 후측방 접근 객체 감지 시 해제 차단, 위험 해소 후 2초 이내 허용.
- 대응: SC-02 | 근거: SEA 사양 [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027), 특허 [[P2]](https://patents.google.com/patent/US10704301B2/en)

**[REQ-F008]** CPD — 잠금 후 60초 이내 생체 신호(호흡, 미세 움직임) 감지.
- 대응: SC-06 | 근거: Euro NCAP CPD v1.3 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf), 현대모비스 ROA [[1]](https://www.hyundai.co.kr/story/CONT0000000000002988)[[1a]](https://www.etnews.com/20210816000062)

**[REQ-F009]** CPD — 감지 후 잠금 시점으로부터 15초 이내 초기 경고. — Euro NCAP v1.3 §4.1.2.1 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf)

**[REQ-F010]** CPD — 초기 경고 종료 후 90초 이내 단계적 경고 시작, 1분 간격 20분 이상 반복. — v1.3 §4.2 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf)

**[REQ-F011]** CPD — 잠금 후 10분 이내 개입(도어 해제 / HVAC 가동 / eCall·앱 알림 중 1+). — v1.3 §5.2.3 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf)

**[REQ-F012]** 자가진단 — 액추에이터·제어 로직 이상 시 경고 표시 + Fail-safe(기계적 해제 허용).
- 대응: LIM-04, 05, 09, 10 | 근거: BMW 25V-106 [[13b]](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V106-5920.PDF), 아우디 B14FF29 [[15a]](https://static.nhtsa.gov/odi/tsbs/2023/MC-10241239-0001.pdf), 테슬라 23V-862 [[20]](https://www.tesla.com/support/vehicle-firmware-correct-door-lockout-functionality), 메르세데스 17V-816 [[14a]](https://static.nhtsa.gov/odi/rcl/2017/RCMN-17V816-7362.pdf)

### 8.2 비기능 요구사항

**[REQ-NF001]** (안전) 단일 SW 결함으로 모든 경로 도어 개방 불가 상태 금지. — 23V-862 [[20]](https://www.tesla.com/support/vehicle-firmware-correct-door-lockout-functionality), 25V-106 [[13b]](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V106-5920.PDF)

**[REQ-NF002]** (신뢰성) 잠금/해제 명령 성공률 ≥ 99.99%. — B14FF29 TSB [[15a]](https://static.nhtsa.gov/odi/tsbs/2023/MC-10241239-0001.pdf)

**[REQ-NF003]** (응답) 버튼 → 액추에이터 완료 ≤ 200 ms.
- 근거: CAN 지연 ~10 ms + ECU ~20-50 ms + 모터 ~50-100 ms로 기술적 달성 가능. 상용 시스템 실측 데이터 미공개로 검증 필요.

**[REQ-NF004]** (사용성) 차일드락 상태(활성/비활성, 좌/우) 1초 이내 시각 확인.

**[REQ-NF005]** (성능) 담요 피복 신생아 더미(호흡 30~60회/분) 60초 이내 감지. — Euro NCAP v1.3 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf), ROA [[1]](https://www.hyundai.co.kr/story/CONT0000000000002988)[[1a]](https://www.etnews.com/20210816000062)

### 8.3 제약사항

**강제 법규 (Mandatory)**

| ID | 내용 |
|----|------|
| REQ-C001 | KMVSS 제33조 충족 [[9]](https://www.law.go.kr/LSW/lsInfoP.do?lsId=007939) |
| REQ-C002 | FMVSS 206 충족 (래치/힌지 기준: 11,000 N / 9,000 N / 30 g, §S4.3.1 2단계 동작) [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206) |
| REQ-C003 | ECE R11 충족 [[30]](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354) |

**소비자 평가 (Voluntary)**

| ID | 내용 |
|----|------|
| REQ-C004 | Euro NCAP CPD v1.3 이상 직접 감지 요건 충족 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf). 법적 강제력 없으나 2026년 5성 필수 [[31]](https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf) |

---

## 9. 우선순위 (MoSCoW)

### Must (반드시)

| ID | 요약 | 근거 |
|----|------|------|
| REQ-F002 | 시동 OFF 후 10분 해제 허용 | 탑승자 갇힘 방지 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) |
| REQ-F003 | 배터리 방전 시 기계적 비상 해제 | PE25010 [[18]](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf) |
| REQ-F004 | 에어백 전개 시 500 ms 자동 해제 | 비상 탈출 |
| REQ-F012 | 자가진단 + Fail-safe | BMW/아우디/메르세데스 교훈 [[13b]](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V106-5920.PDF)[[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf)[[14a]](https://static.nhtsa.gov/odi/rcl/2017/RCMN-17V816-7362.pdf) |
| REQ-NF001 | 단일 결함 완전잠금 방지 | 23V-862 [[20]](https://www.tesla.com/support/vehicle-firmware-correct-door-lockout-functionality) |
| REQ-NF002 | 성공률 99.99% | 신뢰성 |
| REQ-NF003 | 응답 200 ms | 성능 |
| REQ-C001~C003 | KMVSS/FMVSS/ECE 충족 | 법규 [[9]](https://www.law.go.kr/LSW/lsInfoP.do?lsId=007939)[[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206)[[30]](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354) |

### Should (1차 릴리즈 목표)

| ID | 요약 | 근거 |
|----|------|------|
| REQ-F001 | 좌우 개별 제어 | 업계 표준 [[12]](https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html)[[15]](https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf)[[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| REQ-F005 | 설정 유지 (NVM) | 볼보 선례 [[16]](https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/) |
| REQ-F006 | 윈도우락 독립 제어 | 환기 불만 [[17]](https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988) |
| REQ-F007 | SEA 연동 | 하차 시 충돌 방지 [[6]](https://www.hyundai.co.kr/story/CONT0000000000005027) |
| REQ-NF004 | 상태 표시 1초 이내 | 사용성 |

### Could (소비자 평가 대응, 2차 릴리즈)

| ID | 요약 | 근거 |
|----|------|------|
| REQ-F008~F011 | CPD 감지→경고→개입 | Euro NCAP 2026 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf)[[31]](https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf) |
| REQ-NF005 | CPD 감지 60초 | Euro NCAP v1.3 [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) |
| REQ-C004 | Euro NCAP CPD 충족 | 5성 등급 [[31]](https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf) |

### Won't (이번 릴리즈 제외)

| 항목 | 사유 |
|------|------|
| 스마트폰 원격 잠금/해제 | 보안 검증 미완료 |
| eCall 자동 구조 | 통신 모듈 HW 의존 |

---

## 10. 요구사항 어트리뷰트

| ID | 요약 | 타입 | 우선순위 | 변경가능성 | 법규 | 계층 | 버전 |
|----|------|------|---------|-----------|------|------|------|
| F001 | 좌우 개별 | 기능 | Should | Med | — | — | v1.0 |
| F002 | 10분 해제 | 기능 | Must | Low | — | — | v1.0 |
| F003 | 비상 해제 | 기능 | Must | Low | ECE R11 | 강제 | v1.0 |
| F004 | 에어백 해제 | 기능 | Must | Low | FMVSS 214 | 강제 | v1.0 |
| F005 | NVM 유지 | 기능 | Should | Med | — | — | v1.0 |
| F006 | 윈도우 독립 | 기능 | Should | Med | — | — | v1.0 |
| F007 | SEA 연동 | 기능 | Should | Med | — | — | v1.0 |
| F008 | CPD 감지 | 기능 | Could | High | Euro NCAP | 평가 | v2.0 |
| F009 | CPD 초기경고 | 기능 | Could | High | Euro NCAP | 평가 | v2.0 |
| F010 | CPD 단계경고 | 기능 | Could | High | Euro NCAP | 평가 | v2.0 |
| F011 | CPD 개입 | 기능 | Could | High | Euro NCAP | 평가 | v2.0 |
| F012 | 자가진단 | 기능 | Must | Low | — | — | v1.0 |
| NF001 | 완전잠금방지 | 안전 | Must | Low | — | — | v1.0 |
| NF002 | 99.99% | 신뢰 | Must | Low | — | — | v1.0 |
| NF003 | 200 ms | 성능 | Must | Low | — | — | v1.0 |
| NF004 | 표시 1초 | UX | Should | Med | — | — | v1.0 |
| NF005 | CPD 60초 | 성능 | Could | High | Euro NCAP | 평가 | v2.0 |
| C001 | KMVSS | 제약 | Must | Low | KMVSS [[9]](https://www.law.go.kr/LSW/lsInfoP.do?lsId=007939) | **강제** | v1.0 |
| C002 | FMVSS | 제약 | Must | Low | FMVSS [[10]](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206) | **강제** | v1.0 |
| C003 | ECE R11 | 제약 | Must | Low | ECE R11 [[30]](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354) | **강제** | v1.0 |
| C004 | Euro NCAP | 제약 | Could | High | Euro NCAP [[2]](https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf) | **평가** | v2.0 |

---

## 11. 검증 기준

| ID | 검증 방법 | 합격 기준 |
|----|-----------|-----------|
| F001 | 좌/우 개별 조작 → 해당 측만 잠금/해제 | 10회 100% |
| F002 | 시동 OFF → 10분 경과 → 해제 확인 | 10회 100% |
| F003 | 9 V 이하 → 기계적 해제 → 도어 개방 | 10회 100% |
| F004 | 에어백 신호 시뮬레이션 → 해제 시간 측정 | ≤500 ms, 20회 100% |
| F005 | 활성화 → OFF → ON → 설정 유지 확인 | 10회 100% |
| F006 | 차일드락 ON → 윈도우 독립 조작 확인 | 10회 100% |
| F007 | 후측방 시뮬레이션 → 차단 → 해소 → 해제 | ≤2초, 10회 100% |
| F008 | 신생아 더미(담요, 호흡 시뮬레이터) → 감지 시간 | ≤60초, 5회 100% |
| F009 | 잠금 → 초기 경고 시간 측정 | ≤15초, 10회 100% |
| F010 | 단계적 경고 시작·간격·지속 시간 | 90초 이내, 1분 간격, ≥20분 |
| F011 | 잠금 → 개입 실행 시간 | ≤10분, 5회 100% |
| F012 | 고장 시뮬레이션 → 경고 → Fail-safe 전환 | 5회 100% |
| NF001 | 결함 주입(Fault Injection) → 개방 경로 확보 | 10개 시나리오 전수 |
| NF002 | 10,000회 연속 실행 → 실패 수 | <1회 |
| NF003 | 오실로스코프 버튼→완료 측정 | ≤200 ms, 100회 평균 |
| NF005 | 더미(30~60 회/분) → 감지 시간 | ≤60초, 5회 100% |

---

## 참고문헌

### 현대자동차그룹 (한국어)

| No. | 출처 | URL |
|-----|------|-----|
| [1] | 현대차그룹 — 레이더 기반 후석 승객 알림 시스템 | https://www.hyundai.co.kr/story/CONT0000000000002988 |
| [1a] | 전자신문 — 현대모비스, 레이더로 車 승객 감지율 향상 (美 주파수 승인) | https://www.etnews.com/20210816000062 |
| [6] | 현대차그룹 — ADAS 종합 (SEA 포함) | https://www.hyundai.co.kr/story/CONT0000000000005027 |
| [6a] | 현대차그룹 뉴스룸 — 싼타페 세계 최초 공개 (SEA 포함) | https://www.hyundaimotorgroup.com/ko/news/CONT0000000000104603 |
| [7] | 현대차그룹 — ROA 최초 적용 | https://www.hyundai.co.kr/story/CONT0000000000000750 |
| [7c] | 제네시스 — G90 하이라이트 (SEA) | https://www.genesis.com/kr/ko/models/luxury-sedan-genesis/g90/highlights.html |
| [7d] | 제네시스 — G80 안전 (SEA) | https://www.genesis.com/kr/ko/models/luxury-sedan-genesis/g80/safety.html |
| [7e] | 제네시스 — GV70 하이라이트 (ROA 레이더) | https://www.genesis.com/kr/ko/models/luxury-suv-genesis/gv70/highlights.html |
| [7f] | 제네시스 뉴스룸 — GV70 보도자료 | https://newsroom.genesis.com/ko-ko/genesis-gv70-kr/ |
| [7g] | 현대차그룹 — Euro NCAP 2026 CPD 대응 | https://www.hyundaimotorgroup.com/ko/story/CONT0000000000202655 |
| [17] | 현대차그룹 — ROA·차일드락 기술 상세 | https://www.hyundaimotorgroup.com/ko/story/CONT0000000000002988 |
| [33] | 현대 블루링크 — 안전 보안 서비스 | https://www.hyundai.com/kr/ko/digital-customer-support/app/myhyundai/bluelink/bluelink-safety |

### 기아 (한국어)

| No. | 출처 | URL |
|-----|------|-----|
| [6b] | 기아 — EV4 특징 (SEA) | https://www.kia.com/kr/vehicles/ev4/features |
| [6c] | 기아 매뉴얼 — SEW | https://ownersmanual.kia.com/docview/webhelp/Kia/c429b918-82e9-4012-a3c6-9d8a555ed531/topics/t00178.html |
| [6d] | 기아 매뉴얼 — 후석 승객 알림 | https://ownersmanual.kia.com/docview/webhelp/doc/3b9297d9-9fa6-4708-b13c-fe72d65abdd0/topics/chapter4_5.html |
| [6e] | Kia Connect — 후석 승객 알림 | https://connect.kia.com/kr/01_service/bseat.html |
| [17a] | 기아 매뉴얼 — 전자식 차일드 락 (K5 DL3 2024) | https://ownersmanual.kia.com/full_webhelp/DL3/2024/ko_KR/topics/t00436.html |
| [17b] | 기아 매뉴얼 — 전자식 차일드 락 **(빈 페이지)** | https://ownersmanual.kia.com/docview/webhelp/doc/0eead1ad-2b89-4fc3-b186-e44c8d5239cd/topics/t00563.html |

### 테슬라

| No. | 출처 | URL |
|-----|------|-----|
| [12] | Model 3 매뉴얼 — 어린이 보호 잠금 (한국어) | https://www.tesla.com/ownersmanual/model3/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html |
| [12a] | Model Y 매뉴얼 — 어린이 보호 잠금 (한국어) | https://www.tesla.com/ownersmanual/2020_2024_modely/ko_kr/GUID-7A32EC01-A17E-42CC-A15B-2E0A39FD07AB.html |
| [19] | Model 3 매뉴얼 — Child Left Alone Detection (EEA) | https://www.tesla.com/ownersmanual/model3/en_is/GUID-61E5B0E4-3595-4D66-AA4A-188F3ED6DD49.html |
| [20] | Tesla Support — Door Lockout Recall 23V-862 | https://www.tesla.com/support/vehicle-firmware-correct-door-lockout-functionality |

### 수입 브랜드

| No. | 출처 | URL |
|-----|------|-----|
| [13] | BMW USA — Owner's Manuals Portal | https://www.bmwusa.com/owners-manuals.html |
| [14] | Mercedes USA — EQS SUV Child Safety Locks | https://www.mbusa.com/en/owners/manuals/eqs-suv-2023-03-x296-mbux/child-safety-locks/activatingdeactivating-the-child-safety-lock-for-the-rear-doors |
| [14b] | Mercedes — T-Class Manual PDF (p.51) | https://static.oneweb.mercedes-benz.com/css-oom-assets/en-is/pdf/mercedes-t-class-fjolnota-b%C3%ADll-2023-september-t420-mbux-owners-manual-1.pdf |
| [14c] | 메르세데스-벤츠 코리아 — 매뉴얼 포털 | https://www.mercedes-benz.co.kr/passengercars/services/manuals.html |
| [16] | 볼보 코리아 — 어린이 안전 잠금장치 | https://www.volvocars.com/ko-kr/support/car/v60/article/b0c5c9f1a031562dc0a8015155ab0c36/ |
| [16a] | 볼보 — EX90 Features | https://www.volvocars.com/us/cars/ex90-electric/features/ |
| [16c] | 볼보 — EX90 Child Lock FAQ **(비활성)** | https://volvo.custhelp.com/app/answers/detail/a_id/10561/~/activating-the-child-lock-in-ex90 |

### NHTSA

| No. | 출처 | URL |
|-----|------|-----|
| [13a] | 해석서 11345WKM — 2단계 핸들 분석 | https://www.nhtsa.gov/interpretations/11345wkm |
| [13b] | 리콜 25V-106 — BMW X3 잠금 모듈 | https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V106-5920.PDF |
| [14a] | 리콜 17V-816 — Mercedes GLE/GLS/S-Class | https://static.nhtsa.gov/odi/rcl/2017/RCMN-17V816-7362.pdf |
| [15] | TSB MC-10250561 — 아우디 도어 잠금 | https://static.nhtsa.gov/odi/tsbs/2024/MC-10250561-0001.pdf |
| [15a] | TSB MC-10241239 — 아우디 Q3 B14FF29 | https://static.nhtsa.gov/odi/tsbs/2023/MC-10241239-0001.pdf |
| [16d] | 리콜 19V-849 — 볼보 도어 래치 | https://static.nhtsa.gov/odi/rcl/2019/RCLRPT-19V849-4591.PDF |
| [18] | PE25010 — Tesla Model Y 도어 핸들 | https://static.nhtsa.gov/odi/inv/2025/INOA-PE25010-18817.pdf |
| [18a] | PE25010 — 기록 요청서 | https://static.nhtsa.gov/odi/inv/2025/INIM-PE25010-23199.pdf |
| [18b] | DP25002 — Tesla Model 3 비상 탈출 | https://static.nhtsa.gov/odi/inv/2025/INOA-DP25002-34954.pdf |
| [20a] | 리콜 23V-862 — Tesla S/X Lockout | https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23V862-1183.PDF |
| [22] | NHTSA — Heatstroke Prevention | https://www.nhtsa.gov/campaign/heatstroke |
| [32] | NHTSA — Unattended Child Reminder Systems (DOT HS 812 187) | https://www.nhtsa.gov/sites/nhtsa.gov/files/812187_unattendedchildremindersystems.pdf |

### 법령·표준

| No. | 출처 | URL |
|-----|------|-----|
| [2] | Euro NCAP — CPD Protocol v1.3 (2024.09) | https://www.euroncap.com/media/83740/euro-ncap-cpd-test-and-assessment-protocol-v13.pdf |
| [5] | 생활법령 — 어린이통학버스 안전설비 | https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=690&ccfNo=1&cciNo=2&cnpClsNo=2 |
| [8] | 국가법령 — 도로교통법 제53조 (법률 제15807호) | https://www.law.go.kr/LSW/lsInfoP.do?lsiSeq=202947 |
| [8a] | 정책브리핑 — SCC 의무화 | https://www.korea.kr/news/policyNewsView.do?newsId=148860134 |
| [9] | 국가법령 — KMVSS | https://www.law.go.kr/LSW/lsInfoP.do?lsId=007939 |
| [10] | eCFR — FMVSS 206 | https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.206 |
| [11] | KATRI — KNCAP 소개 | https://katri.or.kr/web/contents/katri10201.do |
| [26] | 국가법령 — 도로교통법 제50조 | https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EB%8F%84%EB%A1%9C%EA%B5%90%ED%86%B5%EB%B2%95/%EC%A0%9C50%EC%A1%B0 |
| [27] | 생활법령 — 카시트 의무착용 | https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=690&ccfNo=1&cciNo=2&cnpClsNo=1 |
| [28] | 생활법령 — 어린이통학버스 안전관리 | https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=690&ccfNo=1&cciNo=2&cnpClsNo=3 |
| [29] | KNCAP | https://www.kncap.org/ |
| [30] | EUR-Lex — ECE R11 | https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:42019X1354 |
| [31] | Euro NCAP — Occupant Monitoring Protocol v1.0 (2026) | https://www.euroncap.com/media/85820/euro-ncap-protocol-safe-driving-occupant-monitoring-v10.pdf |

### 학술·통계

| No. | 출처 | URL |
|-----|------|-----|
| [3] | 이예호 외 — 차량 도어 래치 작동력 수식, 한국소음진동공학회 (2020) | https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE09306310 |
| [4] | Continental — CPD Feature (2023.04) | https://www.continental.com/en/press/press-releases/20230412-continental-cpd/ |
| [21] | McLaren et al. — Heat Stress from Enclosed Vehicles, *Pediatrics* (2005) | https://pubmed.ncbi.nlm.nih.gov/15995010/ |
| [23] | NoHeatstroke.org — Pediatric Vehicular Heatstroke Deaths (1998~2025) | https://www.noheatstroke.org/ |
| [24] | TAAS — 어린이 교통사고 통계 | https://taas.koroad.or.kr/sta/acs/gus/selectChildTfcacd.do?menuId=WEB_KMP_OVT_MVT_TAS_CHT |
| [25] | e-나라지표 — 자동차 등록 현황 (2025.01) | https://www.index.go.kr/unity/potal/main/EachDtlPageDetail.do?idx_cd=1257 |

### 특허

| No. | 출처 | URL |
|-----|------|-----|
| [P1] | 현대 — Active Door Lock System (US20140081529A1) | https://patents.google.com/patent/US20140081529A1/en |
| [P2] | 현대·기아 — Safety Exit Assist (US10704301B2) | https://patents.google.com/patent/US10704301B2/en |
| [P3] | 기아 — Electronic Child Security Lock (KR19980029854A) | https://patents.google.com/patent/KR19980029854A/en |
| [P4] | BMW/MG Rover — Auto Child Lock (EP0978614A2, Withdrawn) | https://patents.google.com/patent/EP0978614A2/en |
| [P5] | Daimler — Door Lock 폼 댐핑 (EP1207254A1) ⚠️ 차일드락 전용 아님 | https://patents.google.com/patent/EP1207254A1/en |
| [P6] | FCA — Electronic Child Safety Locks (US6157090A) | https://patents.google.com/patent/US6157090A/en |
| [P7] | Magna — Powered Door Latch (US6764113B1) | https://patents.google.com/patent/US6764113B1/en |
| [P8] | Magna — SMA Actuator Lock (US7364211B2) | https://patents.google.com/patent/US7364211B2/en |
| [P9] | Continental — Crash Auto Release (US9334681B2) | https://patents.google.com/patent/US9334681B2/en |

---

## 부록 A: 출처 유형 분류

| 유형 | 해당 번호 |
|------|-----------|
| 현대차그룹 공식 | [1], [6], [6a], [7], [7c]~[7g], [17], [33] |
| 기아 공식 | [6b]~[6e], [17a], [17b] |
| 테슬라 공식 | [12], [12a], [19], [20] |
| 수입 브랜드 매뉴얼 | [13], [14], [14b], [14c], [16], [16a] |
| 정부 법령 (한국) | [5], [8], [8a], [9], [26]~[28] |
| 정부 법령 (미국/유럽) | [10], [30] |
| NHTSA | [13a], [13b], [14a], [15], [15a], [16d], [18], [18a], [18b], [20a], [22], [32] |
| Euro NCAP | [2], [31] |
| 소비자 평가 (한국) | [11], [29] |
| 언론 보도 | [1a] |
| 학술·통계 | [3], [4], [21], [23]~[25] |
| 특허 | [P1]~[P9] |

## 부록 B: 브랜드별 한국어 용어

| 브랜드 | 용어 | 출처 |
|--------|------|------|
| 현대/기아/제네시스 | 전자식 차일드 락 | [17][17a] |
| 테슬라 | 어린이 보호 잠금 | [12] |
| 볼보 | 어린이 안전 잠금장치 | [16] |
| 메르세데스-벤츠 | 어린이 보호 장치 | [14c] |
| BMW | (한국어 미제공) | — |
| 아우디 | (한국어 미제공) | — |
