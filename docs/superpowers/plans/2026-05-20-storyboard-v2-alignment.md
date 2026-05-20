# 08 Storyboard v2.0 Alignment Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Apply the 4-commit single-PR change set from spec `docs/superpowers/specs/2026-05-20-storyboard-v2-alignment-design.md` to physically modify `08_스토리_보드.md` (→ v2.0) and `06-A_관리자_화면_기능_정의서.md` (→ v1.1) so that storyboard, requirements (07), screen definitions (06/06-A), and project plan (01) are fully aligned.

**Architecture:** Documentation-only inline edits. No code, no tests in the traditional sense — verification is grep/wc content presence checks against expected anchors. Each of the 4 spec §5 commits is a self-contained logical unit; failures roll back to the previous task's commit. The plan deliberately uses text anchors (heading lines, exact "So that" sentences) instead of line numbers so reordering between tasks does not invalidate later anchors.

**Tech Stack:** Markdown, Git, standard POSIX shell (grep, wc, sed). Edit tool with exact `old_string`/`new_string` pairs.

---

## Source Materials

The implementer should keep these open while working:

| Doc | Role | Path |
|---|---|---|
| Spec | Authoritative design doc for this work | `docs/superpowers/specs/2026-05-20-storyboard-v2-alignment-design.md` |
| 08 (target) | The file being mutated to v2.0 | `08_스토리_보드.md` |
| 06-A (target) | The file being mutated to v1.1 | `06-A_관리자_화면_기능_정의서.md` |
| 07 (source of truth for ACs) | FR table rows supply the Acceptance Criteria text for every new US | `07_요구사항_정의서.md` §2 |
| 06 (source of truth for screen IDs) | `SCR-W-*` IDs and screen behavior | `06_화면_기능_정의서.md` §6.2 |
| 01 (source for persona alignment) | §1.3.4 스터디 그룹 멤버 absorption rationale | `01_프로젝트_계획서.md` |

## Authoring Rules (apply to every new User Story)

Every new User Story in Task 2/3/4 follows the exact 08 v1.1 format:

```markdown
#### US-<id>: <한국어 제목>

> **As a** <페르소나 표기 — 예: 개발자 김시냅스 (P1)>
> **I want to** <원하는 동작>
> **So that** <기대 이익>

| 항목 | 내용 |
|------|------|
| **페르소나** | <P1~P4 중 해당, 다중인 경우 콤마> |
| **우선순위** | <P0/P1> |
| **관련 화면** | <SCR-W-... / SCR-A-... — 06 §6.2 또는 06-A §6-A.1에 존재해야 함> |
| **관련 FR** | <FR-... — 07 §2에 존재해야 함> |

**Acceptance Criteria:**
- [ ] <항목 1 — 07 FR 인수 조건의 첫 번째 bullet을 화면 동작 기준으로 풀어 작성>
- [ ] <항목 2>
- [ ] <항목 3>
- [ ] <항목 4>
- [ ] <항목 5>
```

**Hard rules:**
1. Acceptance Criteria는 **5~6개**를 넘지 않는다. 07 FR의 인수 조건 bullet과 06 화면 동작 표를 종합하여 5~6 항목으로 축약한다.
2. 모든 화면 ID와 FR ID는 06/06-A/07에 **이미 존재해야 한다** (신설은 SCR-A-ADMIN-010 한 곳 뿐).
3. "As-a / I want to / So that" 문장은 페르소나 카드 §1의 Pain Point를 반영하여 작성한다 (LLM 톤이 아닌 사용자 voice).
4. 우선순위는 07 FR의 우선순위와 동일하게 표기한다.

---

## Pre-flight

- [ ] **Step P1: Confirm clean working state on target files**

Run:
```bash
git status --short -- 08_스토리_보드.md 06-A_관리자_화면_기능_정의서.md
```
Expected: empty output (no uncommitted changes on these two files).

- [ ] **Step P2: Confirm spec is committed**

Run:
```bash
git log -1 --format=%H -- docs/superpowers/specs/2026-05-20-storyboard-v2-alignment-design.md
```
Expected: a commit hash printed (the spec must be committed before this work starts).

- [ ] **Step P3: Snapshot current line counts (baseline)**

Run:
```bash
wc -l 08_스토리_보드.md 06-A_관리자_화면_기능_정의서.md
```
Expected output reference:
```
  537 08_스토리_보드.md
  563 06-A_관리자_화면_기능_정의서.md
```
Record these for later delta verification. Final expected: 08 ≈ 1000+, 06-A ≈ 595+.

---

## Task 1: Commit 1 — Epic 1~7 메타데이터 박스 통일

**Files:**
- Modify: `08_스토리_보드.md` (14 User Stories: US-1.1, US-1.2, US-2.1, US-2.2, US-2.3, US-3.1, US-3.2, US-3.3, US-4.1, US-4.2, US-5.1, US-6.1, US-7.1, US-7.2)

**Rationale:** Make Epic 1~7 visually and structurally symmetric with Epic 8~11 (which already have these metadata boxes). This is pure formatting — no acceptance criteria content changes.

### Metadata box parameter table (Task 1 only — existing US)

| US | 페르소나 | 우선순위 | 관련 화면 | 관련 FR |
|---|---|---|---|---|
| US-1.1 | 개발자 김시냅스 (P1) | P0 | SCR-W-AUTH-001, SCR-W-AUTH-005 | FR-AUTH-001 |
| US-1.2 | 대학원생 이연구 (P2) | P1 | SCR-W-AUTH-003, SCR-W-SETTINGS-002 | FR-AUTH-003 |
| US-2.1 | 개발자 김시냅스 (P1) | P0 | SCR-W-NOTE-002 | FR-NOTE-001 |
| US-2.2 | 대학원생 이연구 (P2) | P0 | SCR-W-NOTE-002 | FR-NOTE-002 |
| US-2.3 | 대학원생 이연구 (P2) | P0 | SCR-W-SEARCH-001 | FR-NOTE-006 |
| US-3.1 | 자격증 박합격 (P3) | P0 | SCR-W-CARD-003, SCR-W-NOTE-002 | FR-CARD-001, FR-CARD-003 |
| US-3.2 | 자격증 박합격 (P3) | P0 | SCR-W-CARD-005 | FR-SRS-001, FR-SRS-002 |
| US-3.3 | 자격증 박합격 (P3) | P1 | SCR-W-DASH-001, SCR-W-DASH-002, SCR-W-DASH-003 | FR-SRS-003 |
| US-4.1 | 대학원생 이연구 (P2) | P0 | SCR-W-CARD-004 | FR-AI-001 |
| US-4.2 | 개발자 김시냅스 (P1) | P0 | SCR-W-SEARCH-001 | FR-AI-002 |
| US-5.1 | 개발자 김시냅스 (P1) | P0 | SCR-W-GRAPH-001 | FR-GRAPH-001, FR-GRAPH-002 |
| US-6.1 | 자격증 박합격 (P3) | P0 | SCR-W-BILLING-001 | FR-BILLING-001, FR-BILLING-004 |
| US-7.1 | 관리자 최운영 (P4) | P0 | SCR-A-ADMIN-001 | FR-ADMIN-001(요약) |
| US-7.2 | 관리자 최운영 (P4) | P0 | **SCR-A-ADMIN-010** | FR-EXPORT-002, FR-EXPORT-003 |

> US-7.2의 `관련 화면`이 SCR-A-ADMIN-010 (신설 예정)로 표기됨. Task 3에서 06-A에 신설되므로 Task 1 시점에는 "예약 ID"로 적되, PR 전체에서 정합이 맞춰진다.

