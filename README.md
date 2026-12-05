# bespoke-ui

과업이 시작되는 자리부터 완료까지 살펴 화면 뼈대와 입력 흐름을 고른다. UI 문구, 타이포, 색, 간격, 렌더 검수까지 한 스킬에서 다룬다. 대담함은 구조에, 절제는 표면에.

A self-contained skill for task-specific interface design, implementation, and visual review.

## 설치

```sh
git clone https://github.com/a7garden/bespoke-ui ~/.claude/skills/bespoke-ui
```

## 쓰는 법

```
/bespoke-ui [앱 · 전체 화면 · 특정 화면/흐름] [explore | build | review]
```

| 모드 | 하는 일 |
| - | - |
| `explore` | 과업을 해부하고 구조가 다른 2~3안을 스케치해 하나를 추천한다 |
| `build` | 채택한 구조와 시각 방향을 구현한 뒤 렌더와 실제 과업을 확인한다 |
| `review` | 실제 화면에서 과업을 찾고, 진입점 후보별로 조작·복귀 결과 또는 확인하지 못한 이유를 남긴다 |

모드를 생략하면 요청에 따라 탐색은 `explore`, 구현·수정은 `build`, 기존 화면 검토는 `review`로 진행한다.

앱에서 인자 없이 실행하면 `전체 화면 검수`, 프로젝트의 대표 화면·흐름, `화면·흐름 직접 지정` 중에서 고를 수 있다. 메뉴에 없는 화면도 직접 적으면 된다. 범위를 이미 정했다면 `/bespoke-ui 전체 화면 review` 또는 `/bespoke-ui 설정의 알림 흐름 review`처럼 바로 시작한다.

입력·오류·완료 흐름에는 스킬 본문에 정리한 UX 지침을 바로 적용한다. 토스 원문은 출처이며, Hallmark는 신규 랜딩의 구성 참고 자료다. 외부 스킬을 설치하지 않으며 프로젝트 디자인 시스템을 우선한다.

## 파일

- `SKILL.md` 스킬 본문
- `references/data-shapes.md` 데이터 모양별 형태
- `references/patterns.md` 배치 비교와 입력 흐름 예시
- `references/visual-craft.md` 시각 방향, 문구, 모션, 렌더 검수
- `references/platform-interaction.md` 버튼과 스크롤, 모바일 안전 영역, 데스크톱 창 제어, 컨텍스트 UI, 로딩, 드래그 대안과 상태 전달

## License

MIT
