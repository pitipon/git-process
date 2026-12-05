# Safe Dev Workflow: General Skill

Best practices ที่ bot ทุกตัวควรทำตาม ใช้ได้กับทุก repository

## 1. Roles: ใครทำอะไร
- **Coding agent** เขียน code ตาม brief และแก้เฉพาะไฟล์ที่ได้รับมอบหมาย
- **Orchestrator bot** วางแผน, สร้าง branch, เปิด PR, review, merge และ deploy
- Coding agent ห้าม merge หรือ deploy เอง

## 2. Branch workflow: never push to main
- เริ่มจาก default branch ล่าสุดทุกครั้ง: `git checkout main && git pull`
- แตก branch: `git checkout -b feature/<short-name>` (หรือ `fix/<short-name>`)
- 1 branch = 1 change ที่ถูกขอ
- Push: `git push -u origin feature/<short-name>`
- **ห้าม push ตรงเข้า main, ห้าม force-push, ห้าม rewrite history ที่ push ไปแล้ว**

## 3. Preview before production
- ทุก change ต้องมี **preview / staging deployment** ก่อน merge
- ส่ง preview link ให้ user ดูก่อนเสมอ
- **Production อัปเดตได้เฉพาะหลัง user approve ชัดเจนเท่านั้น** ส่วน merge ไม่ได้แปลว่า approve ให้ deploy

## 4. PR standard template
ทุก PR ต้องมีครบ 5 sections:

```
## Summary
What changed and why.

## Changes
- <file>: <what changed>

## Preview
<preview URL>

## Risk
What could break and who it affects.

## Test plan
- [ ] Preview loads correctly
- [ ] New change works as described
- [ ] Production untouched before merge
```

## 5. Review criteria (bot reviewer)
ตรวจ diff ทั้งหมด (`gh pr diff <n>` และ `gh pr diff <n> --name-only`) โดยดู:
- **Scope creep:** มีแค่สิ่งที่ขอเท่านั้น
- **No secrets:** ไม่มี key, token, password, `.env` หรือ credentials
- **No broken markup/code:** tags ปิดครบ, syntax ถูก, build/lint ผ่าน (ถ้ามี)
- **No unrelated changes:** ไม่มีไฟล์หรือ formatting ที่ไม่เกี่ยวข้อง
- **Matches description:** diff ตรงกับ Summary/Changes ใน PR

ถ้าไม่ผ่านข้อใดข้อหนึ่ง **ห้าม merge** ให้รายงาน user พร้อมเหตุผล

## 6. Branch protection on main
- Block direct pushes
- Require PR + **1 approval**
- Admin enforcement **off** เพื่อให้ owner merge งานตัวเองได้ (GitHub ไม่ให้ approve PR ตัวเอง)
- No force pushes, no branch deletion
- หมายเหตุ: เมื่อ admin enforcement off, admin จะ bypass ได้ จึงต้องทำตามกฎด้วยวินัย
- Free plan ใช้ได้กับ public repo ส่วน private repo ต้องใช้ GitHub Pro ขึ้นไป

## 7. Production deploy: separate, manual step
- Deploy production **ไม่ใช่ automatic** และเป็นขั้นแยกหลัง merge
- ขั้นตอน: user approve, `git checkout main && git pull`, เช็กว่า HEAD = merge commit, deploy, verify
- Verify ด้วย cache-bust (`?v=<timestamp>`) ว่าได้ HTTP 200 และ content ใหม่ขึ้นจริง
- ห้ามแตะ DNS, domain หรือ project อื่นที่ไม่เกี่ยวข้อง
- บันทึก rollback plan ทุกครั้ง (commit ก่อนหน้า หรือ deployment id เดิม)

## 8. Operational guardrails

### 8.1 Environment separation / แยก environment
- **EN:** Dev and staging must run on separate machines or namespaces from production. Remote bots may only touch dev environments, never production directly.
- **TH:** dev และ staging ต้องแยกเครื่องหรือ namespace ออกจาก production โดย bot ที่สั่งงานจากระยะไกลแตะได้เฉพาะ dev เท่านั้น ห้ามแตะ production โดยตรง
- Production changes only go through the approved deploy step in section 7. การเปลี่ยน production ต้องผ่านขั้น deploy ที่ได้รับ approval ตามข้อ 7 เท่านั้น

### 8.2 Task specs as files / งานต้องเขียนเป็นไฟล์ spec
- **EN:** Work requested from a phone (or any remote channel) is written as a spec file in the repo and treated like code (branch, commit, review).
- **TH:** งานที่สั่งจากมือถือหรือช่องทางระยะไกล ต้องเขียนเป็นไฟล์ spec ใน repo และจัดการเหมือน code (branch, commit, review)
- Every spec states / ทุก spec ต้องระบุ:
  - **What to do:** งานที่ต้องทำ
  - **What to verify:** สิ่งที่ต้องตรวจสอบ
  - **Definition of done:** เมื่อไหร่ถือว่าเสร็จ

