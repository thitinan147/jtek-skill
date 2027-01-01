# jt

ชุด Agent Skill สองไฟล์สำหรับงานเขียนโค้ดและรีวิวแบบรัดกุม: [`skills/jt/SKILL.md`](skills/jt/SKILL.md) (ลงมือแก้ ตรวจของจริง เปิด PR/MR และรายงาน 5 บรรทัด) และ [`skills/jt-review/SKILL.md`](skills/jt-review/SKILL.md) (รีวิว PR/MR แบบ read-only)

- **ลำดับความสำคัญเมื่อกฎขัดกัน:** `brief > กฎของ repo > jt` ยกเว้นกฎใน `Never` และข้อจำกัด read-only ของ `jt-review` ที่ brief หรือกฎของ repo ไม่สามารถ override ได้
- **สิทธิ์ของ `jt`:** การเรียก `/jt` อนุญาตให้ commit บน work branch ได้ตามจำเป็น (รวม WIP 1 อันตอน stop) แต่ push และเปิด PR/MR ปกติ (ready) ได้เมื่อ checks ผ่านแล้วเท่านั้น เว้นแต่ brief หรือกฎของ repo ห้ามไว้ (ให้จบที่ commit) ถ้า repo บังคับ Draft ให้เปิดเป็น Draft และคงเป็น Draft ไว้
- **ขอบเขตความปลอดภัย:** ไม่ approve, ไม่เปิด auto-merge, ไม่ merge และไม่ deploy
- **การรีวิว:** แยกทำด้วย `/jt-review` โดยอีก vendor (ถ้าไม่มี ใช้คนละ model ใน session แยก ห้าม self-review ใน session เดียวกัน) โพสต์ 1 comment ต่อรอบ (จำกัด 3 รอบ) comment ล่าสุดที่ระบุ `MUST-FIX: 0` บน commit ล่าสุดคือสัญญาณว่าผ่านรีวิวแล้ว ถ้าพบ MUST-FIX ให้แก้บน branch เดิม ผ่าน checks แล้ว push เข้า PR/MR เดิม โดย `jt` ยังทำงานได้แม้ไม่ได้ติดตั้ง `jt-review`

## ทำไม

| agent พลาดแบบไหน | jt / jt-review กันยังไง |
| --- | --- |
| อ้างว่า "tests pass" หรือเช็คแค่ happy-path | ตรวจพฤติกรรมจริงและ resulting state พร้อมพิสูจน์ worst realistic case ตามกฎของ repo (หรือระบุเหตุผลใน `Not run:`) |
| ทำตามแผนที่มีความเสี่ยงรุนแรงที่ brief ไม่ได้กล่าวถึง ผิดจุด หรือซับซ้อนเกินจำเป็น | แย้งแผนก่อนลงมือแก้แล้วเสนอทางเลือกในรายงาน ห้ามเปลี่ยนแผนเองเงียบ ๆ และไม่หยุดเพราะความชอบส่วนตัว |
| แก้แค่ปลายเหตุหรือปล่อยจุดซ้ำทิ้งไว้ | แก้ที่ root cause และตรวจจุดซ้ำในโค้ด (ต้นเหตุหรือจุดซ้ำนอก brief จดใน `Blocked & out-of-brief:`) |
| ทำ test/check ให้อ่อนลงเพื่อให้เขียว | ห้ามทำ test/check ให้อ่อน ถ้าเปลี่ยนค่าคาดหวังของ test เดิมต้องบอกเหตุผลใน `Did:` |
| ออกนอก brief หรือเพิ่ม dependency เงียบ ๆ | เปลี่ยนให้น้อยที่สุดเรื่องเดียว ทำตาม pattern ของ repo และใช้ของเดิมก่อน เพิ่ม dependency ใหม่ได้เฉพาะเมื่อ brief อนุมัติ (หากจำเป็นให้หยุด มิฉะนั้นจดไว้ใน `Blocked & out-of-brief:`) |
| วนแก้ไม่จบ หรือแผนทำไม่ได้ | stop หลังเช็กแดง 3 รอบ, ความล้มเหลวเดิม 2 รอบติด, non-trivial conflict, bug ที่ reproduce ไม่ได้ หรือแผนมีปัญหา แล้ว commit WIP โดยไม่ reset |
| report ลอย ๆ ("เสร็จแล้ว ดูดี") | บังคับ report 5 บรรทัด: `Goal`, `Did`, `Saw`, `Not run`, `Blocked & out-of-brief` |
| ปล่อย PR หลุด merge หรือรีวิวตัวเอง | ห้าม approve / auto-merge / merge; รีวิวแยกด้วย `jt-review` แบบ read-only ข้าม vendor/model โพสต์ 1 comment ต่อรอบ (จำกัด 3 รอบ) |

