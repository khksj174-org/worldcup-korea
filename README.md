# law-consult 플러그인

법률상담 팀(law-consult)의 스킬·에이전트를 패키징한 Claude Code 플러그인.  
팀 내 개발된 자동화 스킬을 회사 전체에 공유하기 위한 단일 플러그인 구조로 제공.

---

## 기능

### 스킬

| 슬래시 명령 | 설명 |
|------------|------|
| `/law-consult:worldcup-korea` | 2026 FIFA 북중미 월드컵 한국 진출 확률 실시간 분석 보고서 생성 |

#### `/law-consult:worldcup-korea`

- **목적**: 매일 18:00 KST 기준 최신 경기 결과·조별 순위 조회 → 한국 32강·16강·8강 진출 확률 산출 → 일일 보고서 출력
- **인자**: 날짜 `YYYY-MM-DD` (생략 시 오늘 날짜 사용)
- **에이전트 파이프라인**:
  1. `worldcup-data-collector` — WebSearch로 대회 현황·경기 결과·조별 순위 수집
  2. `worldcup-analyst` — 수집 데이터 기반 진출 확률 산출 및 시나리오 분석
  3. `worldcup-reporter` — 분석 결과를 일반 팬 눈높이 마크다운 보고서로 변환

---

## 디렉토리 구조

```
(plugin root)
├── .claude-plugin/
│   ├── plugin.json          # 플러그인 메타데이터
│   └── marketplace.json     # 마켓플레이스 등록 정보
├── skills/
│   └── worldcup-korea/
│       └── SKILL.md         # 월드컵 한국 분석 스킬
├── agents/
│   ├── worldcup-data-collector.md
│   ├── worldcup-analyst.md
│   └── worldcup-reporter.md
├── commands/
│   └── worldcup-korea.md    # 슬래시 명령 정의
└── README.md
```

---

## 설치

### 로컬 디렉토리에서 설치

```bash
claude plugin install /path/to/law-consult
```

### Git 저장소에서 설치

```bash
claude plugin install https://github.com/your-org/law-consult
```

### 마켓플레이스에서 설치

```bash
claude plugin install law-consult
```

---

## 조회

설치된 플러그인 목록 확인:

```bash
claude plugin list
```

플러그인 상세 정보 확인:

```bash
claude plugin info law-consult
```

---

## 업그레이드

```bash
claude plugin upgrade law-consult
```

전체 플러그인 일괄 업그레이드:

```bash
claude plugin upgrade --all
```

---

## 삭제

```bash
claude plugin uninstall law-consult
```

---

## 유효성 검사

플러그인 구조·스키마 검증:

```bash
claude plugin validate .
```

---

## 사용 예시

```
# 오늘 기준 월드컵 한국 분석 보고서
/law-consult:worldcup-korea

# 특정 날짜 기준 분석
/law-consult:worldcup-korea 2026-06-22
```
