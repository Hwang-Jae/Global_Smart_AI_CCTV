\# Global Smart AI CCTV Control Tower



> 글로벌 사업장(174\~350CH)의 실시간 RTSP CCTV 스트림을 통합 모니터링하고, \*\*OpenCV + OpenVINO YOLO11n + Gemini VLM + ClickHouse/ChromaDB\*\* 기반의 2단계 AI 필터링으로 이상 징후를 선별 관제하는 스마트 안전 관제 플랫폼입니다.



\*(※ 본 저장소의 `index.html`은 외부 공개용 정적 목업이며, 실제 사업장 IP/NVR 접속 정보는 마스킹되어 있습니다.)\*



\---



\## 1. 핵심 관제 컨셉 (3-Stage Monitoring Flow)



```text

\[1단계] 전체 CCTV 월 (Port 8000 · wall)

&#x20;  └── 전 사업장 전체 채널 시분할(LRU) 스냅샷 표출 + OpenCV/YOLO 1차 감지 + Gemini VLM 판독

&#x20;         ↓ (요약 통계 · AI 경보 동기화)

\[2단계] AI 선별 관제탑 (Port 8002 · tower)

&#x20;  └── 글로벌/권역별 지도, 사업장 가동률 KPI, AI 이상 추이 차트, 우선순위 경보 센터

&#x20;         ↓ (이상 구역 클릭 시 독립 팝업 호출)

\[3단계] 상세 실시간 뷰어 (Port 8001 · detail)

&#x20;  └── 특정 채널 1개를 우선순위(priority=1)로 단독 연결하여 지연 없는 실시간 영상 및 HD 전환 제공

```



\---



\## 2. 주요 화면 구성



1\. \*\*AI 선별 관제탑 (Map View)\*\*

&#x20;  - \*\*Global AI Safety \& Security Pulse:\*\* 전체 가동 채널(`160 / 174 CH`), AI 안전 지수, 주의 거점, 미확인 경보, 당일 VLM 호출량, 오탐 억제 벡터 패턴 수\[cite: 6]

&#x20;  - \*\*Interactive Plant Map:\*\* Global / Korea / China / India / Europe / America 권역 필터 및 거점 상태 마커(정상·주의·위험)\[cite: 6]

&#x20;  - \*\*AI Anomaly \& Motion Trend:\*\* 1차 움직임 포착 건수 대비 2차 VLM 판독 건수 추이 및 오탐 억제율 시각화\[cite: 6]

&#x20;  - \*\*Global NVR \& AI Mesh / Site Ranking:\*\* 파이프라인 헬스체크(`RTSP → OpenCV → VLM → ClickHouse`) 및 사업장별 안전도 순위\[cite: 6]



2\. \*\*전체 CCTV 월 (Wall View)\*\*

&#x20;  - \*\*다분할 그리드 및 NVR 탭:\*\* 4 / 9 / 16 / 25 / 36 / 64분할 전환, 사업장 NVR 탭별 정상/전체 카운트 배지, 구역명/채널 실시간 검색\[cite: 7]

&#x20;  - \*\*NO SIGNAL / 404 채널 보호:\*\* 미연결·404 응답 채널에 대해 점진적 장기 백오프(15s → 60s → 5m → 30m)를 적용해 스레드 고갈 방지\[cite: 7]

&#x20;  - \*\*AI 이상 로그 \& 벡터 검색 패널:\*\* 유사 사건 검색 및 정상(오탐) 패턴 벡터 등록으로 반복 오탐 자동 억제\[cite: 7]



\---



\## 3. 시스템 아키텍처 \& 기술 스택



| 영역 | 기술 스택 |

| :--- | :--- |

| \*\*Backend \& Streaming\*\* | Python, FastAPI, Uvicorn, OpenCV(FFmpeg TCP), 3-Port Role Split (`wall` / `detail` / `tower`) |

| \*\*Edge AI 1차 필터\*\* | Intel Core Ultra (iGPU/NPU), OpenVINO (`yolo11n\_openvino\_model`, `xpu`) |

| \*\*VLM 2차 판독\*\* | Google Gemini VLM (API 호출 주기·RPM·일일 토큰 예산 동적 제어) |

| \*\*Data \& Vector DB\*\* | ClickHouse (시계열 알람/통계 적재), ChromaDB (오탐 억제 및 유사 사건 벡터 검색) |

| \*\*Frontend\*\* | Vanilla HTML/CSS/JS, Chart.js, Font Awesome |



\---



\## 4. 성능 및 운영 안정화 전략



\- \*\*NVR 동시 세션 고갈 방지:\*\* NVR 1대당 동시 활성 RTSP 세션을 제한(LRU 순환 해제)하면서도, 브라우저는 직전 최신 프레임을 유지해 전체 화면을 끊김 없이 표출합니다.

\- \*\*3-포트 프로세스 분리:\*\* `SERVER\_ROLE` 환경변수로 AI 추론·모델 로드를 `8000`번(`wall`) 서버에만 집중시켜 `8001`·`8002` 노드의 메모리 점유율과 응답 지연을 낮췄습니다.

\- \*\*코덱/지연 예외 처리:\*\* 해외 거점 NVR의 HEVC(H.265) 디코딩 오류나 타임아웃 발생 시 표준 스트림 자동 폴백 및 스레드 즉시 반납 구조를 적용했습니다.