## ลำดับงาน

```mermaid
flowchart TD
    B["Brief"] --> S1["ขั้น 1: ทวน goal + work branch + อ่านโค้ด/กฎ gate"]
    S1 --> BUG{"เป็น bug?"}
    BUG -->|"ใช่"| REPRO["Reproduce ความล้มเหลวก่อน"]
    REPRO -->|"ทำได้"| PLAN
    REPRO -->|"ทำไม่ได้"| STOP
    BUG -->|"ไม่"| PLAN{"แผนเหมาะสม?"}
    PLAN -->|"ทำไม่ได้/เสี่ยงนอก brief/ผิดจุด/มีทางง่ายกว่ามาก"| STOP
    PLAN -->|"ใช่"| S2["ขั้น 2: แก้ให้น้อยสุด + root cause + test จริง"]
    S2 --> MERGE["ขั้น 3: fetch origin + merge base branch บน origin"]
    MERGE -->|"non-trivial conflict"| STOP
    MERGE -->|"ผ่าน"| CHECK["รัน checks + ตรวจของจริง + พิสูจน์ worst-case"]
    CHECK -->|"แดง"| CAP{"แดง 3 รอบ หรือซ้ำ 2 รอบติด?"}
    CAP -->|"ใช่"| STOP
    CAP -->|"ไม่"| S2
    CHECK -->|"เขียว"| S4["ขั้น 4: อ่าน diff + ตรวจ comment/suppression ใน diff"]
    S4 -->|"หลุดเป้า (นับเป็นรอบแดง)"| CAP
    S4 -->|"ผ่าน"| S5["ขั้น 5: commit เขียวบน work branch"]
    S5 --> ALLOW{"brief หรือ repo ห้าม push / PR/MR?"}
    ALLOW -->|"ห้าม"| RPT["Report 5 บรรทัด"]
    ALLOW -->|"ไม่ห้าม"| PR["push + เปิด PR/MR ปกติ"]
    PR --> RPT
    PR -.->|"รีวิวแยก (read-only, สูงสุด 3 รอบ)"| REV["/jt-review โพสต์ 1 comment/รอบ"]
    REV -.->|"MUST-FIX > 0"| FIX["แก้บน branch เดิม + ผ่าน checks + push"]
    FIX -.-> REV
    STOP["Stop: abort merge, commit WIP เฉพาะงานเรา (ยกเว้นพลาดลง main/default/base)"] --> RPT
```

