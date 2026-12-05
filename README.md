# 알 길잡이 · Egg Guide

아주르 프로밀리아의 미니맵·월드맵을 화면으로 인식해 알 후보지를 안내하고, 방문 결과를 수동으로 기록하는 Windows 보조 도구입니다.

## 다운로드

[Releases에서 최신 Windows 배포본 받기](https://github.com/F-RR/egg-guide/releases/latest)

`EggGuide-0.4.0-win64.zip` 전체를 풀고 `EggGuide.exe`를 실행하세요. Python 설치는 필요 없습니다. `_internal` 폴더는 EXE와 함께 유지하세요. Windows 10/11 64비트용입니다.

## 기능과 조작

- 필드에서 가까운 미확인 후보의 방향 안내
- 월드맵 위 알 후보 표식, 좌클릭 획득·해제 / 우클릭 알 없음
- 기록과 예상 재방문 시각 보존
- 일반·고정 알과 교배 알을 별도로 추적

| 단축키 | 기능 |
|---|---|
| Ctrl+F | 필드 안내 켜기·끄기 |
| Ctrl+D | 보조 창 최소화·복원 |
| Ctrl+Z | 획득 기록 |
| Ctrl+R | 알 없음 기록 |
| Ctrl+A | 최근 기록 되돌리기 |
| Ctrl+G | 월드맵 표식 클릭 켜기·끄기 |
| Ctrl+Q | 종료 |

단축키는 게임이 활성화된 동안만 동작합니다. 보조 창 X와 Esc는 최소화이며, 완전히 끄려면 프로그램 종료를 사용하세요.

## 기록과 제한

배포 EXE의 기록은 `%LOCALAPPDATA%\EggGuide`에 저장하며 외부로 전송하지 않습니다. 배포 모드는 동봉된 지도를 사용하고 지도 다운로드를 비활성화합니다. 로그인·원격 분석·자동 업데이트는 없습니다. 소스 실행 시 기존 지도 인식 코드가 지도 사이트에 접근할 수 있습니다.

표식은 알의 실제 존재가 확인된 위치가 아니라 후보지입니다. 실제 알 존재·획득은 자동 판정하지 않습니다. 필드 안내는 방향 표시이며 정밀한 3D 투영이 아닙니다. 일반 알 획득 70시간, 알 없음 24시간, 교배 알 다음 한국시간 05시는 안내 복귀 정책입니다. 실제 게임 리스폰을 확정한 값으로 해석하지 마세요.

현재 지도 100/101의 일반·고정 후보 108곳과 교배 이벤트 11곳을 포함합니다. 배포 포장과 오프라인 화면 인식·숨김 UI 검사를 통과했으며, 이 EXE 버전의 실제 게임 내 동작은 별도로 확인해야 합니다. 코드 서명은 되어 있지 않습니다. 해시는 파일 동일성 확인용이며 안전성 인증이 아닙니다.

## 소스 실행과 빌드

Windows x64와 Python 3.12에서 저장소 루트 기준으로 실행합니다.

```powershell
python -m pip install -r requirements.txt
python tools/egg_nav_companion.pyw
```

배포본 빌드:

```powershell
python -m pip install --target .build-deps -r requirements-build.txt
$env:PYTHONPATH = (Join-Path (Get-Location) '.build-deps')
python tools/build-egg-release.py
python tools/audit-egg-release.py
```

배포 입력은 이 도구에 필요한 소스와 정적 자료로 제한합니다. 게임 원본 바이너리, 복호화 키, 전체 서비스 설정, 개인 기록은 포함하지 않습니다. `releases`의 ZIP만 공유하고 사용자 기록 폴더는 공유하지 마세요.

## 출처와 라이선스

지도 인식 코드와 지도 자료 출처: [프로밀리아 가이드](https://azprguide.xyz/). `locator.py`, `capture.py`, `tls.py`의 MIT 고지를 유지합니다. 게임 자료와 지도 이미지의 권리는 각 권리자에게 있으며, 이 저장소의 MIT 라이선스가 해당 자료에 대한 권리를 부여하지 않습니다. `THIRD_PARTY_NOTICES.txt`를 확인하세요. 비공식 도구이며 공식 승인이나 사용 허가를 의미하지 않습니다.
