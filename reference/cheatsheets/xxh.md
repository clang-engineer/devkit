# xxh Cheatsheet

> SSH 접속 위에 셸·플러그인 환경을 준비해 원격에서 실행한다. SSH 인증은 그대로 쓰고, 로그인 셸이나 시스템 설정은 바꾸지 않는다.

## 작동 모델 — 로컬 패키지 → 원격 환경 → 셸

```text
로컬                                           원격 Linux
~/.config/xxh/config.xxhc → xxh 옵션 선택
                              │
~/.xxh/shells · plugins ───────┤
  소스 설치·빌드               └─ SSH로 전송 ──→ 계정 HOME 아래 .xxh
                                                       │
~/.ssh/config ── 접속·인증 ─────────────────────→ entrypoint 실행
                                                       │
                                                  prerun 플러그인
                                                       ↓
                                                  선택한 셸 시작
                                                       ↓
                                                  셸 전용 플러그인
                                                       ↓
                                                  격리된 HOME의 세션
```

**패키지 설치는 로컬 상태**, **배포는 원격 상태**를 바꾼다. 첫 접속에는 다운로드·빌드·전송이 필요하고, 다음 접속은 배포한 환경을 재사용한다. 로컬 dotfiles 전체가 자동 복사되는 것은 아니다.

공식 README의 기본 원격 대상은 **Linux x86_64**다. ARM은 셸별 지원·릴리스 산출물을 확인한다. macOS 클라이언트에서 사용한다고 macOS 바이너리를 Linux로 복사할 수 있는 것은 아니다. 특히 `xxh-shell-bash`는 Bash를 번들하지 않고 **원격에 설치된 Bash**를 사용한다.

## 1. 설치·접속 — SSH 옵션은 `-`, xxh 옵션은 `+`

로컬에 다음 중 하나로 설치한다.

```sh
brew install xxh          # Homebrew
# 또는: pipx install xxh-xxh
```

```text
xxh [SSH 옵션] [user@]host[:port] [xxh 옵션]
xxh [패키지 관리 옵션]
```

`myhost`는 자신의 `~/.ssh/config` 별칭으로 바꾼다. 키·계정·ProxyJump는 SSH 설정에 두고, 같은 별칭을 xxh에 넘긴다.

```sh
xxh myhost +s bash +i                             # Bash 환경 배포·진입; 설치 질문 생략
xxh myhost +s fish                                # 이번 연결은 Fish
xxh -p 2222 -i ~/.ssh/id_ed25519 user@host +s zsh   # SSH 포트·개인키 + xxh 셸 선택
xxh myhost +e EDITOR=vim +v                        # 환경변수 전달·진행 로그
```

| 문법 | 대상·의미 |
|---|---|
| `-p`, `-l`, `-i`, `-J`, `-o` | SSH 포트·사용자·개인키·점프 호스트·접속 옵션 |
| `+s bash/fish/zsh/xonsh/osquery` | 사용할 셸 entrypoint 선택 |
| `+e NAME=VALUE` | 환경변수 전달; 여러 번 지정 가능, entrypoint 지원 필요 |
| `+v` / `+vv` | 일반 / 상세 진단 로그 |
| `+q` | 조용한 출력 |

`-i`는 **SSH 개인키**, `+i`는 **원격 설치 승인**, `+I`는 **로컬 패키지 설치**다. xxh가 지원하는 SSH 인자는 `xxh --help`에서 확인한다. 모든 `ssh` 옵션을 그대로 받는다고 가정하거나 `ssh`를 alias로 일괄 치환하지 않는다.

## 2. 패키지 — 셸과 플러그인을 로컬에서 준비

```sh
xxh +I xxh-shell-bash +I xxh-plugin-bash-ohmybash   # 없으면 로컬 설치
xxh +L                                            # 로컬 패키지 목록
xxh +RI xxh-plugin-bash-ohmybash                   # 로컬 패키지 재설치
xxh +R xxh-plugin-bash-ohmybash                    # 로컬 패키지 제거
```

