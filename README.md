# jt

skill ให้ agent รับ brief แล้วทำให้จบ: ตรวจของจริง แล้ว report 5 บรรทัด (`v0.1.1`)

**jt** คือ Agent Skill ไฟล์เดียวที่ [`skills/jt/SKILL.md`](skills/jt/SKILL.md) ตามมาตรฐาน `SKILL.md`

ส่ง brief มา มันทำงานบน work branch แล้วตรวจกับโปรแกรมที่รันจริง ในเครื่องหรือ dev เมื่อ test เขียวจะ push work branch แล้วเปิด Draft PR/MR ทั้งตอนคนเรียก `/jt` และตอนงานมาจาก brief ถ้า brief หรือกฎของ repo นั้นห้าม push หรือห้ามเปิด PR/MR ให้จบที่ commit

เปิดได้แค่ Draft ไม่ mark ready ไม่ merge คนวางแผนแล้วส่ง brief review เกิดบน Draft หลังเปิด ถ้ามี MUST-FIX jt แก้บน branch เดิมแล้ว push เข้า Draft เดิม การ merge เป็นของคน

## ทำไม

agent มักพลาดแบบเดิม ๆ `jt` กันด้วยกฎที่จับต้องได้:

| agent พลาดแบบไหน | jt กันยังไง |
| --- | --- |
| อ้างว่า "tests pass" หรือเช็คแค่ happy-path | ต้องมีผลจากโปรแกรมที่รันจริง ด้วยข้อมูล worst-case (label/ข้อความยาวสุด จำนวนสูงสุด จอ ~390px และ desktop) หรือบอกว่าทำไมรันไม่ได้ |
| เขียนแล้วพังกฎ quality gate โดยคิดว่า gate ทีหลังจะจับได้ | ต้องอ่านกฎ quality gate ของ repo นั้นก่อนเขียน และเขียนให้ผ่านอยู่แล้ว (เช่น complexity ไม่เกินเพดานอย่าง Sonar 15 ด้วย helper หรือ table-driven test หรือเลี่ยง regex ที่ backtrack ง่าย เมื่อ repo บังคับ) เพราะ gate อาจรันหลัง merge |
| ทำ test หรือ check ให้อ่อนลงเพื่อให้เขียว | ห้ามทำ test/check ให้อ่อน ถ้าเปลี่ยนค่าที่ test เดิมคาดไว้ ต้องบอกเหตุผลใน report |
| ออกนอก brief ไป refactor หรือเก็บกวาด | จำกัดที่การเปลี่ยนเล็กที่สุดเรื่องเดียว สิ่งนอก brief ให้จดไว้ ไม่แก้ และไม่แก้ jt เองระหว่างทำงานโปรดักต์ |
| วนแก้ไม่จบ หรือแผนทำไม่ได้ | stop หลังแดง 3 รอบ ความล้มเหลวเดิม 2 รอบติด non-trivial conflict, bug ที่ reproduce ไม่ได้ หรือแผนที่ทำไม่ได้ แล้ว commit WIP ไม่ reset (commit สุดท้ายตอนจบงานปกติต้องไม่แดง ยกเว้น WIP 1 อันตอน stop) |
| report ลอย ๆ ("เสร็จแล้ว ดูดี") | บังคับ report 5 บรรทัด: goal, สิ่งที่เปลี่ยน, สิ่งที่เห็น, สิ่งที่ไม่ได้รัน, ตัวขวางและโน้ต |
| เปิด PR แล้ว merge เอง | เมื่อ test เขียว push แล้วเปิดได้แค่ Draft review บน Draft นั้น เจอ MUST-FIX ก็แก้บน branch เดิมแล้ว push เข้า Draft เดิม ไม่ mark ready ไม่ merge |

## ลำดับงาน

