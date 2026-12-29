<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="cubrid-build-coordinator: Linux에서 CUBRID 빌드와 설치를 조율하는 포그라운드 CLI">
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

`cubrid-build-coordinator`는 Linux에서 CUBRID 빌드 디렉터리와 설치 경로를 다루는 포그라운드 Python CLI입니다. 빌드를 직렬화하고 실행 중인 명령 동안 설치 경로를 보호하며, 설치 경로가 사용 중이면 종료 코드 **75**를 반환해 컴파일을 마친 뒤 나중에 설치를 재시도할 수 있게 합니다.

각 액션의 배경과 사용하지 않을 때 생기는 차이는 [docs/overview.ko.md](docs/overview.ko.md)에 정리되어 있습니다.

## 동작 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="CLI 인자 파싱, CMake 프리셋 및 경로 검증, 빌드와 런타임 flock 잠금, 실행, 사용 중 종료 코드 75 연기, 잠금 소유자 점검 흐름도">
  </picture>
</p>

변경 작업은 모두 잠금을 잡기 전에 인자와 타임아웃을 먼저 검사하고, 선택한 CMake 프리셋의 `binaryDir`, 캐시된 `CMAKE_INSTALL_PREFIX`, `DESTDIR`가 잠긴 `CUBRID_BUILD_DIR` 및 `CUBRID` 경로와 맞는지 확인합니다. `configure`와 `build`는 빌드 `flock`을 먼저 잡고, 설치나 런타임 명령은 `/proc`의 활성 실행 파일을 확인한 뒤 런타임 `flock`을 잡습니다. 경합이 생기면 종료 코드 **75**를 반환하고 소유자 점검기(`locks`)로 보유 PID와 재시도 명령을 출력하며, `--stop-runtime`을 지정하지 않는 한 실행 중인 프로세스를 종료하지 않습니다.

## 빠른 시작

```sh
uv sync --locked
uv run --locked cubrid-build-coordinator --help

# Install or refresh the global CLI (or browse recipes with `just --choose`)
just sync
cubrid-build-coordinator build-and-install
```

서드파티 런타임 의존성은 없으며 Python 3.10 이상을 지원합니다(개발용 `.python-version`은 3.14). Linux `/proc`, GNU `realpath`, CMake가 필요하고 호스트 런타임 선택에는 Bash와 `cub-workenv`도 필요합니다.

## 액션

`locks`와 `--help`를 제외한 모든 액션은 `PRESET_MODE`, `CUBRID_BUILD_DIR`, `CUBRID` 환경 변수가 필요합니다. 타임아웃 인자는 0 이상의 정수 초 단위입니다.

| 액션 | 동작 |
| --- | --- |
| `configure` | 빌드 잠금 아래에서 선택한 CMake 프리셋 구성 |
| `build` | 빌드 잠금 아래에서 빌드 산출물 생성 (설치하지 않음) |
| `target TARGET` | 네이티브 프로세스를 확인한 뒤 두 잠금 모두에서 대상 빌드 |
| `build-and-install [SECONDS] [--stop-runtime]` | 빌드 후 설치 (`--stop-runtime` 지정 시 먼저 런타임 중지) |
| `install [SECONDS]` | 유휴 상태인 설치 경로에 기존 빌드 산출물 설치 |
| `install-target TARGET [SECONDS]` | 두 잠금 모두에서 설치 대상 빌드 |
| `runtime [SECONDS] [--database NAME] -- COMMAND...` | 설치 경로 잠금, 호스트 환경 선택 후 명령 감독 실행 |
| `installation-use [SECONDS] [--database NAME] -- COMMAND...` | 호스트 환경 선택 없이 설치 경로 잠금 아래에서 명령 감독 실행 |
| `installation-delete [SECONDS]` | 두 잠금, 네이티브 비활성, 삭제 가드를 확인한 뒤 프리픽스 제거 |
| `locks [--all] [--json]` | 잠금을 생성하거나 획득하지 않고 소유자 조회 |

단계는 `configure` -> `build` -> `install` 순서입니다. `build-and-install`은 뒤의 두 단계를 묶고 `configure`는 명시적으로 남깁니다. CUBRID가 실행 중일 때 `build`를 끝내고, 나중에 다시 빌드하지 않고 `install`로 산출물만 복사할 수 있습니다.

폐기된 명령명은 대체 안내와 함께 사용법 오류를 반환합니다: `compile` -> `build`, `build` -> `build-and-install`, `stop-and-build` -> `build-and-install --stop-runtime`. 이 도구와 함께 쓰는 `my-cubrid` 레시피는 동시에 갱신해야 합니다.

타임아웃과 종료 코드:

- 빌드 잠금 대기 기본값은 600초(`CUBRID_BUILD_LOCK_TIMEOUT`)입니다.
- 런타임 잠금 대기 기본값은 300초(`CUBRID_RUNTIME_LOCK_TIMEOUT`)입니다.
- 일반 전체/부분 설치는 `CUBRID_RUNTIME_LOCK_TIMEOUT` 설정과 무관하게 기본 대기 시간이 **0**초입니다. `build-and-install --stop-runtime`은 별도 지정이 없으면 런타임 기본값을 사용합니다.
- 타임아웃은 컴파일이나 명령 실행 시간이 아니라 잠금 획득 또는 유휴 대기 시간만 제한합니다. 선택적 타임아웃은 `--database` 앞에 오며, 모든 인자는 잠금 획득 전에 검증하고 `--` 뒤 인자는 셸 확장하지 않습니다.
- 종료 코드: `0` 성공, `64` 사용법/경로 오류, `75` 사용 중/경합, `128 + signal` 시그널 종료, `1` 실행 실패 또는 알 수 없는 점검 상태, `2` 점검기 인자 오류. 자식 명령과 환경 선택 실패는 원래 종료 코드를 유지합니다.

```sh
cubrid-build-coordinator build-and-install
# If compilation succeeds but installation returns 75:
cubrid-build-coordinator install
cubrid-build-coordinator runtime 300 --database example -- csql -S -u dba example
cubrid-build-coordinator installation-use 300 -- ctest --test-dir "$CUBRID_BUILD_DIR"
cubrid-build-coordinator locks --all --json
```

## 대상 검증 및 실패 보고

구성이나 빌드 전에 선택한 프리셋의 `binaryDir`을 해석해 `CUBRID_BUILD_DIR`와 비교합니다. 대상 액션은 캐시된 `CMAKE_INSTALL_PREFIX`와 `CUBRID`도 비교합니다. 불일치하거나 경로 정의가 누락/미지원이면 두 경로와 수정 방법을 출력하고 **64**를 반환합니다. 전체 설치는 호스트 환경 선택 후에도 정규화된 잠금 경로를 사용합니다.

경로 가드가 거부하는 조건:

- 설치 액션 중 비어 있지 않은 [DESTDIR](https://cmake.org/cmake/help/latest/envvar/DESTDIR.html) (대상 프리셋 환경 포함).
- 잠긴 설치 경로 바깥의 캐시된 [CMAKE_STAGING_PREFIX](https://cmake.org/cmake/help/latest/variable/CMAKE_STAGING_PREFIX.html).
- 빌드 디렉터리/파일을 덮어쓰거나 `DESTDIR`을 넘기는 네이티브 도구 옵션, 또는 매크로 확장으로 경로 덮어쓰기를 가릴 수 있는 옵션.

해석기는 [CMake 프리셋 경로 규칙](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html)에 따라 CMake를 실행하지 않고 프로젝트/사용자 프리셋, include, 상속, 경로 매크로를 읽습니다. 다른 프리셋 디렉터리에서 상속된 `${fileDir}`는 CMake 버전마다 해석이 다르므로 거부하며, 대신 `${sourceDir}`나 절대 경로를 써야 합니다. 프리픽스 검사는 일반 CMake 설치 대상만 다루며 커스텀 스크립트나 절대 설치 대상까지 판별하지는 못합니다. 프리셋 파일 직접 수정과 파일시스템 별칭은 호출자 간 조율이 필요합니다.

실패 시 stderr에 액션, 원인, 종료 코드를 출력합니다. 자식 실패는 실행 단계와 명령을 추가하고 흔한 자격 증명 옵션 및 인라인 셸/Python/SQL 코드는 가립니다. 시그널 실패는 시그널 이름을 표시하며 자식 출력은 원래 스트림에 남깁니다. 사용 중 보고에는 재시도 안내(`build-and-install` 빌드 완료 후에는 `install`)가 포함됩니다. 중지 실패는 시도한 중지 명령을 나열하고 서비스가 중지된 상태일 수 있음을 알립니다. 설치 실패는 자동 롤백이나 재시작 없이 부분 변경이 남을 수 있음을 보고합니다.

## 소유권과 한계

잠금은 Bash 네임스페이스, SHA-256 파일시스템 바이트 키, 배타적 Linux `flock` 의미를 유지합니다.

```text
${XDG_RUNTIME_DIR:-/tmp}/cubrid-dev-locks-${UID}/
    build-<SHA256 of realpath -m CUBRID_BUILD_DIR>.lock
    runtime-<SHA256 of realpath -m CUBRID>.lock
```

Bash는 해시하기 전에 정규화 경로 끝의 개행 바이트를 제거합니다. Python은 혼용 호출자 호환을 위해 키 계산에만 이 동작을 유지하고 파일시스템 작업에는 전체 정규화 경로를 씁니다.

- 코디네이터는 빌드 잠금을 먼저 잡고 설치 대기 동안 유지합니다. 포그라운드 감독자가 상속 불가 디스크립터를 소유하며 자식 정리까지 대기합니다.
- `TERM`, `INT`, `HUP` 시그널은 직계 자식 프로세스에만 전달되며 프로세스 트리 전체를 종료하지 않습니다. 감독자가 강제 종료되면 정리 순서를 보장할 수 없습니다.
- 네이티브 실행 파일 스캔은 협력적 잠금을 보완할 뿐 동시 직접 실행이나 라이브러리만 매핑한 프로세스를 배제하지 못합니다. 권한과 PID 네임스페이스도 가시성을 제한하며, 다른 사용자나 런타임 디렉터리는 잠금을 공유하지 않습니다. 해제 후에도 잠금 파일은 남으며, 경로를 삭제하면 호출자가 서로 다른 inode로 갈라질 수 있습니다.
- 초기화, 선택, 구성, 데이터베이스 등록은 `cub-workenv`가 담당합니다. Bash 어댑터는 출력된 셸 코드를 평가하고 별도 디스크립터로 환경을 수집합니다. 선택된 설치 경로는 잠금 경로와 일치해야 합니다. 빌드와 설치는 데이터베이스를 초기화하지 않으며 이름 검사는 등록 여부만 확인합니다.
- 일반 빌드는 프로세스를 중지하지 않습니다. `build-and-install --stop-runtime`은 등록된 서버, 서비스, 브로커를 중지한 뒤 강제 종료나 자동 재시작 없이 최대 30초 기다립니다.
- `installation-delete`는 현재 작업 디렉터리, 홈, 빌드 디렉터리, 일반 `*_vinf`/`*_lgat` 파일을 포함한 프리픽스를 거부합니다(어휘 경로와 정규 별칭 모두 검사). 외부 데이터베이스 저장소 목록은 확인하지 않습니다. JDK 경로 조정과 설치 실패 시 부분 변경이 남을 수 있습니다.

## 설치 세부 정보

`just sync`(별칭 `just install`)는 `uv tool install --reinstall .`로 소스 체크아웃이나 `.venv` 없이 실행되는 독립 CLI를 설치하거나 갱신합니다. 버전이 같더라도 소스를 수정한 뒤에는 다시 실행하세요. 현재 소스 기준으로 개발할 때는 `uv run --locked cubrid-build-coordinator`를 사용합니다.

- 실행 파일 디렉터리: `uv`가 관리하며 보통 `~/.local/bin`입니다. `uv tool dir --bin`으로 확인하고 `UV_TOOL_BIN_DIR`(`CUBRID_BUILD_COORDINATOR_BIN_DIR` 대체)로 바꿀 수 있습니다. `PATH`에 없으면 `uv tool update-shell`을 실행하고, 제거할 때는 `uv tool uninstall cubrid-build-coordinator`를 실행하세요.
- 기존 심볼릭 링크 전환: 첫 sync에서 `Executable already exists` 오류가 나면 `readlink -f "$(uv tool dir --bin)/cubrid-build-coordinator"`로 대상을 확인하세요. 이 체크아웃의 `bin/`이나 `.venv/bin/`을 가리키면 `uv tool install --reinstall --force .`로 한 번 전환합니다.
- 일일 업데이터: `daily-update-cubrid /path/to/cubrid-build-coordinator`로 이 도구만 갱신할 수 있습니다(`my-cubrid` 기본 목록에도 포함).
- 기존 `my-cubrid` 레시피는 폴백 없는 `bin/cubrid-build-coordinator.sh` `exec` 심을 호출합니다. 후보 빌드를 시험할 때는 `CUBRID_BUILD_COORDINATOR_CLI`에 이 체크아웃의 절대 실행 파일 경로를 지정하세요.

## 개발 및 라이선스

`just test`로 Python 수용 및 기준선 테스트를, `just test-bash`로 변경 없는 Bash 기준선 픽스처를 실행합니다. 환경 준비는 `just setup`(`uv sync --locked`), 빌드(`dist/` 산출물)는 `just build`(`uv build`)를 사용합니다. CI는 Python 3.10과 3.14에서 `uv`로 검사합니다. 초기 분리 검증 기록은 [docs/verification.md](docs/verification.md)에 있으며, 선택적 공용 레시피 검사는 `MY_CUBRID_UNDER_TEST`를 읽습니다.

구현은 액션 정책, 잠금, 프로세스 감독, workenv 어댑터, 소유자 점검으로 나뉩니다. 누락된 경로 구성 요소와 심볼릭 링크 루프를 포함한 정규화는 계속 GNU `realpath -m -z`가 맡으며, `flock`과 SHA-256은 Python이 직접 처리하므로 외부 `flock`이나 `sha256sum` 바이너리가 필요하지 않습니다. 소유자 JSON은 스키마 버전 1과 자격 증명 마스킹을 유지합니다. 점검기와 기준선 픽스처는 `vimkim/my-cubrid`의 `601223548ef761e46bd407fb1eaf20dd050f9a1d`에서 가져왔습니다.

현재 이 저장소에는 `LICENSE` 파일이 없습니다.