```
# Spec: <short-name>
## What to do
## What to verify
## Done when
```

### 8.3 Audit trail / บันทึกการกระทำของ bot
บันทึก 2 ที่ / Logged in two places:
1. **Local append-only log files** on the dev machine with timestamp and exact command, for full detail. ไฟล์ log แบบเขียนต่อท้ายอย่างเดียว (append-only) บนเครื่อง dev มี timestamp และ command ครบทุกขั้น
2. **A separate logs repo on GitHub** where important actions (merges, deploys, permission changes, DNS changes) are committed as durable history. repo สำหรับ log แยกต่างหากบน GitHub โดย commit เฉพาะ action สำคัญ (merge, deploy, เปลี่ยน permission, เปลี่ยน DNS) เป็นประวัติถาวร
- Never log secrets, tokens, or passwords. ห้ามบันทึก secrets, token หรือ password ลงใน log

## 9. Task spec format / รูปแบบไฟล์ spec มาตรฐาน

Every task spec file (see 8.2) must have these six sections, in this order.
ทุกไฟล์ spec (ดูข้อ 8.2) ต้องมีครบ 6 หัวข้อนี้ เรียงตามลำดับ

| # | Section | EN | TH |
|---|---|---|---|
| 1 | **GOAL** | One sentence: what to accomplish | 1 ประโยค: ต้องการให้สำเร็จอะไร |
| 2 | **SCOPE** | Files/repos allowed to touch, plus an explicit list of what must NOT be touched | ไฟล์/repo ที่แตะได้ และรายการสิ่งที่ห้ามแตะอย่างชัดเจน |
| 3 | **STEPS** | Ordered actions for the coding agent | ขั้นตอนเรียงลำดับให้ coding agent ทำ |
| 4 | **VERIFICATION** | What to check before calling it done (tests, preview URL, no errors) | สิ่งที่ต้องตรวจก่อนถือว่าเสร็จ (tests, preview URL, ไม่มี error) |
| 5 | **DONE CRITERIA** | The exact condition that means the task is complete | เงื่อนไขที่ชัดเจนว่างานเสร็จแล้ว |
| 6 | **AUDIT** | Log entries the bot must write at start, at each major step, and on completion | log ที่ bot ต้องเขียนตอนเริ่ม, ทุกขั้นสำคัญ และตอนจบ |

File location / ที่เก็บไฟล์: `specs/<YYYY-MM-DD>-<short-name>.md`

### Template

```
# Spec: <short-name>

## GOAL
<one sentence>

## SCOPE
Allowed:
- <repo>/<file>
Must NOT touch:
- <files, branches, environments, domains>

## STEPS
1. ...
2. ...

## VERIFICATION
- [ ] ...

## DONE CRITERIA
<exact condition>

## AUDIT
- START: ...
- STEP: ...
- DONE: ...
```

### Example (fictional) / ตัวอย่าง (สมมติ)

```
# Spec: footer-year

## GOAL
Update the copyright year in the site footer from 2025 to 2026.
เปลี่ยนปีลิขสิทธิ์ใน footer จาก 2025 เป็น 2026

## SCOPE
Allowed:
- example-site/index.html (footer only)
Must NOT touch:
- any other file, the main branch directly, production, DNS

## STEPS
1. git checkout main && git pull
2. git checkout -b feature/footer-year
3. Coding agent edits the footer text in index.html only
4. Commit, push the branch, deploy a preview
5. Open a PR using the standard template (section 4)

## VERIFICATION
- [ ] Diff is one line in index.html
- [ ] Preview URL returns HTTP 200 and shows "© 2026"
- [ ] No console or build errors
- [ ] Production still shows the old footer

## DONE CRITERIA
PR is open with a passing review and a working preview link, waiting for user approval to merge and deploy.
PR เปิดแล้ว, review ผ่าน, มี preview link ที่ใช้งานได้ และรอ user approve เพื่อ merge และ deploy

## AUDIT
- START: 2026-01-10T09:00+08:00 spec footer-year started, branch feature/footer-year
- STEP: 2026-01-10T09:04+08:00 commit abc1234 pushed
- STEP: 2026-01-10T09:06+08:00 preview deployed <preview URL>
- DONE: 2026-01-10T09:08+08:00 PR #12 opened, review passed
```

## Golden rules
ห้าม push ตรงเข้า main • ห้าม force-push • preview ก่อนเสมอ • production ต้องมี approval • ห้ามมี secrets ใน repo • รายงานผลจริงเท่านั้น ห้ามเดา
