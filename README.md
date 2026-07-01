# calculator

간단한 사칙연산 유틸리티 함수 모음입니다.

## 설치

별도 패키지 설치 없이 Python 3.x만 있으면 됩니다.

## 사용 예시

```python
from calculator import add, subtract, multiply, divide

print(add(3, 4))       # 7
print(subtract(10, 3)) # 7
print(multiply(2, 5))  # 10
print(divide(9, 3))    # 3.0
```

## 테스트 실행

```
pip install pytest
pytest test_calculator.py
```
