# Shorts Factory

한국어 이슈 해설 쇼츠 제작용 원고·자막·검수 절차와 Codex 자동화 지침을 관리하는 저장소입니다.

## Codex 프로젝트 설정
- Codex 데스크톱에서 이 저장소를 **로컬 폴더로 열어** 프로젝트로 사용합니다. GitHub 연결만으로는 PC의 Typecast·CapCut을 조작할 수 없습니다.
- `AGENTS.md`는 영상+대본이 주어졌을 때 PC 조작으로 Typecast TTS를 생성하고 CapCut 편집 프로젝트를 저장하도록 Codex에 지시합니다.
- `.agents/skills/shorts-factory/SKILL.md`는 반복 제작 절차입니다. Codex에서 이 저장소를 열면 프로젝트 스킬로 사용할 수 있습니다.
- Typecast 목소리는 **필재, 1.2배속, 쉼 0**으로 저장했습니다. 영어 원음의 발화 타임코드에 맞춰 한국어 자막을 만들고 원음은 유지하도록 했습니다.
- 글꼴, Shorts 안전 여백, 제목·자막 배치, 강조 효과, 무료 효과음 기본값은 `config/shorts-visual-style.md`에 저장했습니다.
- 실제 자막·제목·음악·효과음까지 CapCut 타임라인에서 편집하고, 편집 가능한 CapCut 프로젝트를 저장합니다.
- 처음 한 번 Typecast에 로그인하면 다음부터 영상 파일과 대본을 주고 제작을 요청할 수 있습니다.

## 폴더
- `AGENTS.md`: 매번 적용할 Codex 프로젝트 지침
- `.agents/skills/shorts-factory/SKILL.md`: Typecast → CapCut 자동 제작 스킬
- `config/typecast-voice.md`: 반복 사용할 TTS 목소리와 말투
- `config/shorts-visual-style.md`: 글꼴·제목/자막 위치·강조·효과음 스타일
- `topics/`: 출처와 함께 정리한 주제별 팩트시트
- `scripts/`: 내레이션·장면·제목·설명
- `captions/`: SRT 자막
- `workflow.md`: 반복 제작 및 검수 절차
- `trends/`: 날짜와 필터를 기록한 Shorts 트렌드 스냅샷
- `outputs/<episode>/`: 원본 영상, Typecast 음성, CapCut 프로젝트, 최종 MP4를 로컬에 저장

## 비용과 게시
Typecast 무료 플랜은 다운로드 크레딧이 최초 3,000(약 5분)이고, 무료로 내려받은 결과물은 출처 표기가 필요합니다. Typecast의 속도 조절이 유료로 잠겨 있으면 결제하지 않고 CapCut 무료 속도 조절을 확인하며, 무료 방법이 없으면 멈춥니다. 크레딧이 모자라거나 유료 기능이 요구되면 자동화는 멈춥니다. 실행 시 화면에서 조건을 다시 확인합니다.

`outputs/`는 `.gitignore` 처리되어 로컬에만 남습니다. 원본 영상·오디오·CapCut 프로젝트·렌더 파일을 공개 저장소에 올리지 않습니다. 공개 게시 전에 사실, 자막, 사용 권리와 Typecast 출처 표기를 확인합니다. 자동 업로드·게시하지 않습니다.
