---
name: part-attr-dictionary
description: 부품 카테고리별(5개 Lv 1 / 32개 Lv 2) Key=Value 속성 사전. 33개 표준 키 나열 우선순위(1. TYP ~ 33. HAZ), WID 통일, DIM 최소화 원칙, 자연어 Value 표기 기준을 제공하여 부품 사양 작성·정규화·검토 시 사용합니다.
---
# 부품 카테고리별 Key=Value 속성 사전

## 1. 핵심 반영 기준

- **33개 표준 Key 나열 우선순위 적용:** 모든 `Key=Value|Key=Value|...` 문자열과 역할 설명은 확정된 엔지니어링 우선순위(`1. TYP` → `33. HAZ`) 순으로 정렬한다.
- **3글자 코어 Key 통일 (`W` → `WID`):** 폭 키를 `WID`로 통일해 `FLW=`와의 문자열 검색 충돌을 방지하고 `LEN`, `DIA`, `THK`와 3글자 규격을 맞춘다.
- **DIM 사용 최소화 원칙:** 구체 치수 Key(`WID`, `LEN`, `DIA`, `ID`, `OD`, `THK`)를 우선 적용하고, 구체 치수로 표현하기 어렵거나, 다중·복합 치수 및 전선·커넥터 규격(`DIM=xx AWG`)을 표현해야 하는 경우 `DIM`을 사용한다.
- **자연어 Value 표기 적용:** Value는 실무에서 일반적으로 통용되는 표현에 대해 축약이 가능하다. (예: `STS304`, `250 bar`)

## 2. 33개 표준 Key 사전 및 나열 우선순위 (`1` ~ `33`)

### ① 형상·식별 및 핵심 치수 (1 ~ 9)

1. `TYP`: 종류/형상/기능/구동·보강 타입
2. `THD`: 나사 호칭/규격 또는 적용 나사 호칭
3. `DIA`: 지름/선경/코일경
4. `ID`: 내경
5. `OD`: 외경
6. `WID`: 폭
7. `THK`: 두께
8. `LEN`: 길이/자유장/행정거리
9. `DIM`: 다중·복합 치수 및 전선 규격(`xx AWG`)

### ② 소재·강도·표면 및 규격 (10 ~ 15)

10. `MAT`: 재질/컴파운드/절연재
11. `GRD`: 강도등급/등급/규격등급/씰·베어링 등급
12. `COT`: 표면처리/코팅/표면마감
13. `HRD`: 경도
14. `LCK`: 풀림방지 방식/유무
15. `SPC`: 규격/사양/모듈·잇수/호칭사양

### ③ 연결·실장·패키지 (16 ~ 20)

16. `CON`: 포트/연결규격/회로·극투
17. `MNT`: 고정/실장/마운팅 방식
18. `PIN`: 핀 수/심선 수
19. `GND`: 성별(수/암)
20. `PKG`: 패키지/풋프린트/사이즈

### ④ 전기·유체·성능·환경 (21 ~ 33)

21. `VLT`: 정격/공급/코일 전압
22. `CUR`: 정격 전류
23. `SIG`: 출력신호/통신/인터페이스/제어방식
24. `PRS`: 작동/최대/정격 압력
25. `FLW`: 유량/배제용적
26. `RPM`: 정격/최대 회전수
27. `LOD`: 하중/추력/토크
28. `RNG`: 측정/체결/작업 범위
29. `TMP`: 사용 온도
30. `IP`: 방진·방수 등급
31. `VAL`: 공칭값/오차율
32. `UNT`: 포장 단위/용량·수량
33. `HAZ`: 위험물(MSDS)/보관·유효기간 관리 여부

## 3. Lv 1 / Lv 2 품목별 Key 매핑 및 자연어 Value 예시 (총 32개)

### [체결 부품] (11개)