### Sub-steps

- [ ] **Step 1.1: Add metadata box to US-1.1**

Use Edit tool with these exact strings:

`old_string`:
```
> **As a** 개발자 김시냅스 (P1)
> **I want to** GitHub 계정으로 한 번에 로그인하고 싶다
> **So that** 별도 회원가입 절차 없이 바로 서비스를 사용할 수 있다

**Acceptance Criteria:**
- [ ] GitHub OAuth 버튼 클릭 시 GitHub 인증 화면으로 리다이렉트
```

`new_string`:
```
> **As a** 개발자 김시냅스 (P1)
> **I want to** GitHub 계정으로 한 번에 로그인하고 싶다
> **So that** 별도 회원가입 절차 없이 바로 서비스를 사용할 수 있다

| 항목 | 내용 |
|------|------|
| **페르소나** | 개발자 김시냅스 (P1) |
| **우선순위** | P0 |
| **관련 화면** | SCR-W-AUTH-001, SCR-W-AUTH-005 |
| **관련 FR** | FR-AUTH-001 |

**Acceptance Criteria:**
- [ ] GitHub OAuth 버튼 클릭 시 GitHub 인증 화면으로 리다이렉트
```

- [ ] **Step 1.2: Add metadata box to US-1.2 through US-7.2 (13 more)**

Repeat the same pattern for the remaining 13 User Stories. Each `old_string` is the unique `So that` line + blank line + `**Acceptance Criteria:**` + the first existing AC bullet (to make the anchor unique). Use the parameter table above for the metadata box values.

For each US, the anchor format is:
```
> **So that** <unique 문장>

**Acceptance Criteria:**
- [ ] <첫 번째 AC bullet>
```

Replace with:
```
> **So that** <unique 문장>

| 항목 | 내용 |
|------|------|
| **페르소나** | <table 값> |
| **우선순위** | <table 값> |
| **관련 화면** | <table 값> |
| **관련 FR** | <table 값> |

**Acceptance Criteria:**
- [ ] <첫 번째 AC bullet>
```

(첫 AC bullet을 anchor에 포함시키는 이유는 각 US의 `So that` 다음 빈 줄 + `**Acceptance Criteria:**` 패턴이 14곳에서 동일해서 `old_string` 유일성을 잃기 때문.)

- [ ] **Step 1.3: Verify all 14 metadata boxes landed**

Run:
```bash
grep -c "^| \*\*페르소나\*\* |" 08_스토리_보드.md
```
Expected: 26 (12 existing in Epic 8~11 [US-8.1~8.4, US-9.1~9.3, US-10.1~10.3, US-11.1~11.2] + 14 added in Task 1 = 26). If less than 26 → some US missed; identify which by grepping for `^#### US-` and inspecting each.

Run:
```bash
grep -c "^| \*\*관련 FR\*\* |" 08_스토리_보드.md
```
Expected: 26.

- [ ] **Step 1.4: Verify US-7.2 references SCR-A-ADMIN-010**

Run:
```bash
grep -A 6 "^#### US-7.2:" 08_스토리_보드.md | grep "관련 화면"
```
Expected output contains: `SCR-A-ADMIN-010`.

- [ ] **Step 1.5: Diff sanity check**

Run:
```bash
git diff --stat 08_스토리_보드.md
```
Expected: roughly `+98 / -0` (7 lines × 14 boxes).

- [ ] **Step 1.6: Commit**

```bash
git add 08_스토리_보드.md
git commit -m "$(cat <<'EOF'
docs(08): Epic 1~7에 메타데이터 박스(페르소나/우선순위/관련 화면/관련 FR) 통일

Epic 8~11과 동일한 4행 메타데이터 박스를 US-1.1~US-7.2 (14개)에 추가하여
포맷 비대칭 해소. US-7.2의 관련 화면은 SCR-A-ADMIN-010(Task 3 신설)으로
선반영.

Spec: docs/superpowers/specs/2026-05-20-storyboard-v2-alignment-design.md §4.2

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

Verify:
```bash
git log -1 --oneline
```
Expected: `<hash> docs(08): Epic 1~7에 메타데이터 박스...`

---

## Task 2: Commit 2 — 누락 FR 대응 User Story 16개 추가 (Epic 1~6, 8~11)

**Files:**
- Modify: `08_스토리_보드.md` (insert 16 new User Stories into existing Epics)

**Rationale:** Close FR coverage gaps identified in spec §4.3. The 16 US correspond to FR P0/P1 items that had no storyboard counterpart.

### New User Story specifications (16 in this commit)

Each row provides everything needed to author one US. The implementer **writes the As-a/I-want-to/So-that** prose using the persona's voice (see 08 §1 cards) and **distills 5–6 Acceptance Criteria** from the source FR's 인수 조건 column in 07 §2.

| US | Epic | 페르소나 | P | 관련 화면 | 관련 FR | 출처 (07) | 삽입 위치 |
|---|---|---|---|---|---|---|---|
| US-1.3 | 1 인증 | 자격증 박합격 (P3) | P0 | SCR-W-AUTH-002 | FR-AUTH-002 | §2.1 | US-1.2 다음, "---" 직전 |
| US-2.4 | 2 노트 | 대학원생 이연구 (P2) | P1 | SCR-W-NOTE-001 | FR-NOTE-004 | §2.2 | US-2.3 다음, "---" 직전 |
| US-2.5 | 2 노트 | 개발자 김시냅스 (P1) | P1 | SCR-W-NOTE-004 | FR-NOTE-005 | §2.2 | US-2.4 다음, "---" 직전 |
| US-3.4 | 3 카드/SRS | 자격증 박합격 (P3) | P0 | SCR-W-CARD-001 | FR-CARD-002 | §2.3 | US-3.3 다음, "---" 직전 |
| US-3.5 | 3 카드/SRS | 자격증 박합격 (P3) | P1 | SCR-W-SETTINGS-004 | FR-CARD-004 | §2.3 | US-3.4 다음, "---" 직전 |
| US-3.6 | 3 카드/SRS | 자격증 박합격 (P3) | P1 | SCR-W-CARD-004 | FR-SRS-004 | §2.4 | US-3.5 다음, "---" 직전 |
| US-4.3 | 4 AI | 대학원생 이연구 (P2) | P1 | SCR-W-NOTE-002 | FR-AI-003 | §2.6 | US-4.2 다음, "---" 직전 |
| US-4.4 | 4 AI | 개발자 김시냅스 (P1) | P1 | SCR-W-SEARCH-002 | FR-AI-004 | §2.6 | US-4.3 다음, "---" 직전 |
| US-5.2 | 5 그래프 | 개발자 김시냅스 (P1) | **P0** | SCR-W-GRAPH-002, SCR-W-NOTE-002 | FR-GRAPH-003 | §2.5 | US-5.1 다음, "---" 직전 |
| US-6.2 | 6 빌링 | 개발자 김시냅스 (P1) | **P0** | SCR-W-BILLING-001 | FR-BILLING-002 | §2.7 | US-6.1 다음, "---" 직전 |
| US-6.3 | 6 빌링 | 개발자 김시냅스 (P1) | P1 | SCR-W-BILLING-003 | FR-BILLING-003 | §2.7 | US-6.2 다음, "---" 직전 |
| US-8.5 | 8 커뮤니티 | 개발자 김시냅스 (P1) | **P0** | SCR-W-COMM-002 | FR-COMM-002 | §2.9 | US-8.4 다음, "---" 직전 |
| US-8.6 | 8 커뮤니티 | 대학원생 이연구 (P2) | P1 | SCR-W-COMM-006 | FR-COMM-006 | §2.9 | US-8.5 다음, "---" 직전 |
| US-9.4 | 9 게이미피케이션 | 자격증 박합격 (P3) | **P0** | SCR-W-GAME-001 | FR-GAME-004 | §2.10 | US-9.3 다음, "---" 직전 |
| US-10.4 | 10 알림 | 개발자 김시냅스 (P1) | **P0** | SCR-W-NOTI-001 | FR-NOTI-006 | §2.11 | US-10.3 다음, "---" 직전 |
| US-11.3 | 11 관리자 모더 | 관리자 최운영 (P4) | P1 | SCR-A-ADMIN-009 | FR-ADMIN-004 | §2.12 | US-11.2 다음, "---" 직전 |

### Worked example — US-1.3

Below is **one fully written User Story** so the implementer can match the bar for the remaining 15:

```markdown
#### US-1.3: 이메일로 회원가입