1. **ตรวจขอบเขตและแผน** ก่อนเขียนลง git ให้อ่าน branch, status และสิ่งที่ push แล้วจาก git ทวน goal 1 ประโยค, เกณฑ์จบ และ work branch (ไม่ใช่ `main`, default branch หรือ base branch; ถ้าพลาด commit ลง branch เหล่านี้ ให้ stop และ report โดยไม่ทำ WIP commit) อ่านโค้ดที่เกี่ยวข้อง คำสั่งตรวจ และกฎ quality gate ของ repo ก่อนแก้ ถ้าเป็น bug ให้ reproduce ก่อน ถ้าแผนทำไม่ได้ มีความเสี่ยงรุนแรงที่ brief ไม่ได้กล่าวถึง ผิดจุด หรือมีวิธีที่ง่ายกว่ามาก ให้หยุดก่อนแก้และเสนอทางเลือกในรายงาน (ห้ามเปลี่ยนแผนเงียบ ๆ)
2. **ลงมือแก้** เปลี่ยนให้น้อยที่สุดเรื่องเดียวภายใน brief ทำตาม pattern เดิมและใช้ของที่มีอยู่ก่อน เพิ่ม dependency ใหม่ได้เฉพาะเมื่อ brief อนุมัติเท่านั้น (หากจำเป็นให้หยุด มิฉะนั้นจดไว้ใน `Blocked & out-of-brief:`) แก้ bug ที่ root cause และตรวจจุดซ้ำ (ส่วนนอก brief จดใน `Blocked & out-of-brief:`) เพิ่มความรอบคอบตามความเสี่ยงเท่านั้น (ไม่ลดลง) โดยงานเสี่ยงสูง (auth, ข้อมูล, public API, migration, backward compatibility) ต้องระบุผลกระทบและวิธีย้อนกลับ เขียนให้ผ่านกฎ quality gate และ test พฤติกรรมจริง
3. **Sync และตรวจของจริง** ก่อนเช็กรอบสุดท้ายให้ `fetch origin` และ `merge` `origin/<base>` (โดย `<base>` คือ base ที่ brief ระบุ หรือ default branch ของ repo; ห้าม rebase; non-trivial conflict ให้ `git merge --abort` แล้ว stop) รัน checks ทั้งหมด ตรวจผลการทำงานและ resulting state จริง พร้อมพิสูจน์ worst realistic case แดงแล้วแก้ที่ต้นเหตุ หยุดเมื่อแดง 3 รอบหรือความล้มเหลวเดิมซ้ำ 2 รอบติด
4. **ตรวจ diff** `fetch origin` แล้วตรวจ diff เทียบกับ `origin/<base>` ว่าตรง goal อยู่ใน brief และมี test จริง (ไม่ผ่านนับเป็นรอบแดง) เฉพาะ comment และ suppression ที่เพิ่มหรือแตะใน diff: ไม่มี comment เล่าโค้ด, ไม่มี suppression ที่ซ่อนปัญหา correctness/safety และห้ามลบคำเตือนที่ไม่เข้าใจ
5. **Commit, เปิด PR/MR และรายงาน** จบด้วย commit ที่เขียว (ยกเว้นตอน stop) และไม่รวมการเปลี่ยนแปลงอื่นที่มีอยู่ก่อนแล้วซึ่งไม่เกี่ยวกับงานในทุก commit ตั้งชื่อ PR/MR ตามกฎของ repo ถ้าไม่มีใช้ `type(scope): subject` เขียน PR/MR body ตาม template ของ repo ก่อน ถ้าไม่มีใช้ `Why`, `What changed`, `Verification` และเพิ่ม `Risk & rollback` สำหรับงานเสี่ยงสูง แนบหลักฐานจริงให้ตรงชนิดงาน ห้ามปลอมหรือใช้ของเก่า ระบุสิ่งที่ไม่ได้รัน หน้าจอที่มีหลายจุดเปลี่ยนให้ตีกรอบและใส่เลข `1..N` โดยไม่ให้ป้ายบังเนื้อหา สิ่งใดที่ควรแนบหลักฐานให้แนบหลักฐานที่วาดกำกับไว้เพื่อให้ review ง่ายขึ้น ไม่จำกัดแค่งาน UI (ใช้ `screen-draw` ถ้ามี หรือเครื่องมืออื่นใดก็ได้) ลงท้าย body ด้วย `Implemented by: <cli> (<model>, <effort>)` (เว้นค่าที่อ่านไม่ได้ ห้ามเดา)

### การรีวิวด้วย `jt-review`