```mermaid
flowchart TD
    B["Brief"] --> S1["ขั้น 1: ทวน goal + work branch"]
    S1 --> S2["ขั้น 2: อ่านโค้ด, คำสั่งตรวจ + กฎ quality gate"]
    S2 --> BUG{"เป็น bug?"}
    BUG -->|"ใช่"| REPRO["Reproduce ความล้มเหลวก่อน"]
    REPRO -->|"ทำได้"| PLAN
    REPRO -->|"ทำไม่ได้"| STOP
    BUG -->|"ไม่"| PLAN{"แผนทำได้?"}
    PLAN -->|"ไม่"| STOP
    PLAN -->|"ใช่"| S3["ขั้น 3: เปลี่ยนให้น้อยสุด + test จริง"]
    S3 --> MERGE["ขั้น 4: commit, fetch + merge origin/main ครั้งเดียว"]
    MERGE -->|"non-trivial conflict"| STOP
    MERGE -->|"ผ่าน"| CHECK["ผ่านกฎ gate, รัน checks + พิสูจน์ worst-case"]
    CHECK -->|"แดง"| CAP{"แดง 3 รอบ หรือความล้มเหลวเดิม 2 รอบติด?"}
    CAP -->|"ใช่"| STOP
    CAP -->|"ไม่"| FIX["หา root cause แล้วแก้ (ขั้น 3)"]
    FIX --> CHECK
    CHECK -->|"เขียว"| S5["ขั้น 5: อ่าน diff ของตัวเอง"]
    S5 -->|"หลุดเป้า (นับเป็นรอบแดง)"| CAP
    S5 -->|"ผ่าน"| S6["ขั้น 6: commit บน work branch"]
    S6 --> GREEN["test เขียว"]
    GREEN --> ALLOW{"brief หรือ repo ห้าม push / PR/MR?"}
    ALLOW -->|"ห้าม"| RPT["Report 5 บรรทัด"]
    ALLOW -->|"ไม่ห้าม"| DRAFT["push + เปิด Draft PR/MR"]
    DRAFT --> RPT
    STOP["Stop: abort merge ถ้าค้าง, commit WIP, ห้ามลบหรือ reset"] --> RPT
```

1. **ทวน goal** ในหนึ่งประโยค บอกว่า done เห็นได้ยังไง แล้วทำงานบน work branch ไม่ใช่ `main` ถ้า brief ไม่ได้ตั้งชื่อ branch ให้สร้างใหม่ แผนที่รอคำตอบคนมาก่อน `/jt` ถ้าเรียก `/jt` โดยไม่มี card จะทำแค่งานถัดไปที่ตกลงไว้แล้วอันเดียว บอกชื่อ branch ก่อนลงมือ และใช้ MR/PR branch ที่มีอยู่ ถ้า commit ลง `main` หรือ trunk โดยพลาด ให้ stop แล้ว report ห้าม reset หลัง context compaction ให้เช็ก branch, status และสิ่งที่ push แล้วจาก git ก่อนทำต่อ
2. **อ่านโค้ดที่เกี่ยวข้อง คำสั่งตรวจ และกฎ quality gate** ก่อนเขียน ดู `AGENTS.md`, `README` หรือ `Makefile` ไม่มีก็ใช้ test/lint ของ repo นั้น แล้วบอกใน `Saw:` อ่านกฎ gate ของ repo เช่น Sonar quality profile, config ของ `sonar-project`, lint config ถ้าเป็น bug ให้ reproduce ก่อน ทำไม่ได้ก็ stop แผนใน brief ทำไม่ได้ก็ stop
3. **เปลี่ยนให้น้อยที่สุด** เรื่องเดียว แล้ว test พฤติกรรมจริง
4. **ตรวจของจริง** ถึงขั้นนี้ครั้งแรกเท่านั้น: commit งานก่อน แล้ว `git fetch origin` + merge `origin/main` รอบแก้ซ้ำไม่ทำอีก ถ้าเจอ non-trivial conflict ให้ `git merge --abort` แล้ว stop รัน checks ทั้งหมด และเขียนโค้ดให้ผ่านกฎ quality gate ของ repo นั้นอยู่แล้ว เช่น complexity ไม่เกินเพดานอย่าง Sonar 15 ด้วย helper หรือ table-driven test หรือเลี่ยง regex ที่ backtrack ง่าย เมื่อ repo นั้นบังคับ เพราะ gate อาจรันหลัง merge ตรวจ resulting state หลังลงมือทำ ไม่ใช่ดูแค่ success banner หรือ toast ที่บอกว่าสำเร็จ แล้วพิสูจน์ในเครื่องหรือ dev ด้วยข้อมูล worst-case: ข้อความหรือ label ยาวสุด จำนวนชิ้นสูงสุด และทั้งจอมือถือแคบ (~390px) กับ desktop ไม่ใช่แค่ happy-path เป็นหน้าที่คนเขียน ไม่ใช่แค่ reviewer ความกว้างที่ไม่เกี่ยวให้ใส่ `Not run:` แดงแล้วหา root cause กลับไปขั้น 3 แดง 3 รอบ หรือความล้มเหลวเดิม 2 รอบติดกัน ให้ stop
5. **อ่าน diff ของตัวเอง** (`git diff origin/main`) ว่าตรง goal อยู่ใน brief และ test ของจริง ถ้าข้อไหนไม่ใช่ กลับขั้น 3 ซึ่งนับเป็นรอบแดง ล้าง comment และ suppression เฉพาะที่ diff เพิ่มหรือแตะ ลบ comment ที่เล่าว่าโค้ดทำอะไร เก็บเฉพาะที่พิสูจน์ได้ว่าเกี่ยวกับสิ่งที่เราเปลี่ยนไม่ได้ workaround ให้แก้ที่ root cause suppression ที่ซ่อนปัญหา correctness/safety ให้เอาออกแล้วแก้โค้ด constraint comment ที่ค้างให้จดใน `Blocked & out-of-brief:` รายงานจำนวน comment ที่ลบและที่เก็บไว้ใน `Did:`
6. **Commit บน work branch แล้ว report** ไม่ปล่อย commit ที่ test ยังแดงเป็น commit สุดท้าย ยกเว้น WIP 1 อันตอน stop ถ้า commit ก่อน merge แดง ให้เพิ่ม commit เขียวตาม ห้าม reset เมื่อ test ของ `/jt` เขียว ให้ push work branch แล้วเปิด Draft PR/MR ทั้งตอนคนเรียก `/jt` และตอนงานมาจาก brief ถ้า brief หรือกฎของ repo นั้นห้าม push หรือห้ามเปิด PR/MR ให้จบที่ commit เปิดได้แค่ Draft ไม่ mark ready ไม่ merge

   Draft overview คือตัว PR/MR description title เป็น `type(scope): subject` body ไม่เกิน 40 บรรทัด หัวข้อ `##` เรียง `Why`, `What changed`, `Scope`, `Tradeoffs`, `Blast Radius`, `Verification` โดย `Why`, `What changed`, `Verification` บังคับ ที่เหลือไม่มีก็ตัด ห้ามใช้หัวข้อเก่า `## What` / `## Tests` / `## Check on GitLab` และหัวข้อไทยอย่าง `## ทำอะไร` / `## ตรวจแล้ว` ใน `Verification` ใช้หลักฐานให้ตรงกับชนิดงาน: คำสั่งจริงพร้อมผล (real command output), ผล repro ตอน fail และตอน pass แบบคำต่อคำสำหรับ bug, ตัวเลข/metrics ก่อนและหลังสำหรับ perf, หรือวิดีโอ/screenshot ที่เห็นทั้งตอนทำและผลลัพธ์หลังทำสำหรับงาน UI ถ้าหน้าจอใหญ่และมีหลายจุดเปลี่ยน ให้ตีกรอบพร้อมเลข `1..N` จากพิกัดจริงของ element และเปิดเช็กรูปไม่ให้ป้ายบังข้อความ ห้ามจำลองหรือใช้ภาพเก่า แล้ว บอกสิ่งที่ไม่ได้รัน และมี 1 บรรทัดเรื่อง reviewer CLI/vendor กับจำนวน MUST-FIX ที่เหลือ สิ่งใดที่ควรแนบหลักฐาน ให้แนบหลักฐานที่วาดกำกับไว้เพื่อให้ review ง่ายขึ้น ไม่จำกัดแค่งาน UI: ถ้ามี screen-draw ให้ใช้ screen-draw ถ้าไม่มีจะใช้เครื่องมือใดก็ได้

   review เกิดบน Draft หลังเปิด ถ้าเจอ MUST-FIX แก้บน branch เดิมแล้ว push เข้า Draft เดิม ถ้า stop ระหว่างทางและ merge ค้าง ให้ `git merge --abort` ก่อน ไม่ใช่ reset แล้ว commit งานที่ยังไม่ commit เป็น WIP บน work branch ห้ามลบหรือ reset จากนั้นส่ง report 5 บรรทัด โดยใส่ตัวขวางที่ `Blocked & out-of-brief:`

