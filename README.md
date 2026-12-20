# anscjf

**Urban Planning · Spatial Computing · AI Applications**

도시·건축 환경과 지역사회의 문제를 공간데이터로 분석하고, 분석 결과를 의사결정에 활용할 수 있는 AI·웹 서비스를 개발합니다.

## Selected Projects

| 프로젝트 | 주요 기능 및 개발 내용 | 링크 |
| :--- | :--- | :--- |
| **FINDER**<br>제주 오름 탐방 AI 에이전트 | Be My Agent 공모전 공동 개발 프로젝트. 오름 138곳의 공간정보·공공데이터·기상·위성 식생 자료를 통합한 MCP 서버입니다.<br>**주요 기여** · 지형 기반 일출·일몰 관측 시각 및 도착 목표 산정, 카카오맵 인근 음식점 검색 도구 개발 | [GitHub](https://github.com/ty571198/FINDER_oreum-mcp) |
| **겹 · GCL Modular AI**<br>모듈러 건축 설계 스튜디오 | 대지·기후 조건을 바탕으로 초기 건축 대안을 편집하고 구조(FEM)·일사·기류(CFD)·수량·비용을 비교합니다. 3D 모델, 도면, 렌더 및 보고서 생성을 지원합니다. | [GitHub](https://github.com/anscjf/gcl-modular-ai-server-public) |
| **기후길 · Resilience GIS**<br>기후 위험과 생활인프라 접근성 분석 | 평상시·폭염·결빙 조건의 보행 접근성을 분석하고 회복 거점의 입지와 대중교통·수요응답형 교통(DRT) 대안을 비교하는 GIS 웹앱입니다. | [GitHub](https://github.com/anscjf/resilience-gis-public)<br>[Live Demo](https://resilience-gis-free.onrender.com/) |
| **도토리 · dortory**<br>외국인 노동자 주거·통근 지원 | 서천군의 주거 조사 자료 2,459건과 사업장·작업 거점 376곳을 바탕으로 맞춤형 주거 비교, 왕복 통근 경로, 다국어 상담과 담당자 업무 관리를 연결합니다. | [GitHub](https://github.com/anscjf/dortory)<br>[Live Demo](https://dortory-seocheon.vercel.app/) |
| **한칸 · 할머니, 새로고침!**<br>배리어프리 웹툰과 디지털 주문 체험 | 고령층이 마주하는 키오스크의 어려움을 웹툰으로 다루고 직접 주문해 보는 체험을 연결합니다. 큰 글씨, 고대비, 컷 단위 읽기, 인물별 AI 음성 낭독 및 큰 글씨 PDF를 지원합니다. | [Live Demo](https://hankan-bokja.vercel.app/#home) |
| **Hear Seoul · 히어서울**<br>청음 공간 중심 서울 여행 플래너 | 서울의 청음 공간·LP 카페·음향 매장을 중심으로 관광지, 식당, 공연·전시를 연결하는 여행 서비스입니다. 지도 기반 코스 편집, 5개 언어 안내, 감상 기록 및 여행 다이어리 PDF 내보내기를 지원합니다. | [Live Demo](https://hear-seoul-local-2026.moonfe12.chatgpt.site/) |

## Technical Stack

| 영역 | 기술 및 분석 방법 |
| :--- | :--- |
| AI & Backend | Python · FastAPI · FastMCP · Claude API · Node.js |
| GIS & Spatial Analysis | GeoPandas · NetworkX · Rasterio · DEM · NDVI · OpenStreetMap |
| Web & 3D Visualization | JavaScript · Three.js · Blender · MapLibre GL · Leaflet |
| Computational Design | FEM · CFD · 일사량 분석 · 3D 모듈러 건축 |
| Data & Deployment | SQLite · Cloudflare D1 · Docker · Render · Vercel |