- อ่าน brief หรือเจตนาของ PR/MR และ comment รีวิวก่อนหน้า แล้วอ่าน PR/MR diff ที่ commit ล่าสุดแบบ **read-only** เท่านั้น ห้ามแก้ไฟล์, commit, push, approve, เปิด auto-merge, merge หรือ deploy และห้ามแตะ `.env`, secrets หรือ production (ข้อจำกัด read-only และกฎใน `Never` ไม่สามารถถูก override ได้)
- ต้องเป็นอีก vendor จากผู้เขียน (ถ้าไม่มี ใช้คนละ model ใน session แยก ห้าม self-review ใน session เดียวกัน)
- **MUST-FIX** ครอบคลุมเฉพาะ correctness, security, data loss, broken contract, ขาด test สำคัญ, ไม่ครบตาม brief หรือแก้เกินขอบเขต brief ไม่รวม style nit
- โพสต์ comment รอบละ 1 อันเสมอแม้ `MUST-FIX` เป็น `0` โดยบรรทัดแรกต้องเป็น:
  `Review <n>/3: <cli> (<model>, <effort>) @ <sha> | MUST-FIX: <count>`
  (เว้นค่า `<model>` หรือ `<effort>` ที่อ่านไม่ได้ ห้ามเดา) ตามด้วยรายการเลขข้อระบุ `file:line`, ปัญหา และวิธีแก้
- จำกัด **3 รอบ** แล้วส่งคืนเจ้าของงาน รอบที่ 2–3 ตรวจทั้งว่า MUST-FIX เดิมถูกแก้จริงและตรวจส่วนที่เปลี่ยน ตรวจผล checks จาก CI หรือหลักฐานบน PR/MR ทุกรอบรวมถึงรอบที่ 1
- ถ้า MUST-FIX เดิมซ้ำ หรือผู้เขียนไม่เห็นด้วยกับ MUST-FIX (ผู้เขียนชี้แจงเหตุผลใน comment บน PR/MR แล้วส่งคืน) ให้โพสต์ comment ของรอบนั้นก่อนแล้วหยุดส่งคืนเจ้าของงาน

## ติดตั้ง

clone ครั้งเดียว แล้ว symlink ทั้ง `skills/jt` และ `skills/jt-review` เข้าโฟลเดอร์ skills ของ harness

```bash
git clone https://github.com/thitinan147/jtek-skill.git ~/my-agent-skill/jtek-skill
```

| Harness | คำสั่ง |
| --- | --- |
| Claude Code | `mkdir -p ~/.claude/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.claude/skills/jt && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt-review ~/.claude/skills/jt-review` |
| Cursor | `mkdir -p ~/.cursor/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.cursor/skills/jt && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt-review ~/.cursor/skills/jt-review` |
| Grok Build | `mkdir -p ~/.grok/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.grok/skills/jt && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt-review ~/.grok/skills/jt-review` |
| Antigravity (`agy` CLI, App, IDE) | `mkdir -p ~/.gemini/config/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.gemini/config/skills/jt && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt-review ~/.gemini/config/skills/jt-review` |

- **ลิงก์เดียวพอสำหรับสาม harness:** ลิงก์เข้า `~/.claude/skills/{jt,jt-review}` ครอบคลุม Claude Code, Cursor และ Grok Build ส่วน Antigravity (`agy`) ลิงก์ที่ `~/.gemini/config/skills/{jt,jt-review}`
- **ทางเลือกต่อโปรเจกต์:** symlink เข้า `.agents/skills/{jt,jt-review}` หรือ `.claude/skills/{jt,jt-review}` ในโปรเจกต์แทน home directory
- **อัปเดต:** รัน `git -C ~/my-agent-skill/jtek-skill pull` symlink จะหยิบของใหม่เอง
- **ถอนการติดตั้ง:** ลบ symlink ที่สร้างไว้ (เช่น `rm ~/.claude/skills/jt ~/.claude/skills/jt-review ~/.gemini/config/skills/jt ~/.gemini/config/skills/jt-review`)

## วิธีใช้

ทั้ง `jt` และ `jt-review` ทำงานเฉพาะเมื่อถูกเรียกใช้โดยตรง

### เรียก `/jt`

พิมพ์ `/jt` ตามด้วย brief ที่ตกลงแผนแล้ว `jt` เขียนรายงานตามภาษาของ brief โดยคง label 5 ตัวเป็นภาษาอังกฤษ และคงรูปคำสั่ง path กับผลลัพธ์เดิม

**ตัวอย่าง brief:**

