# CEO 주간업무 보고 PPT 스킬

CEO가 회장님께 보고하는 한국어 주간업무 자료를 작성하는 Codex 스킬입니다. 기존 **4:3 한 장, 4열 표**를 활용해 금주 실적과 차주 계획을 나란히 놓습니다. 결정이 필요한 안건은 해당 분야의 첫 행에 배치하고, 요청 사항과 기한을 차주 계획 셀 첫 줄에 표시합니다.

## 구성

| 파일 | 용도 |
| --- | --- |
| [SKILL.md](SKILL.md) | 날짜와 주차 산정, 문안 작성, PPTX 편집과 검수, 공개용 익명화 지침 |
| [샘플 PPTX](examples/weekly-report-sample.pptx) | P Company 명의의 편집 가능한 4:3 한 장 예시. 금주 실적, 차주 계획, 결정 요청에 가상 데이터를 사용했습니다. |

## 설치

GitHub에서 이 폴더를 내려받거나 저장소를 복제합니다. 아래 두 설치 방식 중 하나를 선택합니다. 설치 폴더에 `SKILL.md`와 `examples/`를 함께 둡니다.

### 현재 프로젝트에서 사용

프로젝트 루트에 `.agents/skills/` 폴더를 만들고, 그 안에 이 스킬 폴더를 복사합니다. 최종 경로는 `.agents/skills/weekly-business-ppt-public/SKILL.md`입니다.

### 여러 프로젝트에서 사용

사용자 홈 디렉터리 아래 `.agents/skills/weekly-business-ppt-public/`에 설치합니다. 아래 명령은 내려받은 `SKILL.md`가 있는 폴더에서 실행합니다.

**Windows PowerShell**

```powershell
$skillDir = Join-Path $env:USERPROFILE '.agents\skills\weekly-business-ppt-public'
New-Item -ItemType Directory -Path $skillDir -Force | Out-Null
Copy-Item -LiteralPath '.\SKILL.md', '.\examples' -Destination $skillDir -Recurse -Force
```

**macOS·Linux**

```bash
skill_dir="$HOME/.agents/skills/weekly-business-ppt-public"
mkdir -p "$skill_dir"
cp -R SKILL.md examples "$skill_dir/"
```

설치 후 Codex에서 `$weekly-business-ppt-public`을 호출합니다. 목록에 나타나지 않으면 설치 경로를 확인하고 Codex를 다시 시작합니다. [Codex 스킬 공식 안내](https://learn.chatgpt.com/docs/build-skills)

## 사용법

1. 기준 PPTX를 첨부하고 회의일을 지정합니다. 실제 보고의 경우 직전 보고와 이번 주 업무자료, 차주 계획도 첨부합니다. 양식만 확인하려면 동봉한 샘플 PPTX를 첨부합니다.
2. 아래 예시처럼 스킬을 호출합니다. 결정 요청이 있으면 요청 사항과 기한도 함께 전달합니다. 결과물에서는 `산출 초안 검토 (12/11)`처럼 행동 문구 뒤에 날짜를 씁니다.
3. 결과를 열어 표와 기간, 결정 요청 위치를 확인합니다. Codex가 Spaces 덱을 제공한 경우 뷰어에서 PPTX로 내보냅니다.

**가상 샘플 만들기**

```text
$weekly-business-ppt-public 첨부한 PPTX의 4:3 한 장 양식으로 12월 7일 회의용 샘플을 만들어 줘.
금주 실적은 11/30~12/4, 차주 계획은 12/7~12/11로 잡아 줘.
가상의 실적과 계획으로 채우고, 결정 요청 1건과 [가상 데이터] 표시를 넣어 줘.
```

**실제 자료로 공개용 보고 만들기**

```text
$weekly-business-ppt-public 첨부한 기준 PPTX, 직전 보고, 이번 주 업무자료로 공개용 주간보고를 만들어 줘.
회의일은 2026-12-07이야. 확인된 실적만 쓰고, 이름과 거래처명은 가명으로 바꿔 줘.
승인이 필요한 안건은 해당 분야 첫 행에 배치해 줘.
```
