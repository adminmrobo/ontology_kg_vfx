# 개조 기록 — ontology_kg_vfx/index.html
- 날짜: 2026-11-19 · 도구: retrofit.py / check.py (onto-retrofit v1.3)
- 결과: 노드 77 · 관계 131 · 문헌 10 · 오류 0 · 경고 1
## 뼈대 밖 항목
- 그래프 시각화·헤어볼·VFX 3D 그래프·원근 투영·힘 배치·3D 층 배치 → backbone_ai에 시각화 topic이 없어 lab:area/graph에 걸었음
- 에이전트 → lab:area/systems
- 한계 노드(Limitation) 5개는 뼈대에 걸지 않음
## 페이지 계산값 (검산)
- 트리플 104 → 계층 규칙 +72 = 176 → 작업 규칙 +40 = 216
- 대결 A 크기 읽기 오차 2D 0% / 3D 16%, B 층 섞임 2D 63% / 3D 21% (engine.js, node로 재현)
## 사람이 할 일
- 등록부(KG_00_registry)에 새 ID 합치기
- 표지 그림 받으면 대체 표지 교체 (IMG_spec.md)
