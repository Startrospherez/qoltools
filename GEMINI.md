# โปรเจกต์: Study Tools Hub (`qoltools`)

> ศูนย์รวมเครื่องมือการเรียนเว็บ Static ของ **Chetphanu** (GitHub Pages: `https://startrospherez.github.io/qoltools/` / `star`)
> กฎกลางและสไตล์ส่วนตัวทั้งหมดอ้างอิงจาก `%USERPROFILE%\.gemini\config\GEMINI.md` (Repo `Me`)

---

## 1. กติกาแยกแชท Dev (Single-Tool Chat Scope) — สำคัญมาก
โปรเจกต์นี้รวมหลายเครื่องมือไว้ใน Repo เดียวเพื่อใช้ธีม (`hub_theme`) ปุ่ม `← Hub` และระบบ build ร่วมกัน เพื่อไม่ให้แชทปนกัน:

1. **ล็อกขอบเขตตามแชท:** หากผู้ใช้เปิดแชทโดยระบุเครื่องมือเดียว (เช่น *"แชทนี้ทำเฉพาะ ScratchPad"* หรือ *"แชทนี้ทำเฉพาะ MindMap"*) ให้ **แก้ไขเฉพาะไฟล์ของเครื่องมือนั้นเท่านั้น ห้ามข้ามไปแตะไฟล์ของเครื่องมืออื่น** เว้นแต่ผู้ใช้สั่งชัดเจน
2. **ถ้าไม่ชัดเจนให้ถามก่อน:** หากผู้ใช้สั่งแก้ฟีเจอร์โดยยังไม่ได้ระบุว่าเป็นเครื่องมือไหนในแชทนั้น ให้ถามยืนยันสั้นๆ ก่อนลงมือแก้
3. **Build ทุกครั้งหลังแก้ `decoded/` หรือ `content/`:**
   - **ห้ามแก้ไฟล์ใน `tools/*.html` โดยตรง** เพราะจะถูกเขียนทับเมื่อ build ใหม่
   - ให้แก้ต้นฉบับใน `decoded/<tool>.html` (หรือ `content/mindmap-info.html`) แล้วรัน **`node build-tools.js`** ทุกครั้ง เพื่อให้ `tools/*.html` อัปเดตตรงกันและคง `shared.js` + namespace `localStorage` (`sp_`, `mm_`, `ab_`, `rm_`) ไว้ครบถ้วน
4. **พจนานุกรมบาลี (`StarDict`) แยก Repo เต็มตัวแล้ว:** แอปหลักโฮสต์ตรงที่ Repo `Startrospherez/stardict` (`https://startrospherez.github.io/stardict/`) — ใน `qoltools` เหลือเพียงการ์ดลิงก์บน `index.html` (`assets/stardict-icon.png`) และหน้า redirect เล็กๆ ที่ `pali-dict/index.html` เผื่อลิงก์เก่า ไม่ต้องก๊อปไฟล์แอปมาวางที่นี่อีก
5. **คงระบบ Export/Import และความเข้ากันได้ของข้อมูลเดิม:** ห้ามเปลี่ยนชื่อคีย์ `localStorage` (`sp_workspace_backup`, `mm_workspace_backup`, `ab_workspace_backup`, `rm_workspace_backup`, `hub_theme`) โดยไม่มีแผน migrate ข้อมูลเดิม

---

## 2. แผนที่ไฟล์ของแต่ละเครื่องมือ (Tool Map)

| เครื่องมือ | ไฟล์ต้นฉบับ (แก้ที่นี่) | ไฟล์ผลลัพธ์ (Build อัตโนมัติ) | ไฟล์เกี่ยวข้องอื่นๆ |
| :--- | :--- | :--- | :--- |
| **ScratchPad** | `decoded/scratchpad.html` | `tools/scratchpad.html` | — |
| **MindMap** | `decoded/mindmap.html` | `tools/mindmap.html` | `content/mindmap-info.html`, `tests/mindmap-browser-harness.html`, `tests/mindmap-test-server.js`, `HANDOFF.md` |
| **ผังอภิธรรม** | `decoded/abhidhamma.html` | `tools/abhidhamma.html` | — |
| **Relationship Map** | `decoded/relationship-map.html` | `tools/relationship-map.html` | — |
| **หน้า Hub & ธีมกลาง** | `index.html`, `assets/hub.css`, `assets/shared.js` | *(ใช้ตรง)* | `assets/dhamma-ai-icon.png`, `assets/stardict-icon.png`, `assets/proswitch-studio-icon.png` |
| **พจนานุกรมบาลี (StarDict)** | *(โฮสต์เองที่ Repo `stardict`)* | *(การ์ดลิงก์บน Hub)* | `pali-dict/index.html` (หน้า redirect ไปเว็บใหม่) |

---

## 3. หมายเหตุ Branch และประวัติงาน
- **`main`:** เวอร์ชันใช้งานจริง (MindMap V4.02 + ปุ่มลิงก์แอปครบทั้ง 9 การ์ดบนหน้า Hub)
- **`archive/mindmap-ipad-experiment`:** เก็บเอกสารออกแบบและโค้ดทดลอง MindMap V4.03–V4.04 (iPad touch / Apple Pencil / Freeform gestures) แยกไว้บน GitHub เผื่ออนาคต — **ห้ามลบหรือ merge ทับ `main` โดยไม่ได้รับคำสั่ง**