> **As a** 자격증 준비자 박합격 (P3)
> **I want to** 이메일과 비밀번호로 회원가입하고 싶다
> **So that** 소셜 계정 없이도 Synapse를 시작할 수 있다

| 항목 | 내용 |
|------|------|
| **페르소나** | 자격증 박합격 (P3) |
| **우선순위** | P0 |
| **관련 화면** | SCR-W-AUTH-002 |
| **관련 FR** | FR-AUTH-002 |

**Acceptance Criteria:**
- [ ] 이메일·비밀번호·표시 이름 입력 폼에서 가입 가능
- [ ] 비밀번호는 8자 이상 + 영문/숫자/특수문자 조합 검증
- [ ] 가입 직후 이메일 인증 메일 발송 (인증 전까지 계정 비활성)
- [ ] 인증 링크 클릭 시 계정 활성화 + 대시보드(SCR-W-DASH-001) 이동
- [ ] 동일 이메일 중복 가입 시 "이미 가입된 이메일" 안내
```

### Sub-steps

- [ ] **Step 2.1: Author US-1.3 and insert after US-1.2**

Use Edit tool. `old_string` is the trailing fragment of US-1.2 + the `---` Epic separator:
```
- [ ] 복구 코드로 MFA 해제 가능

---

### Epic 2: 노트 관리 (PKM)
```
`new_string` is the same fragment **with US-1.3 block (from worked example above) inserted between the last AC bullet and the `---`**:
```
- [ ] 복구 코드로 MFA 해제 가능

#### US-1.3: 이메일로 회원가입

> **As a** 자격증 준비자 박합격 (P3)
> **I want to** 이메일과 비밀번호로 회원가입하고 싶다
> **So that** 소셜 계정 없이도 Synapse를 시작할 수 있다

| 항목 | 내용 |
|------|------|
| **페르소나** | 자격증 박합격 (P3) |
| **우선순위** | P0 |
| **관련 화면** | SCR-W-AUTH-002 |
| **관련 FR** | FR-AUTH-002 |

**Acceptance Criteria:**
- [ ] 이메일·비밀번호·표시 이름 입력 폼에서 가입 가능
- [ ] 비밀번호는 8자 이상 + 영문/숫자/특수문자 조합 검증
- [ ] 가입 직후 이메일 인증 메일 발송 (인증 전까지 계정 비활성)
- [ ] 인증 링크 클릭 시 계정 활성화 + 대시보드(SCR-W-DASH-001) 이동
- [ ] 동일 이메일 중복 가입 시 "이미 가입된 이메일" 안내

---

### Epic 2: 노트 관리 (PKM)
```

- [ ] **Step 2.2: Verify US-1.3 insertion**

Run:
```bash
grep -n "^#### US-1.3:" 08_스토리_보드.md
```
Expected: one match.

- [ ] **Step 2.3: Author and insert US-2.4, US-2.5, US-3.4, US-3.5, US-3.6, US-4.3, US-4.4, US-5.2, US-6.2, US-6.3, US-8.5, US-8.6, US-9.4, US-10.4, US-11.3 (15 more)**

For each, repeat the Step 2.1 pattern:
1. Author the full US block using:
   - Persona, screen IDs, FR ID from the "New User Story specifications" table
   - As-a/I-want-to/So-that lines reflecting that persona's pain point (08 §1)
   - 5–6 Acceptance Criteria distilled from the source FR's 인수 조건 (07 §2)
   - Adhere to the **Authoring Rules** section at the top of this plan
2. Find the `old_string` anchor:
   - For US-N.x where the previous US is US-N.(x-1): the last AC bullet of US-N.(x-1) + blank line + `---` + blank line + `### Epic <N+1>:` header (or if inserting at end of Epic, before the `---` separating Epics).
   - For US-8.5 (after US-8.4) and US-8.6 (after US-8.5): use US-8.4's last bullet ("관리자 처리 후 결과 확인") and US-8.5's last bullet respectively as anchor extensions.
3. Insert the new US block between the last AC bullet of the previous US and the `---`.

Verify after each insertion:
```bash
grep -c "^#### US-" 08_스토리_보드.md
```
Track the count as it grows: starts at 26 (existing in 08 v1.1 = 14 in Epic 1~7 + 4 + 3 + 3 + 2 in Epic 8~11), should end at 26 + 16 = 42 by end of Task 2.

- [ ] **Step 2.4: Final verification — all 16 new US present and well-formed**

Run:
```bash
for us in US-1.3 US-2.4 US-2.5 US-3.4 US-3.5 US-3.6 US-4.3 US-4.4 US-5.2 US-6.2 US-6.3 US-8.5 US-8.6 US-9.4 US-10.4 US-11.3; do
  echo "$us:"
  grep -c "^#### $us:" 08_스토리_보드.md
done
```
Expected: each US prints `1`. If any prints `0` → missing; re-insert.

Run:
```bash
grep -c "^| \*\*관련 FR\*\* |" 08_스토리_보드.md
```
Expected: 26 (after Task 1) + 16 (Task 2) = 42.

- [ ] **Step 2.5: Acceptance criteria sanity check — no US has > 6 bullets**

Run:
```bash
awk '/^#### US-/{us=$0; ac=0; next} /^\*\*Acceptance Criteria:\*\*/{ac=1; n=0; next} ac==1 && /^- \[ \]/{n++} ac==1 && /^---|^####|^### / && n>0 {if(n>6) print us " has " n " ACs"; ac=0}' 08_스토리_보드.md
```
Expected: empty output. If any US has > 6 ACs → distill further.

- [ ] **Step 2.6: Commit**