## ติดตั้ง

clone ครั้งเดียว แล้ว symlink `skills/jt` เข้าโฟลเดอร์ skills ของ harness ไม่ต้องมี plugin manifest

```bash
git clone https://github.com/thitinan147/jtek-skill.git ~/my-agent-skill/jtek-skill
```

| Harness | คำสั่ง |
| --- | --- |
| Claude Code | `mkdir -p ~/.claude/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.claude/skills/jt` |
| Cursor | `mkdir -p ~/.cursor/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.cursor/skills/jt` |
| Grok Build | `mkdir -p ~/.grok/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.grok/skills/jt` |
| Antigravity (`agy` CLI, App, IDE) | `mkdir -p ~/.gemini/config/skills && ln -sfn ~/my-agent-skill/jtek-skill/skills/jt ~/.gemini/config/skills/jt` |

- **ลิงก์เดียวพอสำหรับสาม harness:** ลิงก์เข้า `~/.claude/skills/jt` ครอบคลุม Claude Code, Cursor และ Grok Build เพราะ Cursor กับ Grok Build อ่าน `~/.claude/skills/` ด้วย Antigravity (`agy`) ต้องลิงก์เองที่ `~/.gemini/config/skills/jt`
- **ทางเลือกต่อโปรเจกต์:** symlink เข้า `.agents/skills/jt` (Cursor, Grok Build และ Antigravity อ่าน) หรือ `.claude/skills/jt` ในโปรเจกต์ แทน home directory
- **อัปเดต:** รัน `git -C ~/my-agent-skill/jtek-skill pull` symlink จะหยิบของใหม่เอง
- **ถอนการติดตั้ง:** ลบ symlink ที่สร้างไว้ (เช่น `rm ~/.claude/skills/jt ~/.gemini/config/skills/jt`) จะลบ `~/my-agent-skill/jtek-skill` ด้วยก็ได้

