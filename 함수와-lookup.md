### 함수

#### 용어 정리: (...) 안을 뭐라고 부를까?
함수 이름 뒤의 괄호 안에 들어가는 값은 매개변수(Parameter) 또는 **인자(Argument)**라고 부릅니다. index는 보통 리스트나 배열에서 특정 위치를 가리킬 때 쓰는 표현이라 여기서는 적절하지 않아요.

매개변수(Parameter): 함수를 정의할 때 "이런 값이 들어올 거야"라고 지정한 변수 이름 (예: interval)

인자(Argument): 함수를 실제로 호출할 때 전달하는 구체적인 값 (예: [540, 600])

예시

> 함수이름(매개변수 parameter)

> 함수이름(인자 argument, 인자 argument)

```python

def hhmm_to_minutes(hhmm):
    """HHMM 형식을 정수 형태의 '분'으로 변환합니다."""
    # 숫자를 문자열로 변환 후 시와 분 분리 (예: 930 -> 09:30)
    s_time = str(hhmm).zfill(4)
    hours = int(s_time[:2])
    minutes = int(s_time[2:])
    return hours * 60 + minutes

def least(a, b):
    """둘 중 최솟값을 변환합니다."""

```

### lookup

- lookup[상수 조회/매핑 index]
- lookup 선언부 표준 딕셔너리 형태
    - drug_effect_duration_minutes: { RX_C: 720, RX_P: 240 }
    - drug_effect_wearing_off_minutes: { RX_C: 60, RX_P: 30 }