```bash
git add 08_스토리_보드.md
git commit -m "$(cat <<'EOF'
docs(08): 누락 FR 대응 User Story 16개 추가 (Epic 1~6, 8~11)

07 요구사항 정의서 FR 표에서 08 스토리보드에 미반영된 항목을
User Story로 보강:
- Epic 1: US-1.3 (FR-AUTH-002 이메일 가입, P0)
- Epic 2: US-2.4/2.5 (FR-NOTE-004/005)
- Epic 3: US-3.4/3.5/3.6 (FR-CARD-002/004, FR-SRS-004)
- Epic 4: US-4.3/4.4 (FR-AI-003/004)
- Epic 5: US-5.2 (FR-GRAPH-003 로컬 그래프 뷰, P0)
- Epic 6: US-6.2/6.3 (FR-BILLING-002/003)
- Epic 8: US-8.5/8.6 (FR-COMM-002/006)
- Epic 9: US-9.4 (FR-GAME-004 스트릭, P0)
- Epic 10: US-10.4 (FR-NOTI-006 성취 알림, P0)
- Epic 11: US-11.3 (FR-ADMIN-004)

Spec: docs/superpowers/specs/2026-05-20-storyboard-v2-alignment-design.md §4.3

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## Task 3: Commit 3 — Epic 7 관리자 4개 US 확장 + SCR-A-ADMIN-010 신설

**Files:**
- Modify: `08_스토리_보드.md` (insert US-7.3, US-7.4, US-7.5, US-7.6 into Epic 7)
- Modify: `06-A_관리자_화면_기능_정의서.md` (add SCR-A-ADMIN-010 in 4 places + change history)

**Rationale:** Map all 9 admin screens in 06-A (currently 4 of 9 unmapped) and define the new GDPR request handling screen referenced by US-7.2.

### New Epic 7 User Story specifications (4 in this commit)

| US | 페르소나 | P | 관련 화면 | 관련 FR/NFR | 출처 |
|---|---|---|---|---|---|
| US-7.3 | 관리자 최운영 (P4) | P0 | SCR-A-ADMIN-002 | FR-AUTH-005, FR-AUTH-006 | 07 §2.1, 06-A §6-A.2 ADMIN-002 |
| US-7.4 | 관리자 최운영 (P4) | P0 | SCR-A-ADMIN-003 | FR-AUTH-006 | 07 §2.1, 06-A §6-A.2 ADMIN-003 |
| US-7.5 | 관리자 최운영 (P4) | P0 | SCR-A-ADMIN-004 | NFR-SEC-006 | 07 §3.2, 06-A §6-A.2 ADMIN-004 |
| US-7.6 | 관리자 최운영 (P4) | P0 | SCR-A-ADMIN-005 | NFR-SEC-003 | 07 §3.2, 06-A §6-A.2 ADMIN-005 |

### Worked example — US-7.3

```markdown
#### US-7.3: 테넌트 관리

> **As a** 관리자 최운영 (P4)
> **I want to** 전체 테넌트의 사용량과 상태를 확인하고 정지/활성화하고 싶다
> **So that** 비정상 테넌트(스팸·정책 위반)에 신속히 대응하고 정상 테넌트의 사용량 임계 도달을 사전 안내할 수 있다

| 항목 | 내용 |
|------|------|
| **페르소나** | 관리자 최운영 (P4) |
| **우선순위** | P0 |
| **관련 화면** | SCR-A-ADMIN-002 |
| **관련 FR** | FR-AUTH-005, FR-AUTH-006 |

**Acceptance Criteria:**
- [ ] 이름/ID/플랜/상태 다중 필터로 테넌트 목록 검색 가능
- [ ] 상세 클릭 시 사용량(노트·카드·AI 토큰·스토리지) 게이지 확인
- [ ] 정지/활성화 액션은 사유 입력 모달을 거치고 audit_logs에 기록
- [ ] 사용량 임계치(95% 이상)에 도달한 테넌트를 시각적으로 구분
- [ ] 해당 테넌트로 필터된 감사 로그 화면(SCR-A-ADMIN-004)으로 이동
```

### Sub-steps for 08

- [ ] **Step 3.1: Insert US-7.3 after US-7.2 (within Epic 7)**

`old_string`: end of US-7.2's AC list + the `---` separating Epic 7 from Epic 8:
```
- [ ] 처리 이력 로깅

---

### Epic 8: 커뮤니티 (스터디 그룹 + 공유)
```
`new_string`: same fragment with US-7.3, US-7.4, US-7.5, US-7.6 inserted between the last bullet and the `---`. Author each US following the format from the worked example for US-7.3.

For US-7.4 (사용자 관리), use 06-A §6-A.2 ADMIN-003 "기능 상세" 표 + spec §4.3 row 13:
- 검색(이메일/이름/ID), 정지(사유 선택), 삭제 요청(30일 유예), MFA 강제 해제, 사용자별 감사 로그

For US-7.5 (감사 로그), use 06-A ADMIN-004:
- 다중 필터(테넌트·사용자·action·기간), 행 클릭 → 페이로드 JSON, CSV 내보내기, 90일 보존 명시, 커서 페이지네이션

For US-7.6 (시스템 설정), use 06-A ADMIN-005:
- 플랜 쿼터 인라인 편집, 기능 플래그 토글, Rate Limit 편집, 모든 변경 audit_logs 기록, super_admin 권한 분리 안내

- [ ] **Step 3.2: Verify US-7.3~7.6 insertion**

Run:
```bash
for us in US-7.3 US-7.4 US-7.5 US-7.6; do
  echo "$us:" $(grep -c "^#### $us:" 08_스토리_보드.md)
done
```
Expected: all `1`.

- [ ] **Step 3.3: Verify US-7.2 still references SCR-A-ADMIN-010 (from Task 1)**

Run:
```bash
grep -A 6 "^#### US-7.2:" 08_스토리_보드.md | grep "SCR-A-ADMIN-010"
```
Expected: one match (confirms Task 1's reservation survived later edits).

### Sub-steps for 06-A

- [ ] **Step 3.4: Add SCR-A-ADMIN-010 row to §6-A.1 inventory**

`old_string` (last existing inventory row):
```
| SCR-A-ADMIN-009 | 게이미피케이션 관리 | 통계 / 배지·레벨·XP 설정 CRUD | Web |

---
```
`new_string`:
```
| SCR-A-ADMIN-009 | 게이미피케이션 관리 | 통계 / 배지·레벨·XP 설정 CRUD | Web |
| SCR-A-ADMIN-010 | 데이터 요청 관리 | GDPR 내보내기·삭제 요청 처리, 30일 유예 카운트다운 | Web |

---
```

- [ ] **Step 3.5: Add SCR-A-ADMIN-010 detail section to §6-A.2 (after ADMIN-009 detail)**

`old_string` (the closing `---` of ADMIN-009 detail block, right before §6-A.3 화면 전환):
```
| XP 이벤트 저장 | 전체 교체 | PUT /admin/gamification/xp-config |

---

## 6-A.3 화면 전환
```
`new_string`: insert the full ADMIN-010 detail block between the table and the `---`:
```
| XP 이벤트 저장 | 전체 교체 | PUT /admin/gamification/xp-config |

---

### SCR-A-ADMIN-010: 데이터 요청 관리