| 이름 패턴 | 실행 역할 |
|---|---|
| `xxh-shell-<shell>` | 원격 실행 entrypoint와 셸 환경 |
| `xxh-plugin-<shell>-<name>` | 해당 셸에서 로드할 설정·확장 |
| `xxh-plugin-prerun-<name>` | 셸 시작 전에 실행할 공통 Bash 스크립트 |

플러그인 로드는 선택한 셸의 entrypoint·초기화 스크립트가 담당한다. Bash 플러그인을 설치했다고 Fish에서도 실행되는 것은 아니다.

공식 조직 패키지는 이름만, fork는 GitHub URL로 지정한다. 아래는 **소스 지정 형식**이며 실제 저장소 주소로 바꾼다.

```text
xxh +I https://github.com/OWNER/xxh-shell-NAME
xxh +I xxh-shell-NAME+path+/absolute/path/to/xxh-shell-NAME
```

`+RI`는 **로컬 소스 갱신**이지 기존 원격 배포 갱신이 아니다. 원격에도 반영하려면 다음 연결에서 `+if`로 재배포한다.

## 3. 설정 — 반복할 옵션을 호스트별로 저장

기본 파일은 `~/.config/xxh/config.xxhc`다. XDG 설정을 사용하면 `$XDG_CONFIG_HOME/xxh/config.xxhc`, 다른 파일은 `+xc FILE`로 지정한다.

```yaml
hosts:
  ".*":                          # 호스트 이름 정규식
    +s: bash

  myhost:
    +I:                          # 접속 시 누락된 로컬 패키지 설치
      - xxh-shell-bash
      - xxh-plugin-bash-ohmybash
    +e:
      - EDITOR=vim

  "lab-.*":
    +s: fish
```

`hosts`는 SSH 서버를 등록하는 목록이 아니라 **xxh 인자를 추가할 매칭 규칙**이다. SSH 주소·인증은 `~/.ssh/config`, 셸·플러그인·격리 경로는 `config.xxhc`로 나눈다. 비밀번호·토큰은 설정이나 `+e`에 저장하지 않는다. 공개 플러그인으로 개인 설정을 옮기기 전에도 비밀정보를 제거한다.

## 4. 원격 상태 — 배포 경로·HOME·삭제 범위

기본 배포 경로는 원격 계정의 `~/.xxh`이고, 세션의 `$HOME`과 XDG 경로도 그 아래를 가리킨다. **설정·캐시를 분리하는 방식이지 보안 샌드박스가 아니다.**

| 연결에 추가할 인자 | 세션 `$HOME` | `XDG_CONFIG_HOME` |
|---|---|---|
| 없음 | `/home/user/.xxh` | `/home/user/.xxh/.config` |
| `+hhh '~'` | `/home/user` | `/home/user/.xxh/.config` |
| `+hhh '~' +hhx '~'` | `/home/user` | `/home/user/.config` |

`/home/user`는 원격 계정 HOME의 예시다. `'~'`는 로컬 셸이 확장하지 않도록 인용한다. 실제 HOME을 쓰면 실행한 도구가 기존 설정·캐시를 변경할 수 있다.

| 옵션 | 바꾸는 원격 상태 |
|---|---|
| `+i` | 필요한 설치를 질문 없이 승인 |
| `+if` | 원격 xxh 패키지를 제거하고 재배포; 로컬 갱신 반영에 사용 |
| `+iff` | **원격 xxh HOME 전체 삭제** 후 재설치; 그 안의 파일·설정·패키지 유실 |
| `+hh PATH` | xxh 배포 경로 변경; 세션 HOME 선택인 `+hhh`와 별개 |
| `+hhr` | 연결 종료 후 원격 xxh HOME 삭제; 보존할 데이터가 없는 별도 임시 경로에만 사용 |

`+if`도 패키지 내부 수정은 보존하지 않는다. `+iff`를 일반 업데이트 옵션처럼 쓰지 않는다. `+R`로 로컬 패키지를 지워도 이미 배포된 원격 상태가 자동으로 없어지지는 않는다.

