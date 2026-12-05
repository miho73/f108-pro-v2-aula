# f108-pro-v2-aula

**한국어** | [English](README.en.md)

AULA F108 Pro V2 키보드의 조명과 도트 매트릭스 화면을 Python 코드로 제어합니다. 공식 드라이버가 보내는 HID 명령을 분석해 클래스로 만들었고, 이 클래스를 조합해 원하는 동작을 직접 만들 수 있습니다.

AULA와 관련 없는 비공식 프로젝트입니다.

## 목차

- [기능](#기능)
- [요구 사항](#요구-사항)
- [사용 방법](#사용-방법)
- [예시](#예시)
- [명령](#명령)
- [프로토콜](#프로토콜)
- [패킷 캡처](#패킷-캡처)
- [라이선스](#라이선스)

## 기능

| 기능 | 설명 |
|---|---|
| 키보드 백라이트 | 효과 19가지, 밝기, 속도, 주 색상, 보조 색상, 역방향 |
| 측면 조명 | 효과 6가지, 색상, 밝기, 속도 |
| 도트 매트릭스 | 배경색, 글자색, 표시 모드 |
| 도트 매트릭스 애니메이션 | 7x7 RGB 프레임을 원하는 수만큼 전송, 재생 속도 |

## 요구 사항

- Python 3.10 이상
- AULA F108 Pro V2 (USB 연결)

```bash
pip3 install -r requirements.txt
```

## 사용 방법

`main.py`는 두 부분으로 되어 있습니다.

- **위쪽 (`exec()` 정의까지):** 키보드를 찾아 연결하고, 명령을 보내는 `exec()`를 정의합니다. 그대로 둡니다.
- **아래쪽:** 예시 코드입니다. 시스템 메모리 사용률을 1초마다 도트 매트릭스에 숫자로 표시합니다.

예시 코드를 지우고 그 자리에 원하는 코드를 작성한 뒤 실행합니다.

```bash
python3 main.py
```

## 예시

### 백라이트와 측면 조명

```python
exec(KeyboardBacklight(
    brightness=5,
    speed=3,
    light_mode=KeyboardBacklightMode.Static,
    color=RGBColor("FFFFFF"),
    colorful_effects=False,
    reverse_effects=False,
))

exec(SideLight(
    effect_mode=SideLightMode.SpectrumCycle,
    color=RGBColor("FF0000"),
    brightness=5,
    speed=3,
))
```

### 도트 매트릭스 애니메이션

프레임은 `(7, 7, 3)` 크기의 `numpy.int8` 배열입니다. 값은 바이트 그대로 전송되므로 255는 `-1`로 씁니다.

```python
frames = []
for i in range(7):
    frame = np.zeros((7, 7, 3), dtype=np.int8)
    frame[:, i] = [-1, 0, 0]   # i번째 열을 빨간색으로
    frames.append(frame)

exec(DotMatrixAnimation(frame=frames, speed=80))
```

## 명령

| 클래스 | 내용 |
|---|---|
| `KeyboardBacklight` | 키보드 백라이트. 밝기와 속도는 1에서 5, 효과는 `KeyboardBacklightMode` |
| `SideLight` | 측면 조명. 밝기와 속도는 1에서 5, 효과는 `SideLightMode` |
| `DotMatrix` | 도트 매트릭스 색상과 모드. 모드는 `PickupLightMode` |
| `DotMatrixAnimation` | 도트 매트릭스 애니메이션. 속도는 0에서 101 |

색상은 `RGBColor("FF0000")`처럼 16진수 문자열로 지정합니다.

## 프로토콜

| 항목 | 값 |
|---|---|
| VID / PID | `0x38A6` / `0x2749` |
| 인터페이스 | Usage `0x0061`, Usage Page `0xFF67`(애니메이션), `0xFF68`(그 외) |
| 명령 | `AA <operand> ...`, 64바이트 |
| 응답 | `55 <operand> ...`, 명령 내용을 그대로 돌려줌 |

| Operand | 명령 |
|---|---|
| `0x23` | 키보드 백라이트 |
| `0x2A` | 도트 매트릭스 |
| `0x2B` | 측면 조명 |
| `0x41` | 도트 매트릭스 애니메이션 (4104바이트 리포트로 나눠 전송) |

새 명령은 `CommandBlock`을 상속해 `command()`와 `expect()`를 구현하면 `exec()`로 보낼 수 있습니다.

## 패킷 캡처

`shock.js`는 WebHID로 주고받는 리포트를 기록합니다. AULA 웹 드라이버 페이지의 개발자 도구 콘솔에 붙여 넣고 키보드를 연결합니다.

| 명령 | 동작 |
|---|---|
| `__aulaDebugger.table()` | 기록을 표로 출력 |
| `__aulaDebugger.export()` | 기록을 JSON 파일로 저장 |
| `__aulaDebugger.clear()` | 기록 삭제 |
| `__aulaDebugger.restore()` | 캡처 해제 |

## 라이선스

[MIT](LICENSE)