```
+------------------------------------------------------------------+
|  [=] Admin > 데이터 요청 관리                  [관리자 ▼]            |
+------------------------------------------------------------------+
|  상태: [ 대기(5) ] [ 처리중(2) ] [ 완료 ] [ 거부 ]                  |
|  유형: [ 내보내기 ▼ ]  기간: [...]   [ 필터 ]                       |
+------------------------------------------------------------------+
|                                                                    |
|  ┌────────────────────────────────────────────────────────────┐   |
|  │ 접수일       │ 사용자         │ 유형     │ 상태   │ 작업    │   |
|  ├────────────────────────────────────────────────────────────┤   |
|  │ 05-20 09:14 │ kim@ex.com    │ export   │ 대기   │ [상세] │   |
|  │ 05-20 08:02 │ lee@ex.com    │ delete   │ 처리중 │ [상세] │   |
|  │ 05-18 17:30 │ park@ex.com   │ delete   │ 유예중 │ [상세] │   |
|  └────────────────────────────────────────────────────────────┘   |
|                                                                    |
+------------------------------------------------------------------+

    ↓ [상세] 클릭 시 ↓

+------------------------------------------------------------------+
|  [←] 데이터 요청 상세 #uuid                                       |
+------------------------------------------------------------------+
|  요청자: lee@ex.com   접수: 2026-05-20 08:02                       |
|  유형: delete (계정 삭제)   상태: 처리중                          |
|                                                                    |
|  ┌─── 요청 상세 ───────────────────────────────────────┐         |
|  │ 테넌트: lab-WS   가입일: 2026-04-10                  │         |
|  │ 보유 데이터: 노트 142건, 카드 820건, 첨부 41MB        │         |
|  │ 30일 유예 종료일: 2026-06-19 (D-30)                   │         |
|  └──────────────────────────────────────────────────────┘         |
|                                                                    |
|  ┌─── 실행 로그 ──────────────────────────────────────┐          |
|  │ 05-20 08:02  요청 접수                                │          |
|  │ 05-20 08:05  사용자 이메일 확인 메일 발송              │          |
|  │ 05-20 09:12  관리자 검토 시작 (최운영)                │          |
|  └────────────────────────────────────────────────────┘          |
|                                                                    |
|  [ 내보내기 실행 ] [ 삭제 승인 (30일 카운트다운) ] [ 거부 ]        |
+------------------------------------------------------------------+
```

**기능 상세:**

| 요소 | 동작 | API |
|------|------|-----|
| 상태/유형 필터 | 다중 조건 AND | GET /admin/data-requests?status=…&type=… (TBD — 04 후속 PR) |
| 상세 | 요청 정보·보유 데이터 요약·실행 로그·카운트다운 | GET /admin/data-requests/{id} (TBD) |
| 내보내기 실행 | export 작업 시작 → 사용자에게 다운로드 링크 메일 | POST /admin/data-requests/{id}/execute (TBD) |
| 삭제 승인 | 30일 유예 카운트다운 시작 → 만료 시 hard delete | POST /admin/data-requests/{id}/approve-deletion (TBD) |
| 거부 | 사유 입력 → 사용자에게 거부 사유 알림 | POST /admin/data-requests/{id}/reject (TBD) |

> **TBD 표시 항목**은 04 본문(API 명세서)에 추가 정의가 필요하며, 본 문서는 화면 구성·기능 정의 범위로 한정한다.

---

## 6-A.3 화면 전환
```

- [ ] **Step 3.6: Add ADMIN-010 edge to §6-A.3 mermaid graph**

`old_string`:
```
    GAME[SCR-A-ADMIN-009<br/>게이미피케이션]

    DASH --> TENANT
```
`new_string`:
```
    GAME[SCR-A-ADMIN-009<br/>게이미피케이션]
    DATAREQ[SCR-A-ADMIN-010<br/>데이터 요청 관리]

    DASH --> TENANT
```

Then add the DASH→DATAREQ edge. Use Edit again:

`old_string`:
```
    DASH --> SETTINGS

    TENANT --> AUDIT
```
`new_string`:
```
    DASH --> SETTINGS
    DASH --> DATAREQ

    TENANT --> AUDIT
```

- [ ] **Step 3.7: Add ADMIN-010 row to §6-A.5 API 매핑 요약**

`old_string`:
```
| ADMIN-009 | GET /admin/gamification/stats, GET/POST /admin/gamification/badges, PATCH /admin/gamification/badges/{id}, GET/PUT /admin/gamification/levels, GET/PUT /admin/gamification/xp-config |

> **TBD 표시 항목**(ADMIN-005의 3개 엔드포인트, ADMIN-003 MFA 강제 해제, ADMIN-007 일괄 처리, ADMIN-008 강제 해체)은 04 본문에 추가 정의가 필요하다.
```
`new_string`:
```
| ADMIN-009 | GET /admin/gamification/stats, GET/POST /admin/gamification/badges, PATCH /admin/gamification/badges/{id}, GET/PUT /admin/gamification/levels, GET/PUT /admin/gamification/xp-config |
| ADMIN-010 | GET /admin/data-requests (TBD), GET /admin/data-requests/{id} (TBD), POST /admin/data-requests/{id}/execute (TBD), POST /admin/data-requests/{id}/approve-deletion (TBD), POST /admin/data-requests/{id}/reject (TBD) |

> **TBD 표시 항목**(ADMIN-005의 3개 엔드포인트, ADMIN-003 MFA 강제 해제, ADMIN-007 일괄 처리, ADMIN-008 강제 해체, ADMIN-010의 5개 엔드포인트)은 04 본문에 추가 정의가 필요하다.
```

- [ ] **Step 3.8: Update 06-A 변경 이력 to v1.1**

`old_string`:
```
| v1.0 | 2026-05-20 | Synapse Team | 06 ADMIN 영역 9개 화면(SCR-A-ADMIN-001~009)의 구성·기능을 단독 정의 |
```
`new_string`:
```
| v1.0 | 2026-05-20 | Synapse Team | 06 ADMIN 영역 9개 화면(SCR-A-ADMIN-001~009)의 구성·기능을 단독 정의 |
| v1.1 | 2026-05-20 | Synapse Team | SCR-A-ADMIN-010 "데이터 요청 관리" 화면 신설 (08 v2.0 US-7.2 매핑) — 인벤토리·화면 상세·화면 전환·API 매핑 4곳 갱신 |
```

- [ ] **Step 3.9: Verify ADMIN-010 lands in all 4 locations**

Run:
```bash
grep -c "SCR-A-ADMIN-010\|ADMIN-010\|DATAREQ" 06-A_관리자_화면_기능_정의서.md
```
Expected: ≥ 6 (1 inventory + 1 detail heading + 2 mermaid mentions + 1 API row + 1 changelog mention).

Run:
```bash
grep -n "데이터 요청 관리" 06-A_관리자_화면_기능_정의서.md
```
Expected: ≥ 3 matches (inventory row, detail heading, changelog).

- [ ] **Step 3.10: Commit**

```bash
git add 08_스토리_보드.md 06-A_관리자_화면_기능_정의서.md
git commit -m "$(cat <<'EOF'
docs(08,06-A): Epic 7 관리자 4개 US 확장 + SCR-A-ADMIN-010 신설

08:
- US-7.3 테넌트 관리 (SCR-A-ADMIN-002 매핑)
- US-7.4 사용자 관리 (SCR-A-ADMIN-003)
- US-7.5 감사 로그 조회·CSV 내보내기 (SCR-A-ADMIN-004)
- US-7.6 시스템 설정 — 플랜 쿼터/기능 플래그/Rate Limit (SCR-A-ADMIN-005)

06-A v1.1:
- SCR-A-ADMIN-010 "데이터 요청 관리" 신규 화면 정의 (GDPR 처리)
- §6-A.1 인벤토리, §6-A.2 상세, §6-A.3 화면 전환, §6-A.5 API 매핑
  4곳 갱신 + 변경 이력 v1.1
- 관련 API는 04 후속 PR에서 정의 (TBD 표기)

Spec: docs/superpowers/specs/2026-05-20-storyboard-v2-alignment-design.md §4.4, §4.7

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## Task 4: Commit 4 — Epic 12 신설 + 페르소나 여정 + v2.0 변경 이력

**Files:**
- Modify: `08_스토리_보드.md` (페르소나 카드 P1·P3 행 추가, Epic 12 신설, §3 여정 확장, 변경 이력 v2.0)

