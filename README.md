# 알 길잡이 · Egg Guide

아주르 프로밀리아의 미니맵·월드맵을 화면으로 인식해 알 후보지를 안내하고 방문 결과를 수동으로 기록하는 Windows 보조 도구입니다.

## 다운로드

[최신 배포 페이지](https://github.com/f-ffffff/egg-guide/releases/latest)

- **실행용:** `EggGuide-0.4.0-win64.zip` 전체를 풀고 `EggGuide.exe` 실행. Python 설치 불필요. `_internal` 폴더를 함께 유지하세요. Windows 10/11 64비트용입니다.
- **전체 소스:** 같은 페이지의 `EggGuide-0.4.0-source.zip`. 실행·빌드에 필요한 소스와 정적 자료를 포함합니다.
- **검증용 해시:** `EggGuide-0.4.0-win64.sha256.txt`. 파일 동일성 확인용이며 안전성 인증은 아닙니다.

이 저장소는 배포 안내와 라이선스를 제공합니다. GitHub의 자동 `Source code (zip/tar.gz)`는 문서 스냅샷입니다. 전체 프로그램 소스는 별도 첨부된 `EggGuide-0.4.0-source.zip`을 받으세요.

## 기능과 조작

- 가까운 미확인 알 후보의 필드 방향 안내
- 월드맵 표식 좌클릭 획득·해제 / 우클릭 알 없음
- 수동 기록과 예상 재방문 시각 보존
- 일반·고정 후보 108곳 / 교배 이벤트 11곳, 추적 종류 별도 선택

| 단축키 | 기능 |
|---|---|
| Ctrl+F | 필드 안내 켜기·끄기 |
| Ctrl+D | 보조 창 최소화·복원 |
| Ctrl+Z | 획득 기록 |
| Ctrl+R | 알 없음 기록 |
| Ctrl+A | 최근 기록 되돌리기 |
| Ctrl+G | 월드맵 표식 클릭 켜기·끄기 |
| Ctrl+Q | 종료 |

단축키는 게임이 활성화된 동안만 동작합니다. X와 Esc는 보조 창 최소화입니다. 완전히 끄려면 프로그램 종료를 사용하세요.

## 기록·개인정보·제한

배포 EXE의 기록은 `%LOCALAPPDATA%\EggGuide`에 저장합니다. 배포 모드는 동봉된 지도를 사용하며 네트워크 없이 동작합니다. 로그인·통계 전송·자동 업데이트는 없습니다. 게임 메모리 읽기나 게임 데이터 수정은 하지 않습니다. 소스 실행 시 지도 인식 코드가 지도 사이트에 접근할 수 있습니다.

표식은 후보지이며 실제 알 존재·획득은 자동 판정하지 않습니다. 필드 안내는 정밀한 3D 투영이 아닙니다. 일반 알 획득 70시간, 알 없음 24시간, 교배 알 다음 한국시간 05시는 안내 복귀 정책입니다. 실제 리스폰 확정값으로 해석하지 마세요.

비공식·무서명 도구입니다. 오프라인 검사와 배포 EXE 검사는 통과했으며, 이 EXE 버전의 실제 게임 검증은 별도로 필요합니다.

## 소스 실행과 빌드

`EggGuide-0.4.0-source.zip`을 풀고 `egg-guide` 폴더에서 Windows x64 / Python 3.12로 실행합니다.

```powershell
python -m pip install -r requirements.txt
python tools/egg_nav_companion.pyw
```

배포본 빌드:

```powershell
python -m pip install --target .build-deps -r requirements-build.txt
$env:PYTHONPATH = (Join-Path (Get-Location) ".build-deps")
python tools/build-egg-release.py
python tools/audit-egg-release.py
```

## 출처와 라이선스

지도 인식 코드와 지도 자료 출처: [프로밀리아 가이드](https://azprguide.xyz/). `locator.py`, `capture.py`, `tls.py`의 MIT 고지를 유지합니다. 원래 게임 이미지와 지도 자료의 권리는 각 권리자에게 있습니다. 이 저장소의 MIT 라이선스는 해당 자료에 대한 권리를 부여하지 않습니다. `THIRD_PARTY_NOTICES.txt`와 소스 ZIP의 고지를 확인하세요. 공식 승인이나 사용 허가를 의미하지 않습니다.