## 5. 실행 변형·진단

| 목적 | 명령·조건 |
|---|---|
| 원격 명령 실행 후 종료 | `xxh myhost +s bash +hc 'uname -s'` — entrypoint가 지원할 때 |
| 현재 셸의 지원 설정 전달 | Zsh에서 `source xxh.zsh myhost` — sourcing 스크립트와 대응 플러그인이 필요 |
| SSH 없이 현재 호스트에서 환경 구성 | `xxh local +s fish` — **실험 기능**, 빌드에 필요한 도구가 현재 호스트에 있어야 함 |
| SSH 대신 다른 연결 명령 | `xxh myhost +c et` — Eternal Terminal 등 해당 전송 방식의 전제 조건 필요 |

문제는 단계별로 나눈다.

- **접속·인증 실패**: 먼저 `ssh myhost`로 SSH 경로를 분리해 확인한다. 키·agent·ProxyJump는 [SSH 치트시트](ssh.md)를 참고한다.
- **다운로드·빌드·배포 실패**: `+vv`로 실패 단계를 확인한다. 선택한 셸의 CPU 지원, 필요한 로컬 빌드 도구, 원격 쓰기·실행 권한을 확인한다.
- **설정을 바꿔도 이전 환경**: 로컬 패키지·빌드와 원격 배포를 구분한다. 소스를 고쳤다면 로컬 재설치 후 원격 재배포가 필요하다.
- **설정·기록이 평소와 다름**: xxh 세션 안에서 `printenv HOME XDG_CONFIG_HOME`으로 실제 경로를 확인한다.

## 생태계 (Ecosystem)

| 유형 | 프로젝트 | 역할 |
|---|---|---|
| 패키지 관리 | [xxh](https://github.com/xxh/xxh#installing-xxh-packages) | `+I`·`+L`·`+RI`·`+R` 내장 관리; 별도 관리자 불필요 |
| 셸 entrypoint | [Bash](https://github.com/xxh/xxh-shell-bash), [Fish](https://github.com/xxh/xxh-shell-fish), [Zsh](https://github.com/xxh/xxh-shell-zsh) | 원격 셸 실행·플러그인 로드 |
| 셸 프레임워크 연동 | [Oh My Bash](https://github.com/xxh/xxh-plugin-bash-ohmybash), [Oh My Zsh](https://github.com/xxh/xxh-plugin-zsh-ohmyzsh), [Fisher](https://github.com/xxh/xxh-plugin-fish-fisher) | 기존 프레임워크·플러그인 관리자를 xxh 셸에 연결 |
| 공통 prerun | [core](https://github.com/xxh/xxh-plugin-prerun-core), [dotfiles](https://github.com/xxh/xxh-plugin-prerun-dotfiles) | 셸 시작 전 도구·설정 준비; core는 xxh-sudo·xxh-tmux 등 제공 |
| 제작 템플릿 | [shell-example](https://github.com/xxh/xxh-shell-example), [prerun cookiecutter](https://github.com/xxh/cookiecutter-xxh-plugin-prerun) | 개인 셸 entrypoint·공통 플러그인을 만드는 출발점 |

## 참고

- [공식 README — 설치·지원 셸·사용법](https://github.com/xxh/xxh)
- [공식 Wiki — 설정 파일](https://github.com/xxh/xxh/wiki#config-file)
- [공식 Wiki — HOME·XDG 격리](https://github.com/xxh/xxh/wiki#how-to-set-homeuser-as-home-on-host)
- [공식 Wiki — 플러그인](https://github.com/xxh/xxh/wiki#plugins)
- 관련 셸 문법: [Bash](shell.md), [Fish](fish.md), [Zsh](zsh.md)

명령 옵션은 xxh **0.8.16**의 로컬 `xxh --help`와 공식 문서로 대조했다. 실제 원격 접속·셸 빌드는 별도 호스트에서 확인해야 한다.