## วิธีใช้

พิมพ์ `/jt` ตามด้วย brief หรือส่ง brief งานโค้ดมาตรง ๆ แล้วให้ agent เลือก `jt` จาก description jt เขียน report ตามภาษาของ brief label 5 ตัวคงเป็นภาษาอังกฤษ คำสั่ง path และผลลัพธ์คงรูปเดิม

**ตัวอย่าง brief:**

```text
/jt Add a per-IP rate limit (5 requests/minute, return HTTP 429) to POST /login in acme-api.
Reuse the in-memory limiter helper in src/middleware/rateLimit.ts.
Work on branch feat/login-rate-limit.
```

**ตัวอย่าง report 5 บรรทัด:**

```text
- Goal: Limit POST /login to 5 requests/minute per IP and return HTTP 429 on excess requests.
- Did: src/routes/login.ts, tests/login.rateLimit.test.ts (commit 3a9f1c2 on feat/login-rate-limit). Deleted 1 narrating comment; kept none.
- Saw: `npm test` (42/42 pass), `npm run typecheck` (pass); sent 6 rapid curl calls with a max-length email payload to localhost:3000/login — calls 1-5 returned 401, call 6 returned 429 with Retry-After header.
- Not run: ~390px mobile & desktop width check (API-only endpoint); multi-instance load test (in-memory store runs single-process locally).
- Blocked & out-of-brief: None blocked. Noted: POST /register has no rate limit yet (left untouched). No open constraints.
```

`Did:` ใส่ไฟล์ + commit ถ้าเปลี่ยนค่าที่ test เดิมคาดไว้ให้บอกเหตุผล และใส่จำนวน comment ที่ลบกับ comment ที่เก็บไว้พร้อมเหตุผล `Blocked & out-of-brief:` ใส่สิ่งที่ขวาง สิ่งนอก brief และ constraint ที่ยังค้าง (พร้อมร่างหนึ่งบรรทัดว่าจะบังคับยังไง) กฎหรือบทเรียนใหม่ให้ชี้ที่ชัด: บังคับด้วยเครื่องได้ -> code/type/lint/test ใน repo (ไม่เขียน prose ซ้ำ); guardrail ops/นโยบายเฉพาะ repo ที่ encode ไม่ได้ -> `AGENTS.md` สั้น ๆ; workflow หรือ judgment ข้ามโปรเจกต์ -> จดให้ jt ที่ `Blocked & out-of-brief:` (ไม่แก้ jt ระหว่างงานโปรดักต์)

## สิ่งที่ jt ไม่ทำ

- **ไม่ทำ test หรือ check ให้อ่อนลง** เพื่อให้ผ่าน
- **ไม่เปลี่ยนค่าที่ test เดิมคาดไว้** โดยไม่บอกเหตุผลใน `Did:`
- **ไม่แตะ `.env`, secrets หรือข้อมูล/ระบบ production**
- **ไม่ merge เข้า `main`, ไม่ push ขึ้น `main`, ไม่ force-push**
- **ไม่เปิด PR/MR ที่ไม่ใช่ Draft, ไม่ mark Draft เป็น ready, ไม่ merge PR/MR** ไม่ push หรือเปิด PR/MR เมื่อ brief หรือกฎของ repo ห้าม และ **ไม่ deploy**
- **ไม่แก้นอก brief** สิ่งที่เจอนอก brief ให้จดไว้ ไม่ลงมือแก้
- **ไม่วางแผนเอง** ส่ง brief มา แผนทำไม่ได้จะ stop แผนที่รอคำตอบคนมาก่อน `/jt`
- **ไม่แก้ jt เองระหว่างทำงานโปรดักต์** จดใน `Blocked & out-of-brief:` แทน
- **ไม่ review แทนคน** การอ่าน diff ของตัวเองจับแค่พลาดที่เห็นชัด review จริงเกิดบน Draft

## โครง repo

```text
.
├── skills/jt/SKILL.md   # Agent Skill jt (62 บรรทัด)
├── README.md            # คู่มือนี้
└── LICENSE              # สัญญาอนุญาต MIT
```

## License

[MIT](LICENSE)
