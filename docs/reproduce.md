# 데모 재현

아래 명령은 이 저장소의 `agent/` 폴더에서 실행합니다(Node 18+). 서버에는 아무것도 보내지 않습니다.

```bash
node agent.mjs dry handle-input-sample.json   # 견본 입력으로 양식 검사
node feze-samples.test.mjs       # 새 공장 패킹리스트와 CS 재분류 견본 시험
```

## 판단이 나오는 곳 (`feze.mjs`)

| 판단 | 코드 위치 |
|---|---|
| 공장 이름 통일 | `FACTORIES` |
| 새 공장 묶음 양식 수량 | `bundleQty`, `PCS_PER_BUNDLE` |
| 표시와 실제 사양이 다른 상품의 CS 불량 재분류 | `SPEC_MISMATCH`, `specDefect` |
| 셀럽·협찬 상품만 지금 리오더 + 검품 우선 + 기획전 제외 | 셀럽 `reorder_now` 규칙 |
| 확신 없는 서류는 넣지 않음 | 각 파서의 skip 분기 |

지금 리오더 수량은 하루 판매 × 판매일 × 1.2 − 보유로 계산하고, 최대 5,000장, 최소 발주량 이상으로 제한합니다.
