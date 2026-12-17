# Hermes Kanban Job Manager

[English](README.md) · [한국어](README.ko.md) · [검증 기록 / Verification](VERIFICATION.md)

기존 Hermes 예약 작업을 기본 Kanban 보드에서 관리합니다. 작업을 연결하면 **Scheduled** 열에 대기 카드가 생깁니다. 카드를 **Ready**로 옮겨 필요할 때 실행하거나, cron을 활성 상태로 두어 기존 일정대로 자동 실행할 수 있습니다.

설치 대상은 **`source/plugin`**입니다. 저장소에는 기존 작업 정의, 프롬프트, 예약, 카드, 실행 이력, 인증 정보나 개인 설정이 들어 있지 않습니다. 별도의 스케줄러나 화면을 설치하지 않습니다. PLAUD 같은 업무 엔진과 전용 연결은 별도로 준비해야 합니다.

## 설치

cron·Kanban·플러그인 기능이 있는 Hermes가 필요합니다. 작업 실행은 **Windows**(Job Object)와 **macOS**(소유 프로세스 그룹)에서 지원합니다. 다른 운영체제에서는 작업 등록과 실행을 거부합니다. 이 플러그인은 Hermes Core를 수정하지 않지만 내부 API를 사용하므로, Hermes를 업데이트한 뒤에는 [검증 절차](#검증)를 다시 실행합니다.

작업을 관리할 Hermes 프로필에서 아래 명령을 실행합니다. `EXACT_40_CHARACTER_COMMIT_SHA`는 이 저장소에 게시된 40자리 커밋 SHA로 바꿉니다.

```bash
hermes plugins install gary3207/00.Kanban_Job_Manager/source/plugin --ref EXACT_40_CHARACTER_COMMIT_SHA --no-enable --yes-deps
hermes plugins enable hermes-kanban-job-manager --no-allow-tool-override
hermes kanban-jobs status
```

설치·활성화만으로 작업, 카드, 등록, 타이머가 생기지 않습니다. CLI는 새 프로세스에 반영됩니다. Gateway가 이미 실행 중이면 지원되는 방식으로 다시 로드해야 Kanban 실행 훅이 활성화됩니다. 디스패처를 실행하고 있지 않다면 포그라운드에서 `hermes gateway run`을 사용할 수 있습니다. 기존 전역 승인 정책과 자동화 설정은 그대로 유지합니다.

### 새 환경에서 Agent에게 요청하기

> 이 README에 따라 현재 Hermes 프로필에 Kanban Job Manager를 설치해줘. 기존 작업·카드·인증 설정은 보존하고, 설치만으로 작업을 등록하거나 실행하지 마. 설치 후 연결할 수 있는 기존 작업을 보여주고, 내가 지정한 작업만 연결해줘.

## 기존 작업 하나 연결하기

```bash
hermes cron list
hermes kanban-jobs register --job JOB_ID --board default
hermes kanban-jobs list
hermes kanban-jobs status
```

`JOB_ID`는 선택한 작업의 ID, `default`는 사용할 보드 이름입니다. 등록 시 선택한 작업의 `script`, `no_agent`, `interpreter`만 어댑터용으로 바뀌고 원본은 비공개 `plugin-data`에 보관됩니다. 기존 일정, 프롬프트, 모델, 도구, 작업 경로, 결과 전달 설정은 유지됩니다. 원본 스크립트는 해당 Hermes 홈의 `scripts/` 안에 있어야 합니다. 같은 설정으로 다시 등록해도 카드를 중복 생성하지 않습니다. 보드나 산출물·단계 구성을 바꾸려면 유휴 상태에서 연결을 해제한 뒤 다시 등록합니다.

## Kanban에서 실행하기

현재 **`[실행 대기]`** 카드를 **Scheduled → Ready**로 옮깁니다. Scheduled 열에 자체 타이머가 있는 것은 아닙니다. cron이 켜져 있는 작업은 기존 일정에서도 실행됩니다.

### 수동 전용: 자동 예약을 끈 채 실행하기

원본이 `no_agent: true`인 **스크립트 작업**이어야 합니다. 성공 결과는 `local`로 설정하고, 실패 결과는 `failure_deliver`를 지정하지 않거나 `local`로 설정합니다. 일시정지된 Agent 작업이나 외부 서비스에 결과를 보내는 작업은 이 모드에서 지원하지 않습니다.

작업이 실행 중이 아닐 때 다음 명령으로 예약을 멈춥니다. 이미 연결된 작업이면 기존 보드에 같은 작업을 다시 등록해 대기 카드의 안내만 갱신합니다. 이름을 갱신하려고 연결을 해제할 필요는 없습니다.

```bash
hermes cron pause JOB_ID
hermes kanban-jobs register --job JOB_ID --board default
```

필요할 때 **`수동 실행`**이라고 표시된 대기 카드를 **Ready**로 옮깁니다. 작업은 한 번 실행되고 cron은 계속 일시정지 상태입니다. 다음 실행은 새로 생성된 대기 카드에서 시작합니다. 결과는 **Kanban 실행 이력과 비공개 실행 로그**에서 확인합니다. 이 경로는 네이티브 cron 실행 이력이나 `cron/output`에 기록하지 않습니다.

일반적으로 기존 디스패처가 실행 훅을 부릅니다. `hermes kanban-jobs dispatch --board default`는 상태 조회 명령이 아닙니다. 해당 보드의 **모든** 등록된 Ready 작업을 시작할 수 있습니다.

### 취소와 연결 해제

실행 중인 카드를 **Running → Blocked**로 옮기거나 삭제하면 취소를 요청합니다. 소유 프로세스가 종료된 뒤 다음 대기 카드가 한 장 생깁니다. 완료된 파일 기록이나 외부 변경은 되돌리지 않으며, 중단 시점에 진행 중이던 변경은 별도로 확인해야 합니다. 카드를 삭제하면 기본 Kanban 이력도 지워지므로, 이력을 보존하려면 Blocked를 사용합니다.

플러그인을 끄거나 제거하기 **전에**, 실행 중이지 않은 작업의 연결을 해제합니다. 어댑터 필드만 복원하고 대기 카드는 보관 처리합니다. 이전 실행 이력과 등록 이후 변경된 프롬프트·일정은 유지합니다.

```bash
hermes kanban-jobs unregister --job JOB_ID
```

## 결과와 진행 단계

- 네이티브 cron을 통해 실행된 경우에만 cron이 결과를 전달하고 실행 이력을 기록합니다. 실행한 엔진이 반환한 원본 출력은 비공개 실행 폴더의 `native-output.md`에 보관합니다.
- 실패 카드는 마지막으로 보고된 단계, 한 줄 원인, 다음 조치, 로그 위치를 보여줍니다. 스크립트 stdout에 `[JOB_CAUSE] 원인`과 `[JOB_NEXT] 다음 조치`를 각각 한 줄로 출력하면 카드에 반영됩니다.
- `--output-root ABSOLUTE_DIRECTORY`로 첨부가 허용되는 루트를 지정할 수 있습니다. 현재 실행에서 명시적으로 보고하고 검증을 통과한 파일만 첨부합니다. 산출물 파일이 없어도 실행은 성공할 수 있습니다.
- `--stages-json LOCAL_JSON_FILE`로 `[{"name":"단계","children":["하위 단계"]}]` 형식의 표시 단계를 지정할 수 있습니다. `kanban_job_progress` 또는 `hermes kanban-jobs report`로 실제 진행을 보고합니다. 보고되지 않은 진행이나 소요 시간은 추정하지 않습니다.
- Agent 작업은 소유 워커에서 플러그인 내 엔진을 사용합니다. 통상적인 일정과 수동 실행은 유지되지만, 원본 Agent의 일부 모델 연결 실패·쿼터 대기 정보는 진단용으로만 남고 cron의 재시도·보류 조건으로 전달되지 않습니다. 모니터 모드 작업은 별도의 커넥터가 필요합니다.

## 검증

```bash
python source/run_tests.py
python source/verify_install.py --home NEW_SHORT_DISPOSABLE_HOME
```

`hermes`가 PATH에 있어야 합니다. macOS에서는 시스템 Python 대신 Hermes 의존성 환경의 인터프리터를 사용합니다. Windows에서 경로가 길면 `KANBAN_TEST_WORK`를 짧은 프로젝트 내 테스트 경로로 지정합니다. 검증용 홈으로 현재 프로필이나 이미 존재하는 디렉터리를 넘기지 마세요.

게시된 정확한 커밋을 새 임시 홈에 설치해서 검증할 수도 있습니다.

```bash
python source/verify_install.py --home NEW_SHORT_DISPOSABLE_HOME --repository gary3207/00.Kanban_Job_Manager/source/plugin --ref EXACT_40_CHARACTER_COMMIT_SHA
```

이 검증은 같은 호스트에서 합성 작업과 임시 홈을 사용합니다. 실제 업무 실행, 계정 연동, 새 운영체제 설치나 Desktop 클릭 검증을 대신하지 않습니다. 실제 결과와 알려진 제한은 [검증 기록](VERIFICATION.md), 게시 범위는 [영문 README의 허용 목록](README.md#publication-allowlist)을 참조하세요.