| Lv 2 분류 | Key 목록 (우선순위 순) | 자연어 Value 예시 |
| :--- | :--- | :--- |
| 나사 | `THD\|LEN\|MAT\|GRD\|COT` | `THD=M6x1.0\|LEN=20mm\|MAT=스테인리스 304\|GRD=A2-70\|COT=부동태화` |
| 볼트 | `THD\|LEN\|MAT\|GRD\|COT` | `THD=M10x1.5\|LEN=35mm\|MAT=탄소강 S45C\|GRD=8.8\|COT=아연도금` |
| 너트 | `THD\|MAT\|GRD\|COT\|LCK` | `THD=M10x1.5\|MAT=스테인리스 304\|GRD=A2-70\|COT=부동태화\|LCK=나일론 인서트` |
| 와셔 | `THD\|ID\|OD\|THK\|MAT\|COT` | `THD=M6\|ID=6.4mm\|OD=12.5mm\|THK=1.6mm\|MAT=스테인리스 304\|COT=부동태화` |
| 인서트 | `THD\|LEN\|MAT\|COT\|LCK` | `THD=M6x1.0\|LEN=1.5D (9mm)\|MAT=스테인리스 304\|COT=부동태화\|LCK=풀림방지 적용` |
| 리벳 | `DIA\|LEN\|MAT\|COT` | `DIA=4.0mm\|LEN=10mm\|MAT=알루미늄\|COT=아노다이징` |
| 핀 | `DIA\|LEN\|MAT\|COT` | `DIA=6mm\|LEN=30mm\|MAT=공구강 SK4\|COT=무처리(연마)` |
| 키 | `LEN\|DIM\|MAT\|COT` | `LEN=40mm\|DIM=8x7mm\|MAT=기계구조용탄소강 SM45C\|COT=흑착색` |
| 멈춤링 | `TYP\|DIA\|THK\|MAT\|COT` | `TYP=축용(외부)\|DIA=20mm\|THK=1.2mm\|MAT=스프링강 SK5\|COT=인산염피막` |
| 클램프 | `TYP\|WID\|MAT\|COT\|RNG` | `TYP=호스 클램프\|WID=12mm\|MAT=스테인리스 304\|COT=부동태화\|RNG=16~25mm` |
| 기타 | `TYP\|LEN\|MAT\|COT` | `TYP=원통형 스페이서\|LEN=15mm\|MAT=알루미늄 6061\|COT=경질 아노다이징` |

### [배관부품] (5개)

| Lv 2 분류 | Key 목록 (우선순위 순) | 자연어 Value 예시 |
| :--- | :--- | :--- |
| 유압 배관 및 튜브 | `TYP\|OD\|THK\|MAT\|SPC\|PRS` | `TYP=심리스 튜브\|OD=12.7mm\|THK=1.65mm\|MAT=스테인리스 316L\|SPC=ASTM A269\|PRS=250 bar` |
| 유압 호스 | `TYP\|ID\|MAT\|GRD\|SPC\|PRS\|TMP` | `TYP=고압 유압 호스\|ID=12.7mm\|MAT=합성고무(NBR)\|GRD=2선 브레이드\|SPC=SAE 100R2\|PRS=275 bar\|TMP=-40~100℃` |
| 유압 피팅 | `TYP\|MAT\|COT\|SPC\|CON` | `TYP=직결 스트레이트\|MAT=스테인리스 316\|COT=부동태화\|SPC=JIC 37도 플레어\|CON=9/16-18 UNF` |
| 유압 모터 | `TYP\|CON\|PRS\|FLW\|RPM\|LOD` | `TYP=액셜 피스톤 모터\|CON=SAE A 플랜지\|PRS=210 bar\|FLW=45 cc/rev\|RPM=2500 rpm\|LOD=110 N·m` |
| 밸브 | `TYP\|CON\|VLT\|PRS\|FLW` | `TYP=3포트 2위치 솔레노이드 밸브\|CON=PT 1/4\|VLT=DC 24V\|PRS=210 bar\|FLW=30 L/min` |

### [전자부품] (7개)

| Lv 2 분류 | Key 목록 (우선순위 순) | 자연어 Value 예시 |
| :--- | :--- | :--- |
| 센서 | `TYP\|CON\|VLT\|SIG\|RNG\|IP` | `TYP=압력 센서\|CON=M12 4핀\|VLT=DC 24V\|SIG=4~20mA 아날로그\|RNG=0~250 bar\|IP=IP67` |
| 액추에이터 | `TYP\|LEN\|VLT\|CUR\|SIG\|LOD` | `TYP=전동 리니어 액추에이터\|LEN=100mm\|VLT=DC 24V\|CUR=3A\|SIG=PWM 제어\|LOD=1500N` |
| 스위치 | `TYP\|CON\|MNT\|VLT\|CUR\|IP` | `TYP=토글 스위치\|CON=쌍극쌍투(DPDT)\|MNT=패널 마운트(Ø12mm)\|VLT=AC 250V\|CUR=5A\|IP=IP67` |
| 커넥터 | `TYP\|DIM\|SPC\|MNT\|PIN\|GND\|VLT\|CUR` | `TYP=원형 커넥터\|DIM=16~20 AWG\|SPC=MIL-DTL-26482 (MS3116)\|MNT=케이블 체결형\|PIN=19핀\|GND=플러그(수)\|VLT=500V\|CUR=7.5A` |
| 와이어 및 케이블 | `TYP\|DIM\|MAT\|SPC\|PIN\|VLT\|TMP` | `TYP=차폐 케이블\|DIM=1.5mm² (16 AWG)\|MAT=불소수지(PTFE)\|SPC=MIL-W-22759\|PIN=4심\|VLT=600V\|TMP=-55~200℃` |
| PCB 컴포넌트 | `TYP\|MNT\|PKG\|VLT\|CUR\|VAL` | `TYP=칩 저항\|MNT=표면실장(SMT)\|PKG=0603 (1608 미터법)\|VLT=75V\|CUR=0.1A\|VAL=10kΩ ±1%` |
| HMI 및 디스플레이 | `TYP\|DIM\|SPC\|VLT\|SIG\|IP` | `TYP=산업용 TFT LCD\|DIM=10.1인치 (1280×800)\|SPC=야간투시 호환(NVIS B)\|VLT=DC 12V\|SIG=LVDS\|IP=전면 IP65` |

