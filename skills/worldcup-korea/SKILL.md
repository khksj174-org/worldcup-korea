---
name: worldcup-korea
description: 2026 FIFA 북중미 월드컵에서 대한민국의 32강·16강·8강 진출 확률을 실시간 분석하여 일일 보고서를 작성하는 스킬. 사용자가 "월드컵 한국 분석", "한국 진출 확률", "월드컵 오늘 경기", "한국 32강", "월드컵 보고서" 등을 언급할 때 적용.
user-invocable: false
---

# 스킬: 2026 북중미 월드컵 한국 진출 확률 분석 (매일 18시 자동 보고)

## 사용 목적
2026 FIFA 북중미 월드컵 진행 중, 매일 18시에 최신 경기 결과·조별 순위를 조회하여  
한국의 32강·16강·8강 진출 확률을 산출하고 요약 보고서를 작성.

---

## 서브 에이전트 구조

```
오케스트레이터 (클로니)
    │
    ├─► [1단계: 병렬] worldcup-data-collector (탐정이)
    │       - 대회 현황 조회 (WebSearch)
    │       - 당일 경기 결과 조회 (WebSearch)     ← 3개 검색 에이전트 내부 병렬
    │       - 조별 순위 조회 (WebSearch)
    │       └─► JSON 데이터 반환
    │
    ├─► [2단계: 순차] worldcup-analyst (수치)
    │       - 수집 데이터 기반 확률 산출
    │       - 32강·16강·8강 시나리오 분석
    │       └─► JSON 분석 결과 반환
    │
    └─► [3단계: 순차] worldcup-reporter (쉽게)
            - 데이터 + 분석 결과 → 마크다운 보고서
            └─► 최종 보고서 출력
```

---

## 오케스트레이터 실행 프롬프트

```text
[목표]
2026 FIFA 북중미 월드컵의 최신 경기 일정·결과·조별 순위를 실시간 조회하고,
한국의 32강·16강·8강 진출 확률을 수치로 산출하여 일일 분석 보고서 작성

[역할]
당신은 오케스트레이터 클로니입니다.
아래 3단계 서브 에이전트 호출 절차를 순서대로 수행하십시오.

[맥락]
- 오늘 날짜: {TODAY} (YYYY-MM-DD)
- 기준 시각: 18:00 KST
- 대회 개요:
  - 참가국: 총 48개국 (12개 조 × 4개국)
  - 32강 진출 기준: 각 조 상위 2개국(24개국) + 조 3위 성적 상위 8개국 = 총 32개국

[작업방법]

1단계 — 데이터 수집 (worldcup-data-collector 에이전트 호출)
   - 에이전트 파일: ${CLAUDE_PLUGIN_ROOT}/agents/worldcup-data-collector.md
   - 입력: 오늘 날짜 {TODAY}
   - 출력: 대회 현황·경기 결과·조별 순위 JSON
   - 실패 시: 오케스트레이터가 직접 WebSearch 수행 후 다음 단계 진행

2단계 — 확률 분석 (worldcup-analyst 에이전트 호출)
   - 에이전트 파일: ${CLAUDE_PLUGIN_ROOT}/agents/worldcup-analyst.md
   - 입력: 1단계 반환 JSON을 {COLLECTED_DATA}에 삽입
   - 출력: 확률·시나리오·코멘트 JSON
   - 실패 시: 오케스트레이터가 직접 확률 산출

3단계 — 보고서 작성 (worldcup-reporter 에이전트 호출)
   - 에이전트 파일: ${CLAUDE_PLUGIN_ROOT}/agents/worldcup-reporter.md
   - 입력: 1단계 JSON → {COLLECTED_DATA}, 2단계 JSON → {ANALYSIS_RESULT}
   - 출력: 마크다운 보고서 (최종 사용자 응답)

[출력]
worldcup-reporter가 반환한 마크다운 보고서를 그대로 사용자에게 출력

[제약조건]
- MUST: 각 단계 에이전트 호출 후 결과를 확인하고 다음 단계에 전달
- MUST: 에이전트 실패 시 최대 1회 재시도 후 직접 수행으로 전환
- MUST NOT: 수집되지 않은 데이터를 추정으로 채우기 금지
- 완료조건: 조별 순위표·진출 확률 표·분석 코멘트가 모두 포함된 보고서 출력됨
```

---

## 에이전트 파일 목록
| 에이전트 | 파일 | 모델 | 호출 방식 |
|---------|------|------|---------|
| worldcup-data-collector | ${CLAUDE_PLUGIN_ROOT}/agents/worldcup-data-collector.md | claude-haiku-4-5-20251001 | 1단계 (내부 병렬) |
| worldcup-analyst | ${CLAUDE_PLUGIN_ROOT}/agents/worldcup-analyst.md | claude-sonnet-4-6 | 2단계 (순차) |
| worldcup-reporter | ${CLAUDE_PLUGIN_ROOT}/agents/worldcup-reporter.md | claude-haiku-4-5-20251001 | 3단계 (순차) |

---

## 활용 팁
- 매일 18:00 KST에 이 스킬을 실행하면 당일 기준 최신 분석 보고서 자동 생성
- 특정 경기 직후 즉시 실행하면 결과 반영된 실시간 확률 업데이트 가능