```text
/jt Add a per-IP rate limit (5 requests/minute, return HTTP 429) to POST /login in acme-api.
Reuse the in-memory limiter helper in src/middleware/rateLimit.ts.
Work on branch feat/login-rate-limit.
```

**ตัวอย่าง report 5 บรรทัด:**

```text
- Goal: Limit POST /login to 5 requests/minute per IP and return HTTP 429 on excess requests.
- Did: src/routes/login.ts, tests/login.rateLimit.test.ts (commit 3a9f1c2 on feat/login-rate-limit, PR #42).
- Saw: `npm test` (42/42 pass), `npm run typecheck` (pass); sent 6 rapid curl calls with a max-length email payload to localhost:3000/login — calls 1-5 returned 401, call 6 returned 429 with Retry-After header.
- Not run: Multi-instance load test (in-memory store runs single-process locally).
- Blocked & out-of-brief: None blocked. Noted: POST /register has no rate limit yet (left untouched).
```

การชี้ทางให้กฎหรือบทเรียนใหม่: บังคับด้วยเครื่องได้ -> code/type/lint/test ใน repo; นโยบายเฉพาะ repo ที่ encode ไม่ได้ -> ไฟล์คำสั่งที่ repo นั้นใช้อยู่แล้ว; workflow หรือ judgment ข้ามโปรเจกต์ -> จดให้ `jt` ใน `Blocked & out-of-brief:`

### เรียก `/jt-review`

เรียกใน session แยกด้วยอีก vendor (หรือคนละ model ถ้าไม่มีอีก vendor) โดยส่ง PR/MR ที่ต้องการรีวิว (เลขรอบคำนวณจาก comment รีวิวก่อนหน้าบน PR/MR):

```text
/jt-review Review PR #42 in acme-api.
```

**ตัวอย่าง comment ที่ `jt-review` โพสต์:**

```text
Review 1/3: <cli> (<model>, <effort>) @ 3a9f1c2 | MUST-FIX: 1

1. src/routes/login.ts:42 — Rate limiter keys on req.ip without handling missing IP behind proxy; fall back safely or validate proxy header config and add a regression test.
```

## สิ่งที่ jt ไม่ทำ

- **ไม่ทำ test หรือ check ให้อ่อนลง** และไม่เปลี่ยนค่าคาดหวังของ test เดิมโดยไม่บอกเหตุผลใน `Did:`
- **ไม่แตะ `.env`, secrets หรือข้อมูล/ระบบ production**
- **ไม่ใส่ secrets หรือข้อมูลส่วนตัว** ลงใน PR/MR, comment, หลักฐาน หรือภาพหน้าจอ
- **ไม่ merge เข้าหรือ push ขึ้น `main`, default branch หรือ base branch, ไม่ force-push และไม่ reset ประวัติ git**
- **ไม่ approve PR/MR, ไม่เปิด auto-merge, ไม่ merge PR/MR และไม่ deploy** (และไม่ push หรือเปิด PR/MR เมื่อ brief หรือกฎของ repo ห้าม)
- **ไม่แก้นอก brief** สิ่งที่เจอนอก brief ให้จดไว้ใน `Blocked & out-of-brief:`
- **ไม่วางแผนเองและไม่เปลี่ยนแผนเงียบ ๆ** แผนที่รอคำตอบคนมาก่อน `jt`; ถ้าแผนมีปัญหาให้หยุดแล้วเสนอทางเลือก
- **ไม่แก้ `jt` เองระหว่างทำงานโปรดักต์** จดใน `Blocked & out-of-brief:` แทน
- **ไม่ self-review ใน session เดียวกัน** และ `jt-review` เป็น read-only บนโค้ดเท่านั้น (ไม่แก้โค้ด, commit, push, approve, auto-merge, merge หรือ deploy)

## โครง repo

```text
.
├── skills/
│   ├── jt/SKILL.md          # Agent Skill jt (82 บรรทัด, 902 คำ)
│   └── jt-review/SKILL.md   # Agent Skill jt-review (43 บรรทัด, 463 คำ)
├── README.md                # คู่มือนี้
└── LICENSE                  # สัญญาอนุญาต MIT
```

## License

[MIT](LICENSE)