### [기계부품] (5개)

| Lv 2 분류 | Key 목록 (우선순위 순) | 자연어 Value 예시 |
| :--- | :--- | :--- |
| 베어링 | `TYP\|ID\|OD\|WID\|GRD\|SPC` | `TYP=깊은 홈 볼 베어링\|ID=25mm\|OD=52mm\|WID=15mm\|GRD=양면 고무씰 / C3 틈새\|SPC=6205` |
| 동력 전달 장치 | `TYP\|ID\|OD\|WID\|MAT\|GRD\|COT\|SPC` | `TYP=평기어(스퍼 기어)\|ID=20mm\|OD=44mm\|WID=15mm\|MAT=크롬몰리브덴강 SCM415\|GRD=침탄열처리 HRC 58\|COT=흑착색\|SPC=모듈 2.0 / 20치` |
| 스프링 | `TYP\|DIA\|OD\|LEN\|MAT\|COT\|LOD` | `TYP=압축 코일 스프링\|DIA=2.0mm\|OD=18mm\|LEN=45mm\|MAT=피아노선(SWP)\|COT=아연도금\|LOD=85N` |
| 실링 컴포넌트 | `TYP\|DIM\|MAT\|HRD\|SPC\|TMP` | `TYP=운동용 오링(O-Ring)\|DIM=선경 3.53 × 내경 24.99mm\|MAT=불소고무(FKM)\|HRD=Shore A 75\|SPC=AS568-214\|TMP=-20~200℃` |
| 손잡이 및 핸들 | `TYP\|LEN\|MAT\|COT\|MNT` | `TYP=보우 핸들\|LEN=120mm\|MAT=알루미늄 6061\|COT=블랙 아노다이징\|MNT=배면 탭 체결(M6)` |

### [액세서리] (4개)

| Lv 2 분류 | Key 목록 (우선순위 순) | 자연어 Value 예시 |
| :--- | :--- | :--- |
| 로프 및 스트랩 | `TYP\|DIA\|WID\|LEN\|MAT\|LOD` | `TYP=웨빙 스트랩\|WID=50mm\|LEN=3000mm\|MAT=폴리에스터\|LOD=2000kg` |
| 패드 및 발 | `TYP\|DIM\|MAT\|HRD\|MNT\|LOD` | `TYP=방진 패드\|DIM=100×100×20mm\|MAT=클로로프렌 고무(CR)\|HRD=Shore A 60\|MNT=무고정 거치형\|LOD=500kg` |
| 공구 | `TYP\|MAT\|COT\|SPC\|MNT\|RNG` | `TYP=토크 렌치\|MAT=크롬바나듐강\|COT=크롬도금\|SPC=1/2인치 드라이브\|MNT=사각 드라이브 호환\|RNG=20~200 N·m` |
| 소모품 | `TYP\|GRD\|SPC\|TMP\|UNT\|HAZ` | `TYP=다목적 항공·방산 그리스\|GRD=NLGI 2호\|SPC=MIL-PRF-81322\|TMP=-54~177℃\|UNT=400g 카트리지\|HAZ=MSDS 대상(위험물)` |

## 4. 적용 및 출력 가이드

- 사양 문자열 생성·정규화 시 해당 Lv 2 품목의 필수 Key 매핑을 참조한다.
- 모든 `Key=Value` 항목은 1~33번 우선순위 순서로 정렬하고 `|` 구분자로 연결한다.
- 해당 없는 키는 공란(Sparse)으로 두고 생략한다.
- 각 품목에 대해 반드시 위의 자연어 Value 예시를 적용해야 하는 것은 아니다.
- 필요한 경우, 부품의 사양 표기를 위해 예시에 사용된 이외의 적합한 Key를 사용할 수 있다.
- 치수는 공칭 치수 기준을 우선으로 한다.
