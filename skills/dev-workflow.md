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

## Golden rules
ห้าม push ตรงเข้า main • ห้าม force-push • preview ก่อนเสมอ • production ต้องมี approval • ห้ามมี secrets ใน repo • รายงานผลจริงเท่านั้น ห้ามเดา