### Sub-steps

- [ ] **Step 4.1: Add "그룹 활동 참여도" row to P1 persona card**

`old_string`:
```
### P1. 개발자 김시냅스 (28세, 주니어 개발자)

| 항목 | 내용 |
|------|------|
| **직업** | 스타트업 백엔드 개발자 (경력 2년) |
| **학습 목표** | 기술 블로그 내용 정리 + 핵심 개념 반복 학습 |
| **현재 Pain Point** | - Notion에 정리한 내용을 다시 보지 않음<br>- Anki를 따로 쓰려니 이중 작업<br>- 개념 간 연결 관계를 파악하기 어려움 |
| **기대 가치** | 한 곳에서 정리 → 복습 → 연결이 되는 통합 워크플로우 |
| **기술 수준** | 마크다운 능숙, CLI/API 친숙, 새 도구 적응 빠름 |
| **사용 빈도** | 매일 30분~1시간 |
| **플랜** | Pro ($9.99/월) |
```
`new_string`: insert a new row before `**플랜**`:
```
### P1. 개발자 김시냅스 (28세, 주니어 개발자)

| 항목 | 내용 |
|------|------|
| **직업** | 스타트업 백엔드 개발자 (경력 2년) |
| **학습 목표** | 기술 블로그 내용 정리 + 핵심 개념 반복 학습 |
| **현재 Pain Point** | - Notion에 정리한 내용을 다시 보지 않음<br>- Anki를 따로 쓰려니 이중 작업<br>- 개념 간 연결 관계를 파악하기 어려움 |
| **기대 가치** | 한 곳에서 정리 → 복습 → 연결이 되는 통합 워크플로우 |
| **기술 수준** | 마크다운 능숙, CLI/API 친숙, 새 도구 적응 빠름 |
| **사용 빈도** | 매일 30분~1시간 |
| **그룹 활동 참여도** | 높음 — 주 3~5회 스터디 그룹 활동(가입·덱 공유·리더보드 확인) |
| **플랜** | Pro ($9.99/월) |
```

- [ ] **Step 4.2: Add "그룹 활동 참여도" row to P3 persona card**

`old_string`:
```
| **기술 수준** | 기본적 앱 사용 능숙, 마크다운 미숙 |
| **사용 빈도** | 매일 20~30분 (출퇴근 모바일) |
| **플랜** | Free → Pro 업그레이드 예상 |
```
`new_string`:
```
| **기술 수준** | 기본적 앱 사용 능숙, 마크다운 미숙 |
| **사용 빈도** | 매일 20~30분 (출퇴근 모바일) |
| **그룹 활동 참여도** | 중간 — 주 2~3회 공유 덱 탐색·복사·평가 |
| **플랜** | Free → Pro 업그레이드 예상 |
```

- [ ] **Step 4.3: Add persona absorption note to §1 머리말**

`old_string`:
```
## 1. 페르소나 (Personas)

### P1. 개발자 김시냅스 (28세, 주니어 개발자)
```
`new_string`:
```
## 1. 페르소나 (Personas)

> 01 §1.3.4의 "스터디 그룹 멤버" 페르소나는 P1·P3에 "그룹 활동 참여도" 항목으로 흡수된다. 별도 페르소나 카드를 분리하지 않으며 Epic 8 커뮤니티 User Story의 actor는 P1·P3로 표기한다.

### P1. 개발자 김시냅스 (28세, 주니어 개발자)
```

- [ ] **Step 4.4: Insert Epic 12 between Epic 11 and §3 (사용자 여정 맵)**

`old_string`: end of Epic 11 (last AC bullet of US-11.2) + `---` + `## 3. 사용자 여정 맵 (User Journey)`:
```
- [ ] 그룹 정지/활성화 처리

---

## 3. 사용자 여정 맵 (User Journey)
```
`new_string`: insert full Epic 12 block between US-11.2's last bullet and the `---`:
```
- [ ] 그룹 정지/활성화 처리

---

### Epic 12: 데이터 및 프라이버시

#### US-12.1: 노트 내보내기 (Markdown/PDF)

> **As a** 개발자 김시냅스 (P1)
> **I want to** 내가 작성한 노트를 Markdown 또는 PDF 파일로 내보내고 싶다
> **So that** 백업하거나 외부 도구에서 추가 작업할 수 있다

| 항목 | 내용 |
|------|------|
| **페르소나** | 개발자 김시냅스 (P1) |
| **우선순위** | P1 |
| **관련 화면** | SCR-W-SETTINGS-004 |
| **관련 FR** | FR-EXPORT-001 |

**Acceptance Criteria:**
- [ ] 단일 노트 또는 다중 노트 선택 후 Markdown/PDF 선택
- [ ] PDF는 코드 블록·이미지·위키링크 시각 표시 보존
- [ ] 내보내기 작업 시작 시 진행률 표시
- [ ] 완료 시 다운로드 링크 표시 + 24시간 유효
- [ ] 진행 중 작업이 있으면 신규 요청 차단 (409 안내)

#### US-12.2: 전체 데이터 내보내기 (GDPR)

> **As a** 대학원생 이연구 (P2)
> **I want to** 내 모든 데이터(노트·카드·복습 기록·설정)를 JSON으로 한 번에 내보내고 싶다
> **So that** GDPR 데이터 이동권을 행사하고 다른 도구로 마이그레이션할 수 있다

| 항목 | 내용 |
|------|------|
| **페르소나** | 대학원생 이연구 (P2) |
| **우선순위** | P0 |
| **관련 화면** | SCR-W-SETTINGS-004 |
| **관련 FR** | FR-EXPORT-002 |

**Acceptance Criteria:**
- [ ] "전체 데이터 내보내기" 버튼 클릭 시 백그라운드 작업 시작
- [ ] 작업 ID와 예상 완료 시간(최대 72시간) 표시
- [ ] 완료 시 이메일로 다운로드 링크 발송 (24시간 유효)
- [ ] 다운로드 파일은 JSON + ZIP 압축, 노트/카드/복습/설정/감사 로그 포함
- [ ] 진행 중 요청은 한 번에 1건으로 제한 (중복 요청 시 409 안내)

#### US-12.3: 계정 삭제 요청 (GDPR)

> **As a** 대학원생 이연구 (P2)
> **I want to** 내 계정과 모든 데이터의 영구 삭제를 요청하고 싶다
> **So that** Synapse 사용을 중단할 때 GDPR 잊혀질 권리를 행사할 수 있다

| 항목 | 내용 |
|------|------|
| **페르소나** | 대학원생 이연구 (P2) |
| **우선순위** | P0 |
| **관련 화면** | SCR-W-SETTINGS-004 |
| **관련 FR** | FR-EXPORT-003 |

**Acceptance Criteria:**
- [ ] "계정 삭제" 클릭 시 30일 유예 안내 + 복구 불가 경고
- [ ] 이메일 확인 코드로 본인 확인 (피싱 방지)
- [ ] 확인 후 계정 즉시 비활성화, 30일 카운트다운 시작
- [ ] 유예 기간 내 로그인 시 삭제 요청 취소 가능
- [ ] 유예 만료 시 hard delete + 삭제 확인 메일 발송

---

## 3. 사용자 여정 맵 (User Journey)
```

- [ ] **Step 4.5: Replace §3 single P3 journey with P1/P2/P3/P4 four journeys**

