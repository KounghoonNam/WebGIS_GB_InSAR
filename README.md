# 경북 산불피해 급경사지 InSAR 감시·실증 WebGIS

2025년 3월 경북 산불 피해 급경사지의 Sentinel-1 InSAR 사면 방향 변위, 실증 후보 선정 결과, 영양군 석보면 포산리 실증지 3D 디지털 트윈(시험판).

- WebGIS: `index.html` — 피해 급경사 구획 InSAR 사면 방향 속도, 2σ 이상 활동 구획, 실증 후보 30곳, 포산리 실증 구획·AI 멀티센서 노드(설치 계획), 변위·일강우·OPTRAM 시계열
- 3D 디지털 트윈: `twin/posan_twin.html` — 5 m DEM, 항공영상, InSAR 변위 층, 센서 노드, 강우·RISS 안전율 도구
- AI 멀티센서 자료 형식: `data/sensor_template.csv` — 두 화면의 '센서 자료 불러오기'로 노드별 시계열과 4단계 판정을 표시함

자료 출처: Sentinel-1·Sentinel-2(Contains modified Copernicus Sentinel data), 기상청 AWS 312 일강수량, 바탕 지도 Esri World Imagery·© OpenStreetMap, 트윈 항공영상 © 국토교통부 브이월드.
센서 노드 위치는 설치 계획(안)이며, 화면의 판정은 기술 검토용으로 공식 위험 등급이 아님.
