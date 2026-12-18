# 지능형과학실 조감도·평면도

사이트: https://science-lab-3d-gray.vercel.app/

학생 실험대 6조(24석), 조별 디스플레이 현미경, 창측 실험 개수대와 눈세척기, 창틀 환풍기 4대, 천장 승강식 콘센트 6구를 갖춘 지능형과학실을 사진을 바탕으로 재구성한 페이지입니다.

- 조감도: Tripo AI 3D 모델로 꾸민 Three.js 장면(`tripo.html`을 메인 화면에 넣음). 끌어서 360° 회전, 확대, 시점 전환
- 콘센트 U/D 제어반: 실험대별 천장 승강식 콘센트(원통형, 실험대 위까지 내려옴)를 3D 조감도에서 올림·내림
- 디스플레이 현미경: 현미경·표본·배율을 골라 전자칠판 공유 화면 보기
- 평면도: 치수(12.0 × 8.4 m)와 천장 설비 표시
- Tripo 3D 실감 모형(`tripo.html`): Tripo AI로 만든 장비 3D 모델 9종을 평면도 배치대로 놓은 Three.js 장면. 조감도·교탁·학생 눈높이 시점, 콘센트 올림/내림

## Tripo 3D 모델 (`models/`)

2026-12-18 Tripo Studio(H3.0) 텍스트→3D로 생성하고, 웹용으로 면 수(1~2만 면)와 텍스처(512~1024px)를 줄인 GLB입니다.

| 파일 | 장비 |
|---|---|
| lab-table.glb | 학생 실험대 (4인용) |
| lab-stool.glb | 실험용 원형 의자 |
| display-microscope.glb | 디스플레이 현미경 |
| sink-unit.glb | 실험 개수대 (싱크 1구 단위) |
| eyewash.glb | 눈세척기 (개수대 상판 설치형, 제품 사진으로 생성) |
| exhaust-fan.glb | 창틀 환풍기 |
| teacher-desk.glb | 교사용 책상 |
| teacher-chair.glb | 교사용 의자 |
| ceiling-outlet.glb | 천장 승강식 콘센트 (스테인리스 원통형, 실험대 위까지 내려옴) |

※ 치수와 배치는 학교 표준 교실 기준 추정값입니다(실측 아님).

이전 3D 모형(Three.js): https://science-lab-3d-gray.vercel.app/3d.html
