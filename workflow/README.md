# Opus → Astra → Opus 연구·설계 워크플로

전체 대화를 그대로 넣어 **통합 → 비판적 검토 → 최종 구현 SPEC** 순서로 정리하는 3단계 파이프라인입니다.

```
[00] 전체 대화 원문
      │
      ▼
[01] Opus 5.5 — 통합          prompts/01_opus_integrate.md
      │  출력: 01_INTEGRATED.md  (중복 제거 + 연구계획 + 기술설계 + 프롬프트)
      ▼
[02] GPT-6 Astra — 반박/개선   prompts/02_astra_review.md
      │  출력: 02_ASTRA_REVIEW.md (과학적 허점 · 기존 연구 중복 · 새 아이디어 · 개선안)
      ▼
[03] Opus 5.5 — 최종 합본      prompts/03_opus_final_spec.md
         출력: SPEC.md          (구현용 최종 사양 + 채택/기각 판정 로그)
```

## 왜 이 순서인가

| 단계 | 모델 | 역할 | 이유 |
|---|---|---|---|
| 01 | Opus | 통합자 | 긴 원문 맥락을 요약 없이 그대로 읽고 구조화. 요약본을 주면 결정의 근거가 사라짐 |
| 02 | Astra | 반대 검토자 | 다른 모델 계열이 검토해야 같은 맹점을 공유하지 않음. 문서 재작성이 아니라 **ID 기반 지적**만 하도록 제한 |
| 03 | Opus | 판정자 + 편집자 | 지적을 무조건 수용하지 않고 항목별로 채택/부분채택/기각/보류를 판정한 뒤 SPEC으로 합침 |

## 실행 방법

1. `runs/<YYYY-MM-DD>-<주제>/` 폴더를 만듭니다.
2. 전체 대화를 **편집하지 말고** `00_FULL_CHAT.md`로 저장합니다. (화자 표시 `USER:` / `ASSISTANT:` 유지)
3. **Opus**: `prompts/01_opus_integrate.md` 내용 + `00_FULL_CHAT.md` 전문 → 결과를 `01_INTEGRATED.md`로 저장.
4. **Astra**: `prompts/02_astra_review.md` 내용 + `01_INTEGRATED.md` 전문 → 결과를 `02_ASTRA_REVIEW.md`로 저장.
   - 원문 대화는 넣지 않습니다. Astra는 통합 문서만 보고 판단해야 통합 단계의 누락도 드러납니다.
5. **Opus (새 대화)**: `prompts/03_opus_final_spec.md` 내용 + `01_INTEGRATED.md` + `02_ASTRA_REVIEW.md` (+ 선택: `00_FULL_CHAT.md`) → `SPEC.md`로 저장.
6. `SPEC.md`를 구현 에이전트(Claude Code 등)에 그대로 넘깁니다.

```
runs/2026-09-25-example/
├── 00_FULL_CHAT.md
├── 01_INTEGRATED.md
├── 02_ASTRA_REVIEW.md
└── SPEC.md
```

## 운영 규칙

- **ID 체계를 끝까지 유지**합니다. 01에서 붙인 `H-`, `R-`, `D-`, `P-` 등의 ID를 02가 참조하고, 03이 판정 로그에서 다시 참조합니다.
- **인용은 검증 대상**입니다. Astra가 제시한 선행 연구는 03에서 `[검증 필요]` 표시가 붙은 채로 들어가며, 사람이 확인하기 전에는 “중복이므로 폐기” 근거로 쓰지 않습니다.
- 대화가 컨텍스트 한도를 넘으면 시간순으로 나눠 01을 여러 번 돌린 뒤, 마지막에 “이 부분 통합본들을 하나로 합쳐라”는 지시와 함께 01 프롬프트를 한 번 더 실행합니다.
- 02 결과가 부실하면(지적이 전부 Minor 등) 같은 프롬프트로 한 번 더 돌리고 “이전 검토에서 놓친 Critical/Major만 찾아라”를 덧붙입니다.
- 각 단계 산출물은 커밋해 두면 판단 이력이 남습니다.
