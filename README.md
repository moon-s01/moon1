# Shorts Factory

한국어 이슈 해설 쇼츠 제작용 원고·자막·검수 절차와 Codex 자동화 지침을 관리하는 저장소입니다.

## Codex 프로젝트 설정
- Codex 데스크톱에서 이 저장소를 **로컬 폴더로 열어** 프로젝트로 사용합니다. GitHub 연결만으로는 PC의 Typecast·CapCut을 조작할 수 없습니다.
- `AGENTS.md`는 영상+대본이 주어졌을 때 PC 조작으로 Typecast TTS를 생성하고 CapCut 편집 프로젝트를 저장하도록 Codex에 지시합니다.
- `.agents/skills/shorts-factory/SKILL.md`는 반복 제작 절차입니다. Codex에서 이 저장소를 열면 프로젝트 스킬로 사용할 수 있습니다.
- 처음 한 번 Typecast에 로그인하고 `config/typecast-voice.md`에서 한국어 캐릭터를 선택해 이름을 저장합니다. 다음부터는 영상 파일과 대본을 주면 해당 음성을 재사용하도록 설정했습니다.

## 폴더
- `AGENTS.md`: 매번 적용할 Codex 프로젝트 지침
- `.agents/skills/shorts-factory/SKILL.md`: Typecast → CapCut 자동 제작 스킬
- `config/typecast-voice.md`: 한 번 선택해 반복 사용할 TTS 목소리와 말투
- `topics/`: 출처와 함께 정리한 주제별 팩트시트
- `scripts/`: 내레이션·장면·제목·설명
- `captions/`: SRT 자막
- `workflow.md`: 반복 제작 및 검수 절차
- `trends/`: 날짜와 필터를 기록한 Shorts 트렌드 스냅샷
- `outputs/<episode>/`: 원본 영상, Typecast 음성, CapCut 프로젝트, 최종 MP4를 로컬에 저장

## 비용과 게시
Typecast 무료 플랜은 다운로드 크레딧이 최초 3,000(약 5분)이고, 무료로 내려받은 결과물은 출처 표기가 필요합니다. 크레딧이 모자라거나 유료 기능이 요구되면 자동화는 멈춥니다. 무료 조건은 변동될 수 있으므로 실행 시 Typecast 화면에서 다시 확인합니다.

`outputs/`는 `.gitignore` 처리되어 로컬에만 남습니다. 원본 영상·오디오·CapCut 프로젝트·렌더 파일을 공개 저장소에 올리지 않습니다. 공개 게시 전에 사실, 자막, 사용 권리와 Typecast 출처 표기를 확인합니다. 자동 업로드·게시하지 않습니다.