`old_string`:
```
## 3. 사용자 여정 맵 (User Journey)

### P3. 박합격 — 첫 사용부터 구독까지

```
[1] 앱 설치 → [2] Google 로그인 → [3] 온보딩 투어 
    → [4] 샘플 노트 확인 → [5] AWS 학습 노트 작성 
    → [6] AI 카드 생성 (무료 할당량) → [7] 첫 복습 세션 
    → [8] 매일 복습 루틴 형성 → [9] 무료 할당량 소진 
    → [10] Pro 구독 → [11] 시험 합격!
```

### 핵심 전환 포인트

| 단계 | 전환 트리거 | 이탈 방지 |
|------|------------|-----------|
| 3→4 | 온보딩 완료 보상 (샘플 제공) | 3분 이내 첫 가치 경험 |
| 6→7 | AI 생성 카드 품질 만족 | 카드 편집 기능으로 보완 |
| 9→10 | 할당량 소진 알림 + 학습 통계 제시 | "지금까지 150장 복습, Pro로 계속하세요" |

---
```
`new_string`:
```
## 3. 사용자 여정 맵 (User Journey)

### P1. 김시냅스 — 노트 → 그래프 → 그룹 공유 여정

```
[1] GitHub OAuth 로그인 → [2] 첫 마크다운 노트 작성 (위키링크 사용)
    → [3] 두 번째 노트 작성 → 백링크 자동 생성 확인
    → [4] 그래프 뷰에서 연결 구조 탐색 → [5] AI 카드 자동 생성 시도
    → [6] AWS 스터디 그룹 가입 → [7] 자신의 덱을 그룹에 공유
    → [8] 무료 할당량 소진 → [9] Pro 구독
```

| 단계 | 전환 트리거 | 이탈 방지 |
|------|------------|-----------|
| 2→3 | 위키링크 자동완성으로 첫 백링크 경험 | 빈 그래프에 "첫 노트를 작성하면…" 안내 |
| 4→5 | 그래프에서 고립 노드 발견 → AI 카드 제안 | 카드 미생성 시 그래프 노드 강조로 환기 |
| 7→8 | 그룹원의 덱 평가·복사로 사회적 검증 | 공유 직후 그룹원 활동 알림 |

### P2. 이연구 — 논문 → AI 카드 → 시맨틱 검색 여정

```
[1] Google 로그인 → [2] MFA 설정 → [3] 첫 논문 노트 작성 (LaTeX 포함)
    → [4] AI 카드 자동 생성 (20장) → [5] 카드 검토·편집·저장
    → [6] 시맨틱 검색으로 과거 노트 발견 → [7] RAG Q&A로 개념 정리
    → [8] 14일 무료 체험 → [9] Pro 구독
```

| 단계 | 전환 트리거 | 이탈 방지 |
|------|------------|-----------|
| 1→2 | 연구 데이터 민감성 → MFA 권장 안내 | 보안 설정 미완 시 대시보드 배너 |
| 4→5 | AI 카드 미리보기 + 일괄 승인 | 카드 품질 낮을 때 개별 편집·삭제 |
| 6→7 | 키워드 검색 결과 부족 시 시맨틱 토글 제안 | 결과 0건 시 RAG Q&A 권장 |

### P3. 박합격 — 첫 사용부터 구독까지

```
[1] 앱 설치 → [2] Google 로그인 → [3] 온보딩 투어 
    → [4] 샘플 노트 확인 → [5] AWS 학습 노트 작성 
    → [6] AI 카드 생성 (무료 할당량) → [7] 첫 복습 세션 
    → [8] 매일 복습 루틴 형성 → [9] 무료 할당량 소진 
    → [10] Pro 구독 → [11] 시험 합격!
```

| 단계 | 전환 트리거 | 이탈 방지 |
|------|------------|-----------|
| 3→4 | 온보딩 완료 보상 (샘플 제공) | 3분 이내 첫 가치 경험 |
| 6→7 | AI 생성 카드 품질 만족 | 카드 편집 기능으로 보완 |
| 9→10 | 할당량 소진 알림 + 학습 통계 제시 | "지금까지 150장 복습, Pro로 계속하세요" |

### P4. 최운영 — 관리자 일과 여정

```
[1] 관리자 대시보드 진입 → [2] 미처리 신고 8건·GDPR 요청 3건 확인
    → [3] 신고 상세 검토 → 4건 dismiss / 3건 warn / 1건 remove
    → [4] GDPR 데이터 내보내기 요청 2건 실행 → [5] 콘텐츠 모더레이션 라운드
    → [6] 감사 로그 CSV 내보내기 (월간 보고용) → [7] 일과 종료
```

| 단계 | 전환 트리거 | 이탈 방지 |
|------|------------|-----------|
| 1→2 | 대시보드 "처리 대기" 카드 강조 표시 | 24h SLA 초과 시 빨간 배지 |
| 3→4 | 신고 큐 처리 후 자연스럽게 GDPR 큐로 | GDPR 30일 유예 임박 알림 |
| 6→7 | 일과 종료 전 audit 로그 내보내기 자동 안내 | 미처리 잔량을 명확히 표시 |

---
```

- [ ] **Step 4.6: Update header 변경 이력 to v2.0**

`old_string`:
```
| v1.0 | 2026-05-07 | Synapse Team | 초안 작성 |
| v1.1 | 2026-05-08 | Synapse Team | 커뮤니티(Epic 8), 게이미피케이션(Epic 9), 알림(Epic 10), 관리자 모더레이션(Epic 11) 추가 |
```
`new_string`:
```
| v1.0 | 2026-05-07 | Synapse Team | 초안 작성 |
| v1.1 | 2026-05-08 | Synapse Team | 커뮤니티(Epic 8), 게이미피케이션(Epic 9), 알림(Epic 10), 관리자 모더레이션(Epic 11) 추가 |
| v2.0 | 2026-05-20 | Synapse Team | (1) Epic 1~7에 메타데이터 박스(페르소나/우선순위/관련 화면/관련 FR) 통일. (2) 누락 FR 대응 User Story 23개 신규 추가(Epic 1~6, 8~11). (3) Epic 7에 US-7.3~7.6 추가하여 06-A 9개 관리자 화면 전수 매핑, US-7.2의 관련 화면을 신설 화면 SCR-A-ADMIN-010으로 재매핑. (4) Epic 12 "데이터 및 프라이버시" 신설 — FR-EXPORT-001/002/003 대응 US-12.1~12.3. (5) 페르소나 P1·P3에 "그룹 활동 참여도" 항목 추가 + 01 §1.3.4 스터디 그룹 멤버 흡수 명시. (6) 사용자 여정 맵에 P1·P2·P4 추가(P3 유지). 연계: 06-A v1.1 SCR-A-ADMIN-010 신설. |
```

- [ ] **Step 4.7: Verify all Task 4 changes**

Run:
```bash
grep -c "^#### US-12" 08_스토리_보드.md
```
Expected: 3 (US-12.1, US-12.2, US-12.3).

Run:
```bash
grep -c "^### Epic 12:" 08_스토리_보드.md
```
Expected: 1.

Run:
```bash
grep -c "그룹 활동 참여도" 08_스토리_보드.md
```
Expected: ≥ 2 (one for P1, one for P3).

Run:
```bash
grep -c "^### P[1234]\\. " 08_스토리_보드.md
```
Expected: ≥ 8 (4 in §1 페르소나 카드, 4 in §3 여정 맵).

Run:
```bash
grep "| v2.0 |" 08_스토리_보드.md
```
Expected: one line containing the v2.0 changelog entry.

- [ ] **Step 4.8: Final wc baseline check**

Run:
```bash
wc -l 08_스토리_보드.md 06-A_관리자_화면_기능_정의서.md
```
Expected: 08 grew from 537 → roughly 1000+, 06-A grew from 563 → roughly 595+. If significantly outside this range, audit changes.

- [ ] **Step 4.9: Commit**

```bash
git add 08_스토리_보드.md
git commit -m "$(cat <<'EOF'
docs(08): Epic 12 데이터·프라이버시 신설 + 페르소나 여정 P1/P2/P4 + v2.0 변경 이력

- Epic 12 신설: US-12.1 노트 내보내기 (FR-EXPORT-001),
  US-12.2 전체 데이터 내보내기 GDPR (FR-EXPORT-002 P0),
  US-12.3 계정 삭제 요청 GDPR (FR-EXPORT-003 P0)
- 페르소나 P1·P3 카드에 "그룹 활동 참여도" 항목 추가
- §1 머리말에 01 §1.3.4 "스터디 그룹 멤버" 흡수 명시
- §3 사용자 여정 맵을 P1·P2·P3·P4 4개 여정으로 확장
- 변경 이력 v2.0 추가

Spec: docs/superpowers/specs/2026-05-20-storyboard-v2-alignment-design.md §4.1, §4.5, §4.6, §4.8

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## Final Verification (spec §6.1 정합성 체크리스트)

- [ ] **Step F1: Metadata box presence in all User Stories**

```bash
total_us=$(grep -c "^#### US-" 08_스토리_보드.md)
total_meta=$(grep -c "^| \*\*관련 FR\*\* |" 08_스토리_보드.md)
echo "US count: $total_us  Metadata boxes: $total_meta"
```
Expected: both numbers equal 49 (existing 26 + new 23 = 49). If unequal → some US is missing its metadata box; bisect by Epic.

- [ ] **Step F2: P0 FR coverage**

Manually verify that every P0 FR from 07 §2 (except non-UI ones — FR-AUTH-004 JWT, FR-AUTH-005 RLS, FR-AI-005 사용량 제한, FR-NOTI-002 푸시, FR-NOTI-003 이메일) has at least one 08 User Story referencing it:

```bash
for fr in FR-AUTH-001 FR-AUTH-002 FR-AUTH-003 FR-AUTH-006 \
          FR-NOTE-001 FR-NOTE-002 FR-NOTE-003 FR-NOTE-006 \
          FR-CARD-001 FR-CARD-002 FR-CARD-003 \
          FR-SRS-001 FR-SRS-002 \
          FR-GRAPH-001 FR-GRAPH-003 \
          FR-AI-001 FR-AI-002 \
          FR-BILLING-001 FR-BILLING-002 FR-BILLING-004 \
          FR-EXPORT-002 FR-EXPORT-003 \
          FR-COMM-001 FR-COMM-002 FR-COMM-003 FR-COMM-004 FR-COMM-007 \
          FR-GAME-001 FR-GAME-002 FR-GAME-004 \
          FR-NOTI-001 FR-NOTI-004 FR-NOTI-005 FR-NOTI-006 FR-NOTI-007 \
          FR-ADMIN-001 FR-ADMIN-002 FR-ADMIN-003; do
  count=$(grep -c "$fr" 08_스토리_보드.md)
  if [ "$count" = "0" ]; then echo "MISSING: $fr"; fi
done
```
Expected: empty output (no missing P0 FRs). If any FR is missing → add a US referencing it (or document why it's intentionally not represented in PR body).

- [ ] **Step F3: US-7.2 → SCR-A-ADMIN-010 mapping confirmed**

```bash
grep -A 6 "^#### US-7.2:" 08_스토리_보드.md | grep "관련 화면" | grep SCR-A-ADMIN-010
```
Expected: one match line.

- [ ] **Step F4: §3 has 4 journeys (P1·P2·P3·P4)**

```bash
awk '/^## 3\. 사용자 여정 맵/,/^---$/' 08_스토리_보드.md | grep -c "^### P[1234]\\. "
```
Expected: 4.

- [ ] **Step F5: 06-A v1.1 has ADMIN-010 in all four locations**

```bash
echo "Inventory:" $(grep -c "^| SCR-A-ADMIN-010 |" 06-A_관리자_화면_기능_정의서.md)
echo "Detail heading:" $(grep -c "^### SCR-A-ADMIN-010:" 06-A_관리자_화면_기능_정의서.md)
echo "Mermaid mention:" $(grep -c "DATAREQ" 06-A_관리자_화면_기능_정의서.md)
echo "API mapping:" $(grep -c "^| ADMIN-010 |" 06-A_관리자_화면_기능_정의서.md)
echo "Changelog v1.1:" $(grep -c "^| v1.1 |" 06-A_관리자_화면_기능_정의서.md)
```
Expected:
```
Inventory: 1
Detail heading: 1
Mermaid mention: ≥ 2  (definition node + edge)
API mapping: 1
Changelog v1.1: 1
```

- [ ] **Step F6: Commit count audit**

```bash
git log --oneline -5
```
Expected: top 4 commits are the four `docs(08...)` commits from this PR, plus the earlier spec commit at position 5.

- [ ] **Step F7: PR description draft**

Prepare a PR description that references the spec and lists each commit's purpose. Include the TBD items as known follow-ups (see spec §8).

---

## Rollback Strategy

If any task fails verification and cannot be fixed quickly, reset to the previous task's commit:

```bash
# Reset Task N (still uncommitted)
git checkout -- 08_스토리_보드.md 06-A_관리자_화면_기능_정의서.md

# Reset Task N (already committed) — destructive, requires confirmation
# git reset --hard HEAD~1
```

The 4-commit structure means at most one task's worth of work is lost on rollback.

---

## Self-Review Checklist (for this plan)

| Spec section | Plan task |
|---|---|
| §2.1 In Scope: 08 → v2.0 | Tasks 1-4 |
| §2.1 In Scope: 06-A → v1.1 | Task 3 |
| §3.1 인플레이스 단일 개정 | All tasks edit in place |
| §3.2 페르소나 흡수 | Task 4 Step 4.1-4.3 |
| §3.3 ADMIN-010 신설 | Task 3 Step 3.4-3.9 |
| §3.4 Epic 12 신설 | Task 4 Step 4.4 |
| §4.2 메타데이터 박스 표준 | Task 1 (parameter table + sub-steps) |
| §4.3 23개 신규 US | Task 2 (16) + Task 3 (4) + Task 4 (3) = 23 ✓ |
| §4.4 Epic 7 화면 매핑 갱신 | Task 1 (US-7.2 reservation) + Task 3 (US-7.3~7.6) |
| §4.5 Epic 12 절 위치 | Task 4 Step 4.4 (Epic 11 다음, §3 앞) |
| §4.6 페르소나 여정 P1/P2/P4 추가 | Task 4 Step 4.5 |
| §4.7 06-A SCR-A-ADMIN-010 명세 | Task 3 Step 3.4-3.9 |
| §4.8 v2.0 변경 이력 | Task 4 Step 4.6 |
| §5 커밋 분할 | Tasks 1-4 map 1:1 to commits |
| §6.1 정합성 체크리스트 | Final Verification F1-F7 |
| §7 리스크 대응 | Rollback Strategy + per-task verification |
| §8 후속 작업 (out of scope) | Referenced in PR description (Step F7), not implemented |

All spec requirements traced to a task. No placeholders remaining. ✓
