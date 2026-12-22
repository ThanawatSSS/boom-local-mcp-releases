# Boom Local MCP — แผนงาน (Roadmap)

อัปเดต 2026-12-23 · รุ่นล่าสุดที่ปล่อยแล้ว: 0.8.0 (r91, 0.8.0-7) · [English below](#english)

แผนนี้บอกลำดับงาน ไม่ใช่วันที่ แต่ละเรื่องจะออกแบบให้เสร็จก่อนเขียนโค้ด และไม่มีเรื่องไหนลดความปลอดภัยของ Boom: การอนุมัติ การบันทึกทุกคำสั่ง และการตัดสินใจสุดท้ายของคุณยังอยู่ใน Boom เสมอ

## ปล่อยแล้วใน r35: วิธีทำงานของช่าง (Know-how) สำหรับงาน 3D

ให้ AI ทุกตัวทำงานแบบช่างฝีมือเหมือนกัน งานจึงออกมาเป็นของที่ใช้จริงได้ ไม่ใช่แค่กล่องต่อกัน:
- ความรู้สร้างจากมาตรฐานอาชีพที่หน่วยงานรับรองแล้ว (TPQI ของไทย และ ESCO ของยุโรป) แยกตามประเภทงาน ได้แก่ การมองแบบเปอร์สเปกทีฟและการคิดเป็นสามมิติ, การสร้างโมเดล 3 มิติ, ตัวละคร (สำหรับเกมและแอนิเมชัน), สถาปัตยกรรม, งานก่อสร้าง และการออกแบบผลิตภัณฑ์
- วิธีทำในแต่ละโปรแกรมแยกจากความรู้: Blender (ตัวละคร งานออร์แกนิก สิ่งของ) และ SketchUp (บ้าน อาคาร เฟอร์นิเจอร์)
- ก่อนเริ่ม AI ถามว่าต้องการละเอียดระดับไหน: Mock-up, ละเอียด หรือละเอียดพิเศษที่ถอดเป็นชิ้นไปทำจริงได้ (ตัดไม้ตามขนาด เจาะร่องตามโมเดล หรือพิมพ์ 3D แยกชิ้นแล้วประกอบ)
- โมเดลรู้ว่าแต่ละชิ้นต่อกันอย่างไรและเพราะอะไร (เดือย ร่อง สลัก น็อต สกรู ข้อต่อสำหรับงานพิมพ์)
- ทุกโมเดลถูกตรวจครบทุกด้าน (บน ล่าง ซ้าย ขวา หน้า หลัง Iso และระดับสายตา) มีจุดย้อนกลับทุกขั้น และมีบันทึกส่งต่อให้คุณหรือ AI ตัวอื่นทำต่อได้

ทดลองแล้ว: เก้าอี้ตัวเดียวกันทำสองแบบ แบบที่ใช้ Know-how ได้งานที่ใช้จริงได้ ส่วนแบบที่ไม่ใช้ได้แค่ Mock-up และรุ่นละเอียดพิเศษ ข้อต่อทุกจุดเข้ากันพอดี ไม่มีชิ้นไหนทับกัน ถอดเข้าออกได้ครบทุกขั้น

ดูวิธีใช้ในคู่มือ หัวข้อ 7

## ปล่อยแล้วใน 0.8.0: Boom เปิดเองหลังรีสตาร์ท และ Computer Use แบบ Rust (ทดลอง)

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.8.0"

## ปล่อยแล้วใน 0.7.17: ใช้หน้าจอร่วมกับ Boom แบบนับถอยหลังและหลีกทางให้คุณ

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.17"

รวมถึง: หยุดด้วย Esc ค้างหรือปุ่มหยุด, ปุ่มหยุดและทำต่อกดได้จาก Boom Control เท่านั้น และเบราว์เซอร์ของ Boom แบบ Rust (ทดลอง)

## ปล่อยแล้วใน 0.7.16: AI ไม่ต้องดูใหม่เมื่อหน้าเปลี่ยน เครื่องมือนักพัฒนาในเบราว์เซอร์ และการ์ดงานบอกงานจริง

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.16"

รวมถึง: AI ไม่ต้องดูใหม่เมื่อหน้าเว็บหรือหน้าต่างเปลี่ยน, เครื่องมือนักพัฒนาในเบราว์เซอร์ของ Boom (`browser_devtools`), การ์ดงานบอกงานจริงและการตรวจ, การอนุมัติเห็นตรงกันทุกที่ และสาเหตุที่ชัดขึ้นเมื่อคำสั่งหรือการลบไม่สำเร็จ

## ปล่อยแล้วใน 0.7.15: Boom Control บอกตามจริงตอนเครื่องทำงานหนัก และเริ่มใหม่ที่ถูกปฏิเสธไม่ทำให้อะไรหยุด

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.15"

## ปล่อยแล้วใน 0.7.14: AI เห็นสาเหตุที่คำสั่งล้ม งาน MCP นาน ๆ ไม่ถูกตัด และประวัติการอนุมัติรวมที่เดียว

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.14"

## ปล่อยแล้วใน 0.7.13: ย้ายโปรแกรมและข้อมูลได้จาก Boom Control และ Boom ไม่ล็อกค้าง

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.13"

## ปล่อยแล้วใน 0.7.12: การ์ดงานแบบใหม่ และไม่ขึ้น "อัปเดตไม่สำเร็จ" ผิด ๆ

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.12"

## ปล่อยแล้วใน 0.7.11: เปิด Boom Control ได้อีกครั้งหลังอัปเดต

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.11"

## ปล่อยแล้วใน 0.7.10: อัปเดตไม่ค้างเพราะ MCPs Hub

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.10"

## ปล่อยแล้วใน 0.7.9: ตัวเปิด Boom และตัวติดตั้งเป็น Rust, ใช้ได้โดยไม่ต้องมี Tunnel, เลือกที่ติดตั้งได้

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.9"

## ปล่อยแล้วใน 0.7.8: MCPs Hub เป็น Rust และหน้า MCP แสดงการอัปเดตถูกต้อง

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.8"

## ปล่อยแล้วใน 0.7.7: ใช้กับ Gemini และ Antigravity ได้ดีขึ้น และ Boom Control ใหม่

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.7"

## ปล่อยแล้วใน 0.7.6: AI ทำงานในเบราว์เซอร์ของคุณเองแบบเบื้องหลัง

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.6"

## ปล่อยแล้วใน 0.7.5: งานหน้าจอเบื้องหลังไม่ดึงแอปขึ้นหน้าและไม่แย่งคีย์บอร์ด

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.5"

## ปล่อยแล้วใน 0.7.4: Automation ถามน้อยลง, ใช้หน้าจอเบื้องหลังโดยไม่แย่งเมาส์, เบราว์เซอร์ใช้ได้ทุกเว็บ และ MXC 1.2.0

ดูรายละเอียดใน [README_TH.md](README_TH.md) หัวข้อ "มีอะไรใหม่ใน 0.7.4"

## ปล่อยแล้วใน 0.7.3: Boom ไม่กินหน่วยความจำเพิ่ม และประวัติการอนุมัติบอกแอปที่ขอ

- **Boom ไม่โตในหน่วยความจำจนค้างอีกแล้ว:** ใช้งานยาว ๆ แล้ว Boom จะค่อย ๆ กินหน่วยความจำจนช้าและค้าง 0.7.3 หยุดการโตนั้น (ชนิดข้อมูลของ ctypes ถูกสร้างครั้งเดียว และแคชถูกจำกัดขนาด)
- **ประวัติการอนุมัติและหน้ากิจกรรมบอกแอปที่ขอ:** รายการอนุมัติและหน้ากิจกรรมบอกชื่อแอป (ChatGPT, Codex, Claude หรือแอปที่เชื่อมต่อ) แทนที่จะขึ้นว่า "ChatGPT" ทุกคำขอ
- **Boom Control หน้าตาเดิม แต่สร้างใหม่:** หน้าเดิมที่คุณรู้จักถูกสร้างใหม่ด้วย TypeScript + Vite ให้ดูแลต่อได้ง่ายขึ้น
- **เส้นทางอัปเดต 0.5 ถูกถอดออก:** Boom ใช้เฉพาะเส้นทางติดตั้งแบบ native ใหม่ ไม่มีทางเลือกเก่าให้สับสน
- **ชุดทดสอบไม่แตะข้อมูลจริงของคุณแล้ว:** เทสต์ของ Boom ทำงานในโฟลเดอร์ข้อมูลชั่วคราว ไม่แตะข้อมูล Boom ของคุณ
- **สำหรับนักพัฒนา:** รุ่นนี้รวมงานรื้อโครงสร้างภายใน A1-A13 และ N1-N17: แยกโมดูลตามหน้าที่, ที่เก็บข้อมูลเดียว, เทสต์เลเยอร์และ facts, ไม่มี import cycle ระดับบนสุด, เอกสารการออกแบบ approvals และ actor identity
- **หลังอัปเดต กด Refresh ที่ Connector ของ Boom ใน ChatGPT หนึ่งครั้ง** (เครื่องมือเปลี่ยน)

## ปล่อยแล้วใน 0.7.2 (r65, 0.7.2-1): การ์ดงานแบบใหม่ ทำต่อในของที่เปิดอยู่ และ Dev Server ไม่ซ้อนกัน

- **หนึ่งเป้าหมาย หนึ่งการ์ด:** ตั้งแผนทีหลังก็ยังเป็นใบเดิม ส่งงานต่อไปอีกแชทหรืออีกแอปด้วยรหัสงานก็ยังเป็นใบเดิม เงียบนานแค่ไหนการ์ดก็ไม่ขึ้นว่า "เสร็จ" แค่ "พักไว้" และทำต่อได้เสมอ
- **การ์ดบอก 5 อย่างก่อน:** เป้าหมาย สถานะคำเดียว ผลล่าสุด สิ่งที่ยังไม่ได้ตรวจ และขั้นถัดไป รายละเอียดอื่นพับไว้ใต้ "รายละเอียด"
- **"เสร็จ" ต้องมีคนตรวจ:** AI บอกว่าเสร็จแต่ยังมีข้อที่ยังไม่ได้ตรวจ การ์ดขึ้น "รอตรวจ" กด "ยอมรับว่าเสร็จ" หรือ "ยอมรับทั้งหมด" ใน Boom Control ได้ งานที่ไม่มีข้อตรวจขึ้น "เสร็จ (AI แจ้ง)" ไม่ต้องกดอะไร
- **บอกผู้ทำตามจริง:** แอปที่ Boom ยืนยันไม่ได้ขึ้น "ไม่ทราบแอป" ไม่เดาว่าเป็น ChatGPT ต่อ Codex เป็นแอปในเครื่องได้จากหน้า "แอป AI"
- **ทำต่อในของที่เปิดอยู่:** แอป หน้าต่าง แท็บ ไฟล์ Excel Word SketchUp Blender และ Dev Server ถ้าเปิดอยู่แล้ว Boom ใช้ตัวเดิมเป็นค่าเริ่มต้น และบอก AI ว่ามีตัวอื่นที่อาจเป็นอีกไหม สั่งเปิดใหม่ได้เสมอ ไฟล์เดิมจะไม่ถูกเปิดซ้ำเฉพาะเมื่อยืนยันได้ว่าเป็นไฟล์เดียวกันจริง และแท็บในเบราว์เซอร์ของคุณใช้ซ้ำเฉพาะหน้าเดียวกันจริง
- **Dev Server:** เปิดอยู่แล้วใช้ตัวเดิม สั่งเปิดพร้อมกันได้ตัวเดียว หยุดแล้วหยุดทั้งชุดและตรวจก่อนบอกว่าหยุด แก้ package.json หรือ .env แล้ว Boom บอกให้รีสตาร์ตตัวเดิมแทนการเปิดตัวที่สอง Boom รีสตาร์ตแล้ว Dev Server หยุดตาม Boom จำไว้และบอกตรง ๆ
- **Boom Control หน้า "งาน" ใหม่:** ต้องดู / กำลังทำ / พักไว้ / จบแล้ว, "งานนี้กำลังใช้อะไร", "คัดลอกข้อความทำต่อ", ปิดงานกับหยุดโปรแกรมแยกกัน และวัดผลรวมงานย่อยที่งานแม่
- ก่อนปรับฐานข้อมูลงานครั้งแรก Boom สำรอง `tasks.sqlite3` ไว้เป็น `tasks.sqlite3.pre-0.7.2.bak`
- **หลังอัปเดต ให้กด Refresh ที่ Connector ของ Boom ใน ChatGPT หนึ่งครั้ง**

## ปล่อยแล้วใน 0.7 (r64, 0.7.0-1): วัดผลงานจริง, AI เห็นเครื่องมือน้อยลง, Boom เห็นจอเป็นข้อความ และดูจอ AI ได้

- **วัดผลจากงานจริง:** ทุกงาน Boom นับเองว่า AI ใช้กี่รอบ เวลาไปอยู่ที่ AI คิด / Boom ทำ / รอคุณ เท่าไร และเรียกคำสั่งซ้ำกี่ครั้ง ไม่ต้องให้ AI รายงาน
- **"คุ้มไหม?" ใน Boom Control:** ให้คะแนนแต่ละงานได้ บอกได้ว่าถ้าทำเองใช้กี่นาที และงานถูกหรือต้องแก้ หน้า "วัดผล" เทียบสัปดาห์นี้กับสัปดาห์ก่อน แยกตามแอป AI ให้คะแนนได้เฉพาะคุณ
- **AI เห็นเครื่องมือน้อยลง เร็วขึ้น:** ChatGPT, Codex และแอปอื่นที่ไม่ใช่ Claude เห็นเครื่องมือหลัก 48 ตัวที่ใช้กันจริง (ประหยัดราว 24,000 token ต่อแชท) เครื่องมือที่เหลือ AI ค้นด้วย `tool_find` แล้วสั่งด้วย `tool_use` ผ่านการอนุมัติเหมือนเรียกตรง Claude ยังเห็นครบ ตั้งกลับเป็นทุกเครื่องมือได้ในหน้า "แอป AI" **หลังอัปเดต ให้กด Refresh ที่ Connector ของ Boom ใน ChatGPT หนึ่งครั้ง**
- **Boom เห็นจอเป็นข้อความ:** `cu_view` บอกเฉพาะสิ่งที่เปลี่ยนจากครั้งก่อน พร้อมหน้าต่างหรือ dialog ที่เพิ่งเปิดหรือปิด และ `cu_steps` ตรวจแต่ละขั้นเองว่าจอเป็นอย่างที่คาดไหม หยุดเองเมื่อไม่ใช่ โดยไม่ต้องถาม AI ทุกขั้น
- **ดูจอ AI (Live View):** เห็นหน้าต่างที่ AI ทำงานอยู่ พร้อมกรอบปุ่มที่ AI อ่านและจุดที่ทำล่าสุด เปิดเฉพาะตอนมีงานหรือกด "ดูตอนนี้" ปิดได้ ภาพอยู่ในเครื่องนี้เท่านั้น ไม่ส่งให้ AI
- **ปิดดำหน้าต่างรหัสผ่านและการเงิน:** ตัวจัดการรหัสผ่าน ธนาคาร หน้าชำระเงินและกรอกบัตร ถูกปิดดำทั้งในดูจอ AI และภาพที่ส่งให้ AI และ AI ดูหรือควบคุมหน้าต่างเหล่านั้นไม่ได้ เพิ่มรายการเองได้ในหน้า "ตั้งค่า"
- **การ์ดอนุมัติตอบทันที:** กด Enter หรือ Esc แล้วการ์ดขึ้น "อนุมัติแล้ว" หรือ "ไม่อนุมัติ" ทันที การ์ดสีแดงบอกให้กด Enter ค้างและมีแถบเต็มเมื่อครบ และทุกการ์ดบอกปุ่มที่ใช้ได้

## ปล่อยแล้วใน r63 (0.6.0-4): การ์ดงานอัปเดตตัวเอง, แก้ Word หลายไฟล์ในครั้งเดียว และวัดว่าช้าตรงไหน

- **การ์ดงานอัปเดตตัวเอง:** AI ไม่ต้องรายงานความคืบหน้าอีก (เดิมกินไปราว 18% ของการเรียกเครื่องมือทั้งหมด) Boom เปิดการ์ดให้เองเมื่อ AI เริ่มทำงาน และขยับขั้น สำรวจ → ลงมือ → ตรวจ → ส่งมอบ จากเครื่องมือที่ AI ใช้ การ์ดและ Boom Control บอกสิ่งที่ทำล่าสุด เวลาที่ใช้ และกำลังรอใคร (รอคุณอนุมัติ / Boom กำลังทำ / AI กำลังคิด) ไม่มีงานต่อ 30 นาทีขึ้นว่าพัก และปิดเองหลัง 3 ชั่วโมง งานที่ต้องใส่ requirement หรือแผนหลายขั้น AI ยังเปิดการ์ดเองได้เหมือนเดิม
- **แก้ Word หลายไฟล์ในครั้งเดียว (`word_batch_edit`):** แก้หลายจุดในหลายไฟล์ด้วยการเรียกครั้งเดียว เปิด Word ครั้งเดียว สำรองไฟล์เดิมไว้ก่อน ตรวจผลหลังบันทึก และรายงานทีละไฟล์ทีละจุด ลองดูก่อนได้โดยไม่แก้จริง (เร็วกว่าแก้ทีละจุดราว 5 เท่า)
- **วัดว่าช้าตรงไหน:** Boom จับเวลาทุกการเรียกเครื่องมือ และเมื่อ Boom ค้างจะบันทึกว่าแต่ละส่วนกำลังทำอะไรอยู่ เป็นข้อมูลสำหรับทำให้ Boom เร็วขึ้นในรุ่นต่อไป

## ปล่อยแล้วใน r62 (0.6.0-3): Boom Control ตอบสนองทันที, Know-how ตามสายงาน และอัปเดตไม่ติดเพราะ MCP

- **Boom Control:** กดแล้วเห็นทันทีว่ากำลังทำ (ปุ่มหมุน แถบด้านบน) หน้าที่เปิดอยู่อัปเดตเองโดยไม่ต้องสลับหน้า การอัปเดต Boom มีแถบความคืบหน้าและขั้นตอน เมนูแบ่งเป็นกลุ่มชัดเจน ส่วนรองพับเก็บไว้
- **Know-how:** บังคับอ่านส่งเฉพาะงานสายนั้น และไม่เกินขนาดที่แชทรับได้ หลักที่ใช้กับทุกงานเหลือ 2 หัวข้อ (เข้าใจงาน และทำงานอย่างมีหลักการ รวมถึงการเลือกเครื่องมือและวิธีแบบมืออาชีพ) คลังเหลือ 19 หัวข้อ หัวข้อที่รวมหรือเอาออกเก็บสำรองไว้ครบ
- **อัปเดตและย้อนรุ่น:** ไฟล์ของ Boom ที่ถูกแก้ระหว่างอัปเดต MCP ของแอป ไม่ทำให้อัปเดตหยุดอีก (เก็บสำรองไฟล์เดิมไว้ และยังตรวจลายเซ็นทุกไฟล์) ย้อนกลับรุ่นได้แม้รุ่นนั้นเคยซ่อมไฟล์ และ MCP ที่เพิ่มไว้ยังอยู่ครบหลังอัปเดตหรือย้อนรุ่น
- **เส้นสีเหลืองรอบจอ:** ไม่ได้มาจาก Boom แต่มาจาก Computer Use ของแอป Codex ที่ยังจับภาพหน้าจออยู่ ปิดแอป Codex แล้วเส้นจะหายไป

## ปล่อยแล้วใน r61 (0.6.0-2): รองรับปลั๊กอิน SketchUp 0.4.0+ อัตโนมัติ และซ่อมไฟล์ที่ถูกแก้ไขก่อนอัปเดตได้

- **SketchUp 0.4.0+ ใช้งานได้เลยโดยไม่ต้องแก้ไฟล์เอง:** Boom อ่านเลขรุ่นจากปลั๊กอิน SketchUp ที่ติดตั้งอยู่ในเครื่องโดยตรง และยังต่อกับปลั๊กอินรุ่น `0.3.1` เดิมได้อัตโนมัติ
- **อัปเดตไม่ติดค้างเมื่อไฟล์ในโฟลเดอร์ติดตั้งเคยถูกแก้:** ถ้าตรวจพบไฟล์ในโปรแกรมที่ติดตั้งไม่ตรงกับรายการเดิม Boom จะบอกชื่อไฟล์ที่เปลี่ยน สำรองไฟล์นั้นเก็บไว้ และให้คุณกดยืนยันซ่อมแล้วอัปเดตต่อได้ทันที โดยยังตรวจลายเซ็นและไฟล์ของชุดอัปเดตครบทุกไฟล์เหมือนเดิม

## ปล่อยแล้วใน r60 (0.6.0-1): ตรวจงานเทียบกับแบบ และตอบการ์ดอนุมัติด้วยคีย์บอร์ด

- **Enter อนุมัติ, Esc ปฏิเสธ:** ใช้ได้บนแถบตอน Boom ใช้หน้าจอ ใน Boom Control และหน้าอนุมัติบนเครื่อง ปุ่มที่ AI กดเองไม่นับ การ์ดสีแดงต้องกด Enter ค้าง การ์ดในหน้าแชท ChatGPT ยังใช้การแตะหรือคลิกเหมือนเดิม
- **`web_inspect` เทียบกับแบบได้:** รูป แบบที่มีหน้าตัด หรือไฟล์ `.glb` จากกล้องเดียวกัน พร้อมภาพจุดที่ฟอร์มต่างและภาพตัด
- **ตรวจช่องโหว่และรอยต่อ:** มองรอบคันว่าเห็นโครงด้านในผ่านช่องไหม (`web_inspect` และ `blender_inspect`) และพิสูจน์รอยต่อแต่ละชนิดบนหน้าเว็บ
- **Must-read ตามประเภทงาน:** ข้อที่เป็นหลักการใช้กับทุกงาน ข้ออื่นส่งเฉพาะงานประเภทนั้น
- **Know-how:** AI แยกได้ว่าอะไรต้องหาเองกับอะไรต้องถาม หาแบบเองเมื่อไม่ได้ให้มา มีหัวข้อใหม่ "การทำงานอย่างมีหลักการ" และเลิกกฎเก่าที่ทำให้มุมกลมไปหมด

ยังไม่มี: หามุมกล้องจากรูปเดียวโดยอัตโนมัติ

## ปล่อยแล้วใน r59 (0.5.5-11): คำอธิบายใหม่ทั้งหมด, Code mode ใช้ได้จริง และอัปเดตไม่ล้มกลางทาง

r59 รวมทุกอย่างของ r58 ซึ่งไม่ได้เผยแพร่แยก

- **ข้อความที่ AI อ่านจาก Boom เขียนใหม่ทั้งหมด:** ส่วนสำคัญของคำแนะนำอยู่ใน 512 ตัวอักษรแรก คำอธิบายเครื่องมือ 150 ตัวเขียนใหม่ และ Boom note แนะนำ know-how ของแอปที่ใช้อยู่ได้จริง
- **Code mode ใช้ได้บน Boom ที่ติดตั้ง:** run_code รันบน Python ที่มากับ Boom ใน sandbox ไม่ต้องมี python.exe ในเครื่อง
- **อัปเดตไม่ล้มกลางทาง:** ถ้าตัวทำงานของ Boom ปิดตัวช้า ตัวติดตั้งรอต่อได้อีกถึง 60 วินาทีแล้วอัปเดตต่อเอง ไม่ต้องรันใหม่ และไม่บังคับปิดอะไร
- **ความปลอดภัย:** แอปที่เชื่อมผ่านตัวเชื่อมในเครื่องใช้ชื่อตามการเชื่อมต่อจริงของมันเสมอ

ควรรีเฟรชปลั๊กอินใน ChatGPT และ Codex และเปิด Claude Desktop ใหม่

## ปล่อยแล้วใน r57 (0.5.5-9): AI ใช้ความสามารถของ Boom เองโดยไม่ต้องสั่ง

- **Boom note:** คำตอบแรกของ Boom ในแต่ละแชทมี Skill ที่บังคับอ่าน, Know-how ที่ตรงกับงาน และบอกให้เปิดการ์ดงานสำหรับงานหลายขั้นตอน ไม่มีอะไรรอหรือถูกบล็อก
- **SketchUp ผ่าน Boom ใช้ได้อีกครั้ง** (r56 ขาด win32ui) และ Code mode บอกเหตุผลทันทีแทนการล้มเงียบ
- **ตัวเชื่อมของแอปที่ถูกปฏิเสธ** รอ 30 วินาทีระหว่างลองใหม่และบอกแอปว่าทำไม

ควรรีเฟรชปลั๊กอินใน ChatGPT และ Codex และเปิด Claude Desktop ใหม่

## ปล่อยแล้วใน r56 (0.5.5-8): ทุก MCP เท่ากันหมด รวม SketchUp

- **SketchUp ไม่ได้ฝังอยู่ใน Boom แล้ว:** MCP ของ SketchUp มากับ Boom เป็นรายการตั้งต้น ปิด ลบ เปลี่ยน หรือเพิ่มกลับได้เหมือน MCP ตัวอื่น (แนวเดียวกับ DeepSeek Harness)
- **อัปเดตไม่ล้มเพราะแอป AI เปิดค้าง:** ตัวติดตั้งย้ายตัวเชื่อมที่แอปเปิดค้างไว้ออกข้าง แล้ววางตัวใหม่แทน

## ปล่อยแล้วใน r55 (0.5.5-7): Boom ไม่ตายง่าย ใช้ได้แม้ไม่มี ChatGPT, หน้า Skill และตรวจอัปเดต MCP

- **Boom อยู่รอดดีขึ้น:** ไม่ตายเมื่อตรวจสุขภาพสะดุด ใช้ได้แม้ tunnel หลุดหรือไม่ได้ต่อ ChatGPT แอปที่ต่อไว้ต่อกลับเองเมื่อ Boom เริ่มใหม่ และหาไฟล์ตั้งค่าของ Claude Desktop รุ่นใหม่เจอ
- **หน้า Skill:** เปิด/ปิด บังคับอ่าน ("เข้าใจงานก่อนลงมือ" อยู่บนสุด) AI เพิ่มหรือแก้ Skill ได้เอง (knowhow_write) และมีปุ่มสำรอง ส่งออก นำเข้า
- **MCP ของแอป:** แสดงรุ่น ตรวจอัปเดต (npm, PyPI, git, GitHub release) และแจ้งเตือน AI รายงานรุ่นได้ (mcp_update_done) แยกส่วนที่ต้องอัปเดตออกจากประวัติ

ควรรีเฟรชปลั๊กอินใน ChatGPT, Codex และ Claude: มีเครื่องมือใหม่ knowhow_write และ mcp_update_done

## ปล่อยแล้วใน r54 (0.5.5-6): เข้าใจงานก่อนลงมือ และขึ้นรูปจากภาพต้นแบบ

- **เข้าใจงาน (ทุกงาน):** know-how ใหม่ให้ AI ตั้งคำถามและศึกษางานก่อนลงมือ: ถูกขออะไร ของคืออะไร มีชิ้นอะไรทำหน้าที่อะไร อะไรยึดอะไร รายละเอียดไหนต้องถูก อะไรซ้ำ อะไรต่าง
- **reference_hull:** ขึ้นรูปทรงจากภาพต้นแบบหลายมุม และหามุมกล้องให้เอง
- **reference_match ตรวจมุมแหลม** และให้คะแนนแยกตามบริเวณ
- **ชุดคำสั่ง bpy:** loft เก็บมุม, extract_faces ทำขอบและลายจากหน้าของทรงหลัก, pivot ให้ชิ้นที่ขยับได้หมุนบนแกนจริง, mirror เฉพาะชิ้นที่สมมาตร
- **know-how เกราะ** อ่านเกราะได้หลายแบบ และเพิ่มแกนหมุน visor

ควรรีเฟรชปลั๊กอินใน ChatGPT, Codex และ Claude: มีเครื่องมือใหม่ reference_hull

## ปล่อยแล้วใน r53 (0.5.5-5, รวม r52): โมเดล 3D ที่ชิ้นส่วนสมเหตุสมผล และ know-how ไม่บังคับ

- **know-how เป็นตัวเลือก (r52):** AI ใช้วิธีของตัวเองก่อน หยิบ know-how เฉพาะที่ช่วยได้ ไม่มีขั้นตอนไหนรอ "ถามก่อน" และเทียบภาพต้นแบบด้วยการซ้อนเส้นรอบรูปจากมุมกล้องของภาพ
- **blender_inspect ตรวจการสัมผัส:** ชิ้นที่ลอย ทะลุกัน ซ่อนอยู่ข้างใน และหมุดที่ไม่ได้ยึดสองชิ้น งาน Blender จบได้เมื่อ Boom ตรวจไฟล์สุดท้ายแล้วไม่พบปัญหา
- **reference_match:** เทียบโมเดลกับภาพต้นแบบจากมุมกล้องของภาพ ให้คะแนนเส้นรอบรูป แพทเทิร์นมืด/สว่าง และเส้นขอบแยกกัน
- **ประกอบชิ้นส่วนจริง:** ชุดคำสั่ง bpy seat, rivet_join, joint, body_proxy, drape (จำลองผ้า) และ know-how ใหม่เรื่องเกราะและของสวมใส่

ควรรีเฟรชปลั๊กอินใน ChatGPT, Codex และ Claude: มีเครื่องมือใหม่ reference_match

## ปล่อยแล้วใน r51 (0.5.5-3): Boom ไม่ตายหลังใช้งาน และ AI ทำงานกับไฟล์และงานยาวได้ดีขึ้น

- **แก้ Boom ตายหลังใช้งาน** ตอนว่าง Boom หยุดตอบสัญญาณสุขภาพ ตัวคุมจึงหยุดมันเพื่อเริ่มใหม่ แต่ Boom ปิดตัวช้ากว่าเวลาที่รอ จึงค้างสถานะ FAILED จนต้องกด Stop เอง ตอนนี้ตัวคุมยืนยันเองเมื่อ Boom ปิดเสร็จ แล้วเริ่มใหม่ให้อัตโนมัติ (ไม่ฆ่าโปรแกรมกลางคัน) งานตัดผลลัพธ์ใหญ่ย้ายออกจากเส้นทางหลักของ Boom และถ้าค้างอีก Boom จะบันทึกว่าค้างที่โค้ดตรงไหน
- **อ่านก่อนแก้:** AI เขียนทับไฟล์ที่มีอยู่ได้ต่อเมื่ออ่านไฟล์นั้นในแชทนี้แล้ว และไฟล์ไม่ถูกแก้หลังจากนั้น งานที่คุณแก้เองจึงไม่ถูกทับโดยไม่รู้ตัว
- **อะไรเปลี่ยนบ้าง:** ทุกงานมีรายการไฟล์ที่ Boom แก้ พร้อมจำนวนบรรทัดที่เพิ่มและลบ การ์ดงานแสดง เช่น "(+12 −3)" และใน Boom Control > งาน ดู diff ได้
- **งานยาวเกิน 90 วินาทีทำจนจบ:** ตรวจโมเดล build ทดสอบ หรือเรนเดอร์ ทำต่อเบื้องหลังได้ถึง 10 นาที job_kill หยุดได้ทันที รวมถึงการเรียกแอปผ่าน MCP
- **เทอร์มินัลที่จำสถานะ (ต้องติดตั้ง Code mode):** PowerShell ที่จำโฟลเดอร์และตัวแปรระหว่างคำสั่ง ทำงานในกล่องแยก MXC เขียนได้เฉพาะโฟลเดอร์งาน ไม่มีอินเทอร์เน็ต และปิดเองเมื่อว่าง 15 นาทีหรือก่อน Boom อัปเดต
- **ค้นงานเก่าข้ามแชทและแอป:** earlier_work หางานจาก ChatGPT, Codex หรือ Claude ด้วยคำหรือโฟลเดอร์ บอกว่าหยุดที่ขั้นไหนและแก้ไฟล์อะไรไป
- **mcp_tools ของแอปที่มีเครื่องมือเยอะ** ส่งชื่อและคำอธิบายสั้น ขอรายละเอียดทีละตัวได้

ควรรีเฟรชปลั๊กอินใน ChatGPT และ Codex: มีเครื่องมือใหม่ task_changes, terminal_run, terminal_close, earlier_work

## ปล่อยแล้วใน r50 (0.5.5-2): AI ใช้ Boom ได้เต็มความสามารถขึ้นใน ChatGPT, Codex และ Claude

- **ChatGPT อ่านผลลัพธ์ครั้งเดียว ไม่ซ้ำสองรอบ** ChatGPT อ่านทั้ง content และ structuredContent ผลของการดูหน้าจอจึงถูกอ่านซ้ำ ประมาณ 15,000 ตัวอักษรต่อครั้ง ตอนนี้ส่งชุดเดียว งานหน้าจอยาว ๆ เร็วขึ้น และคำตอบโหลดขึ้นง่ายขึ้น
- **คำแนะนำของ Boom อ่านได้ครบใน Claude Code** Claude Code ตัดคำแนะนำของเซิร์ฟเวอร์ที่ 2,048 ตัวอักษร ของเดิมยาว 3,006 กฎใหม่ (โหมดการอนุมัติ งานเบื้องหลัง run_code) จึงหายไป ตอนนี้เหลือ 1,857 ตัวอักษร และเรื่องสำคัญอยู่ช่วงต้นตามคำแนะนำของ OpenAI
- **ผลลัพธ์ใหญ่ไม่ถูก Codex ตัดทิ้ง** Codex ตัดผลลัพธ์ที่เกินประมาณ 10,000 token โดยอ่านส่วนที่เหลือไม่ได้ Boom จึงนับเป็น token (ข้อความภาษาไทยใช้ token มากกว่า) และบอก result_id ไว้บรรทัดแรก ให้ AI อ่านส่วนที่เหลือได้เสมอ
- **คำอธิบายเครื่องมือตรงกับโหมดการอนุมัติ** เดิมบอก AI ว่ากดส่งหรือยืนยันไม่ได้ ต้องขออนุมัติทุกครั้ง ตอนนี้บอกว่าโหมด Automation ทำได้เลย และขออนุมัติเมื่อเห็นว่าเสี่ยง
- **รายการเครื่องมือสั้นและชัดขึ้น** ซ่อนเครื่องมือรุ่นเก่า 9 ตัวที่ Computer Use ทำแทนได้ครบ (input_*, accessibility_tree, accessibility_set_text, window_list, window_activate)
- **ไฟล์ทดสอบ 3 งานสำหรับเทียบ ChatGPT, Codex และ Claude** อยู่ใน docs/testing/AI_TEST_PROMPTS.md

## ปล่อยแล้วใน r49 (0.5.5-1): AI ทำงานได้เองมากขึ้น ไม่ต้องกดยืนยันซ้ำ ๆ และทำงานเบื้องหลังได้จริง

- **โหมดการอนุมัติ: Automation หรือ Strict** (ตั้งค่า > โหมดการอนุมัติ) ค่าเริ่มต้นเป็น Automation ให้ AI ตัดสินใจเองและทำได้ทันที ไม่ต้องกดยืนยันซ้ำ ๆ ถ้า AI เห็นว่าขั้นไหนเสี่ยง (ย้อนกลับไม่ได้ มีค่าใช้จ่าย หรือส่งถึงคนอื่น) จะขออนุมัติคุณเอง การลบไฟล์ยังขออนุมัติเสมอ ทุกอย่างที่ทำยังบันทึกไว้ในประวัติ ถ้าต้องการให้รอคุณทุกครั้ง เลือก Strict
- **ปุ่มอนุมัติเป็นสีเขียว** ทั้งบนแถบ overlay และใน Boom Control
- **AI เห็นหน้าต่างที่มันทำงานอยู่ ไม่ใช่หน้าจอของคุณ** เดิมถ้าหน้าต่างที่ AI ใช้ถูกหน้าต่างของคุณบัง ภาพที่ส่งให้ AI อาจเป็นหน้าจอที่คุณกำลังใช้ ตอนนี้ Boom ไม่ถ่ายหน้าจอของคุณแทนเด็ดขาด หน้าต่างที่ย่อไว้จะถูกเปิดกลับไว้ด้านหลังงานของคุณโดยไม่แย่งหน้าจอ และ AI จะดึงหน้าต่างขึ้นมาก็ต่อเมื่ออยากให้คุณดู พร้อมบอกในแชท
- **ให้เบราว์เซอร์ทำงานต่อแม้ถูกบังหรือย่อ** (ตั้งค่า) Brave, Chrome และ Edge หยุดวาดหน้าต่างที่ถูกบัง เปิดสวิตช์นี้แล้ว AI ทำงานในเบราว์เซอร์ข้างหลังงานของคุณได้ต่อเนื่อง ตรวจได้ที่ brave://policy
- **Code mode (เลือกติดตั้งเพิ่ม)** ให้ AI เขียนโปรแกรมที่ใช้เครื่องมือของ Boom หลายขั้นในครั้งเดียว เร็วกว่าและได้ผลครบกว่าทีละคำสั่ง โปรแกรมทำงานในกล่องแยก MXC ของ Microsoft ที่ไม่มีอินเทอร์เน็ตและเข้าถึงไฟล์ได้เฉพาะโฟลเดอร์ที่อนุญาต ติดตั้งได้จากตั้งค่า > Code mode (ดาวน์โหลดประมาณ 12 MB) หรือติ๊กตอนติดตั้ง Boom ไม่ติดตั้งให้ถ้าไม่เลือก Boom ตรวจเครื่องมือเขียนโค้ดที่ขาด (Git, Node.js, Python) และติดตั้งให้เมื่อคุณกด ตอนถอนการติดตั้งเลือกลบได้
- **งานยาวไม่ค้าง** งานที่ใช้เวลานาน (ตรวจโมเดล ทดสอบ build เรียกแอป) ทำต่อเบื้องหลังเมื่อเกิน 45 วินาที AI รับผลด้วย job_output ไม่ต้องเริ่มใหม่ แม้แชทเลิกรอไปแล้ว
- **ผลลัพธ์ใหญ่ไม่ทำให้คำตอบโหลดไม่ขึ้น** Boom ส่งส่วนต้นและท้าย พร้อมบรรทัดที่มีข้อผิดพลาดหรือคำเตือนจากส่วนกลาง และเก็บทั้งหมดไว้ให้ AI อ่านต่อ (result_read)
- **AI เห็นเหตุผลเมื่อคำสั่งไม่สำเร็จเสมอ** และได้รับการเตือนเมื่อเรียกคำสั่งเดิมซ้ำ ๆ
- **อัปเดต MCP Python SDK เป็น 2.2.0**

ควรรีเฟรชปลั๊กอินใน ChatGPT และ Codex: มีเครื่องมือใหม่ run_code, job_output, job_kill, result_read, ask_user

## ปล่อยแล้วใน r48 (แก้ด่วนของ r47): ทำงานเบื้องหลังได้จริง และคำตอบโหลดได้

- **ภาพหน้าจอที่ส่งให้ AI เล็กลงมาก** เดิมทุกครั้งที่ AI ดูหรือกดอะไรบนหน้าจอ Boom ส่งภาพ PNG สูงสุด 900 KB งานยาว ๆ จึงมีภาพหลายสิบ MB ในคำตอบเดียว ChatGPT แสดง "This response couldn't load" หรือไม่ส่งข้อความกลับทั้งที่ทำเสร็จแล้ว ตอนนี้เป็น JPEG ไม่เกินราว 200 KB และหลังกดปุ่มผ่าน UI Automation จะส่งเฉพาะรายการที่เปลี่ยน ไม่ส่งภาพ (ขอภาพได้ถ้าต้องการ)
- **เบราว์เซอร์ไม่เด้งขึ้นมาบังงานของคุณซ้ำ ๆ** การเปิดแท็บใหม่ในเบราว์เซอร์ของคุณเคยรายงานว่าล้มเหลวทั้งที่เปิดได้ (แถบที่อยู่ซ่อน "www.") AI จึงเปิดซ้ำและเบราว์เซอร์เด้งขึ้นมาทุกครั้ง ตอนนี้หาแท็บเจอ และคืนหน้าต่างที่คุณใช้อยู่กลับมาด้านหน้าทันทีหลังเปิดแท็บ
- **เครื่องมือคลิกและพิมพ์รุ่นเก่าไม่ใช้เมาส์จริงอีกแล้ว** กดผ่าน UI Automation เท่านั้น ไม่ดึงหน้าต่างขึ้นมา ถ้าต้องใช้เมาส์จริงต้องผ่าน Computer Use ซึ่งขออนุญาตคุณก่อน
- **ถ้าคำตอบโหลดไม่ขึ้น บอก AI ว่า "สรุป"** AI จะอ่านสิ่งที่ Boom ทำไปแล้วก่อนตอบ ไม่ต้องทำใหม่
- **หน้าภาพรวมใน Boom Control แสดงโปรแกรมที่ Boom เปิดให้** พร้อมปุ่มแสดงหน้าต่างและปุ่มบังคับปิด (เฉพาะโปรแกรมที่ Boom เปิดเอง)

## ปล่อยแล้วใน r47: งานที่ส่งมอบต้องใช้ได้จริง

- **เริ่มงานได้เสมอ คำถามที่ยังไม่ได้ตอบขึ้นบนการ์ดงาน** เดิมถ้ายังตอบไม่ครบ Boom ไม่ยอมเริ่มงาน แล้ว AI ก็ทำต่อโดยไม่มีการ์ดและไม่มีการตรวจ ตอนนี้ล็อกเฉพาะการเปิดหรือแก้งานใน SketchUp และ Blender ก่อนได้คำตอบ
- **ปัญหาที่คุณชี้ระหว่างทำงานติดอยู่บนการ์ดจนกว่าจะแก้** AI จะปิดงานว่า "เสร็จ" ไม่ได้ถ้ายังไม่ได้ตอบทุกข้อ
- **งานหน้าเว็บ 3 มิติจบได้เมื่อ Boom ตรวจหน้าสุดท้ายเองแล้วสะอาด** AI รายงานเองแทนไม่ได้
- **ตรวจหน้าเว็บได้ละเอียดขึ้น** ชิ้นที่ไม่มีตำแหน่ง (ไม่ถูกวาด), ชิ้นที่ขนาดผิดกลุ่ม, ชิ้นที่หันผิดทาง, ชิ้นที่ไม่มีชื่อ และทดสอบปุ่มหรือคีย์ได้โดยไม่ยุ่งกับหน้าจอของคุณ
- **ความรู้ใหม่:** แกนโลก แกนวัตถุ การย้ายและการหมุนใน 3 มิติ และการตรวจความปลอดภัยของซอฟต์แวร์ (นำสกิลของ Cloudflare มาใช้ตามต้นฉบับ ถ้า AI มีสกิลของตัวเองให้ใช้ของตัวเองก่อน)
- **Computer Use:** การคลิกปุ่มใช้ UI Automation ก่อน ไม่แย่งเมาส์ของคุณ ถ้าต้องใช้เมาส์และคีย์บอร์ดจริงจะขออนุญาตหนึ่งครั้งต่อหนึ่งงานและหนึ่งแอป
- **Ask first:** เข้าใจคำว่า "ทำเป็นอีกไฟล์" แล้ว และงานต่อเนื่องจะใช้ไฟล์เดิม ไม่เปิดไฟล์ใหม่ทุกครั้ง

## ปล่อยแล้วใน r46 (แก้ด่วนของ r45): อัปเดตไม่ติดแม้ปิดเบราว์เซอร์แล้ว

- **Boom ปิดตัวขับเบราว์เซอร์ (node.exe ของ Playwright) เมื่อปิดเบราว์เซอร์ตัวสุดท้ายที่เปิดให้ AI** เดิมตัวขับยังค้างอยู่หลังปิดเบราว์เซอร์ Boom จึงยังไม่ยอมอัปเดตหรือหยุด เปิดเบราว์เซอร์ครั้งต่อไป Boom เริ่มตัวขับใหม่ให้เอง
- **ถ้ายังอัปเดตจาก r43–r45 ไม่ได้:** ปิดเบราว์เซอร์ที่ค้างในหน้าภาพรวม แล้วเริ่ม Boom ใหม่ จากนั้นอัปเดตมารุ่นนี้

## ปล่อยแล้วใน r45 (แก้ด่วนของ r44): อัปเดตไม่ติดเพราะเบราว์เซอร์ที่ค้างไว้

- **เบราว์เซอร์ที่ Boom เปิดให้ AI แล้วไม่มีใครใช้ Boom ปิดเองเมื่อครบ 15 นาที** เดิมถ้า AI (เช่น WorkBuddy) เปิดแล้วไม่ปิด Boom จะไม่ยอมอัปเดตหรือหยุดไปตลอด
- **หน้าภาพรวมแสดงเบราว์เซอร์ที่ค้างทุกตัว พร้อมปุ่มปิด** รวมถึงตัวที่ปิดหน้าต่างไปแล้วแต่ Boom ยังไม่ได้ปิดให้เรียบร้อย
- **ข้อความตอนอัปเดตไม่ได้** บอกว่าดูและปิดงานค้างได้ที่หน้าภาพรวม

## ปล่อยแล้วใน r44: แอป AI ครบ งานที่ใช้ได้จริงบนเครื่องทั่วไป และใช้หน้าจอเบาลง

จากการใช้งานจริงกับ WorkBuddy (เก้าอี้ใน SketchUp, หอไม้จีนแบบ Three.js สองแบบ และวาดรูปใน Paint):
- **แอป AI:** Cline และ Freebuff เชื่อมต่อจาก Boom Control ได้แล้ว และแอปอื่น ๆ กด "สร้างการเชื่อมต่อ" ตั้งชื่อ แล้วคัดลอกไปวางในการตั้งค่า MCP ของแอปนั้น แต่ละแอปมีรหัสของตัวเอง
- **การ์ดงานบอกชื่อแอปที่ทำงานจริง** เช่น "ขั้นที่ WorkBuddy บอกว่าเสร็จ" แทนที่จะเป็น ChatGPT ทุกงาน
- **Know-how ใหม่:** ความสะอาดและน้ำหนักของโมเดล, โมเดล 3 มิติเป็นหน้าเว็บด้วย Three.js (วาดใหม่เฉพาะตอนมีอะไรเปลี่ยน ตรวจทุกด้านด้วย Chrome ที่ใช้การ์ดจอ), อาคารเครื่องไม้จีนตาม 营造法式 (โครงหลังคาครบทุกด้าน เต้ากงครบทุกมุม ความโค้งหลังคาคำนวณตามกฎ ประตูหมุนบนเดือย) และวาดรูปใน Paint
- **ทำตามคำสั่งของงาน** และประตูแสดงแบบเปิดค้างไว้บางส่วน
- **Solid Tools เป็นคำแนะนำ ไม่ใช่ข้อบังคับ:** AI เลือกเครื่องมือของ SketchUp ที่เหมาะกับแต่ละชิ้นเอง
- **Boom ตรวจโมเดล SketchUp แล้วบอกน้ำหนักด้วย:** จำนวนหน้า สามเหลี่ยม เท็กซ์เจอร์ เงา และเศษเส้นจากการตัด
- **Boom ตรวจโมเดลบนหน้าเว็บเอง (web_inspect):** ภาพทุกด้านและแบบโปร่ง นับชิ้นส่วนตามชนิดพร้อมตำแหน่ง และภาระตอนไม่ได้ใช้งาน ในครั้งเดียว ไม่ต้องให้ AI เขียนตัวทดสอบเอง
- **ใช้หน้าจอเบาและแม่นขึ้น:** หลังแต่ละคำสั่ง AI ได้เฉพาะปุ่มที่เปลี่ยน (ใน Paint ข้อมูลเล็กลงประมาณ 97%) คลิกบนพื้นที่วาดรูปได้ผลจริง และค้นปุ่มด้วยชื่อได้

## ปล่อยแล้วใน r43 (แก้ด่วน): แอป AI เชื่อมต่อได้จริง

- **WorkBuddy:** Boom เขียนลงไฟล์ที่ WorkBuddy อ่านจริง (`.workbuddy-ai\mcp.json`) ถ้าเคยกดเชื่อมต่อใน r42 ให้กดเชื่อมต่อใหม่หนึ่งครั้ง
- **Claude Desktop จาก Microsoft Store:** Boom หาเจอแล้ว และเขียนลงในโฟลเดอร์ของแอป
- **MCP ของแอป:** รายการ "boom" ของแอปอื่นไม่ขึ้นให้นำเข้าแล้ว เพราะจะทำให้ Boom เรียกตัวเองวนไม่จบ และ Boom ปฏิเสธถ้ามีคนพยายามเพิ่ม

## ปล่อยแล้วใน r42: Claude, WorkBuddy และแอป AI อื่นใช้ Boom ได้

- **แอป AI บนเครื่องนี้ต่อ Boom ได้:** Claude Desktop, Claude Code, WorkBuddy, Antigravity และ Cline กดเชื่อมต่อที่ Boom Control → แอป AI แล้วเปิดแอปใหม่หนึ่งครั้ง
- **Boom ตัวเดียวกันทุกแอป:** Know-how, MCP ของแอป, การตรวจงาน, การ์ดงาน และการอนุมัติชุดเดียวกับ ChatGPT ทุกบันทึกบอกว่าแอปไหนสั่ง
- **การอนุมัติจากแอปที่ไม่มีการ์ด** ขึ้นใน Boom Control ทันทีพร้อมแจ้งเตือน
- **ปลอดภัย:** ตัวเชื่อมต่อได้เฉพาะ Boom ของผู้ใช้ Windows คนนี้ แอปที่ไม่ได้เชื่อมต่อถูกปฏิเสธ และเลิกเชื่อมต่อได้ทุกเมื่อ

## ปล่อยแล้วใน r41: งานมีเส้นทางและการตรวจ สร้างจากแบบแปลน และทำงานในโมเดลของคุณเอง

- **ค่าเริ่มต้นคือแบบละเอียด:** ไม่ต้องตอบเรื่องระดับรายละเอียดก่อนเริ่มแล้ว อยากได้เร็ว ๆ บอกในแชทว่า "ร่างคร่าวๆ" หรือ "ทำเร็วๆ" อยากเอาไปทำจริงบอก "ละเอียดพิเศษ"
- **งานมีเส้นทางและการตรวจ:** Boom บอก AI ว่างานนี้ต้องอ่าน Know-how อะไร ต้องผ่านการตรวจอะไร (เช่น แนวรับน้ำหนักของเก้าอี้ หรือเทียบกับรูปอ้างอิง) และต้องตอบสิ่งที่คุณขอทุกข้อก่อนปิดงาน การ์ดงานและ Boom Control แสดงครบ
- **สร้างจากแบบแปลน PDF หรือรูป Layout:** Boom เปิดแปลนให้ AI ดู AI หามาตราส่วนและเช็กกับอีกระยะ วางแปลนใต้โมเดลตามขนาดจริง แล้วสร้างทับ
- **ทำในโมเดลของคุณเอง:** แก้ อัปเดต หรือสร้างของใหม่แทนตำแหน่ง Object ตามชื่อ ของเดิมถูกซ่อนไว้ ไม่ได้ลบ
- **SketchUp ต่อเนื่อง:** กดดูหน้าต่างที่ AI ใช้อยู่ได้ AI ทำต่อในไฟล์เดิม และไฟล์ใหม่ไม่มีคนจำลองของ template
- **การตรวจของ Boom เร็วและแม่นขึ้น:** ไม่ค้างเกินเวลา ตรวจต่อจากเดิมได้ หาชิ้นที่ฝังในชิ้นอื่นเจอ และไม่ตัดสินชิ้นที่ยังตรวจไม่ครบ

## ปล่อยแล้วใน r40: ตรวจว่าโครงสร้างรับน้ำหนักได้จริง

- **ของที่คนนั่ง ยืน พิง หรืออยู่อาศัย ตรวจแรงก่อนส่งงาน:** AI คิดแรงด้วยมือก่อน แล้วตรวจโครงด้วยโมเดลคานตามแรงทดสอบของมาตรฐาน (เช่น EN 16139 สำหรับเก้าอี้) และบอกเสมอว่าเป็นผลคำนวณ ไม่ใช่การทดสอบจริงหรือการรับรองของวิศวกร
- **บ้านและอาคาร:** น้ำหนักบรรทุกจรและแรงลมตามกฎกระทรวง พ.ศ. 2566 และงานที่กฎหมายให้วิศวกรโยธาที่มีใบอนุญาตออกแบบและรับรอง (เช่น อาคาร 3 ชั้นขึ้นไป หรือเสาห่างกันตั้งแต่ 5 เมตร)
- **เฟอร์นิเจอร์เหล็ก:** เหล็กไม่ทะลุเบาะ ข้อต่อเชื่อมแนบกันโดยตรงแทนหูยื่นที่หักง่าย พนักโค้งตามเบาะกลม และขนาดท่อมาจากการคำนวณ พร้อมตัวอย่างเก้าอี้เหล็กที่ทดสอบแล้วใน SketchUp 2026
- **เทียบกับรูปอ้างอิง:** วัดสัดส่วนจากรูปก่อนสร้าง และเทียบจากมุมกล้องเดียวกับรูป
- ชุดคำสั่งช่วยของ SketchUp เชื่อมโครงเหล็กได้เสถียรขึ้น และการตรวจของ Boom ไม่นับโครงเชื่อมเป็นตัวยึดแล้ว

## ปล่อยแล้วใน r39: MCP Hub และใช้เครื่องมือของแอป AI ก่อน

- **MCP Hub:** MCP ของโปรแกรม (SketchUp มีให้แล้ว, Blender และอื่น ๆ นำเข้าหรือเพิ่มได้) ต่อเข้า Boom ครั้งเดียว AI ทุกตัวที่ต่อ Boom ใช้ได้ ไม่ต้องตั้งในแต่ละแอป Boom เปิดโปรแกรมพร้อม MCP ให้เอง และตรวจการชนกันทุกครั้ง
- **SketchUp เร็วขึ้นมาก:** สั่งสคริปต์ผ่าน MCP ได้ผลหรือบรรทัดที่ผิดกลับมาทันที พร้อมชุดคำสั่งช่วยที่ทดสอบแล้ว (ท่อ ห่วง งานเชื่อม ฉาก บันทึก) ไม่ต้องเปิด Ruby Console
- **ใช้เครื่องมือของแอป AI ก่อน:** ถ้าแอป AI มีเครื่องมือของตัวเอง (เช่น Codex) ให้ใช้ของตัวเอง Boom ให้ Know-how, MCP ของแอป, การตรวจงาน และการอนุมัติ
- **เก็บงานในที่ที่คุณบอก:** ไม่ต้องตั้งรายการโฟลเดอร์ไว้ก่อน ถ้าไม่ได้บอก AI จะถาม Boom ยังไม่แตะ Windows โปรแกรม การตั้งค่าของแอปอื่น ข้อมูลของ Boom และไฟล์รหัสลับ
- **Know-how บอกวิธีเปิดทุกแอปให้พร้อมใช้:** เปิดยังไง ทำงานยังไง เมนูอยู่ตรงไหน และอะไรห้ามทำ
- การ์ดงานบอกเวลาของแต่ละขั้นจากนาฬิกาของ Boom เอง

## ปล่อยแล้วใน r38: Boom ตรวจงานเอง และบอกว่ากำลังทำอะไรจากที่เห็นจริง

- Boom ตรวจโมเดล SketchUp เอง: ชิ้นทับกัน ชิ้นลอย ตัวยึดที่ไม่ได้ยึดอะไร และรายการตัดไม้จากโมเดล
- งานละเอียดพิเศษยังไม่ถือว่าเสร็จจนกว่าผลตรวจของ Boom จะผ่าน
- การ์ดงานบอกสิ่งที่ Boom เห็นเองล่าสุด และบอกเมื่อ ChatGPT กำลังคิดหรือเขียนอยู่

## ปล่อยแล้วใน r37: ถามก่อนเริ่มงานจริง

- งานยังไม่เริ่มและยังไม่เปิด SketchUp หรือ Blender จนกว่าคำตอบของคุณเองจะตอบคำถามที่จำเป็นครบ AI เดาแทนไม่ได้
- ตอบว่า "แล้วแต่คุณ" หรือ "ไม่เอาแล้ว" ก็ได้ งานอื่นที่ไม่มีคำถามทำได้ตามปกติ
- ภาพหน้าจอ SketchUp ไม่ขาวแล้ว

## ปล่อยแล้วใน r36: ใช้ Know-how ทุกงาน ถามเฉพาะที่ยังไม่ชัด และหาโปรแกรมได้ทุกเครื่อง

- AI ดู Know-how ทุกครั้งที่เริ่มงาน ไม่ใช่แค่งาน 3D แล้วเลือกใช้ตามประเภทงาน
- ถามเฉพาะสิ่งที่ยังไม่ได้บอกชัด: บอกชัดแล้วไม่ถามซ้ำ บอกแต่ยังไม่ชัดอาจถามให้ชัด ไม่ได้บอกเลยถามก่อนเริ่ม
- เปิด SketchUp พร้อมเริ่ม MCP ในขั้นเดียว (เมื่อติดตั้งส่วนเสริม MCP Server for SketchUp)
- หาโปรแกรมในเครื่องของคุณเอง รวมถึงไดรฟ์อื่น และจำว่าแต่ละโปรแกรมเปิดจากที่ไหน

## กำลังทำต่อ: AI ตัวอื่นใช้ Boom ได้ และ DeepSeek Harness

**v0.6.0 (Major update): ความสามารถของ DeepSeek Harness สร้างใหม่ใน Boom ใช้โมเดลเดียว**
1. **Code mode, งานเบื้องหลัง, กันวนซ้ำ และผลลัพธ์ใหญ่:** ปล่อยแล้วใน r49
2. **อ่านก่อนแก้ไฟล์, สรุปไฟล์ที่งานเปลี่ยน, Terminal ที่จำกัดการเขียน และค้นงานเก่า:** ปล่อยแล้วใน r51
3. ต่อไป: ค้นโค้ดตามโครงสร้าง (หาฟังก์ชันและจุดที่เรียกใช้ เป็นแพ็กเกจเลือกติดตั้งเพิ่ม) และโหมด API สำหรับผู้ที่ใส่ API key เอง

ทดสอบด้วย ChatGPT, Codex, Claude และ WorkBuddy บนงานเดียวกัน ก่อนและหลัง

## ต่อจากนั้น

1. **Know-how ด้านศิลปะ:** วาด Anime, ขาวดำ, สีน้ำ, ลงสี, Illustration และ Line art
2. **Know-how ด้านเขียนโปรแกรม QA และออกแบบ:** วางไว้ในขั้นตอนการทำงานของ AI ให้หาจุดปัญหาจริงก่อน แล้วเลือก ออกแบบ และแก้ได้ถูก
3. **เขียนโค้ดด้วยโมเดลเดียว:** ใช้ ChatGPT ตัวที่คุยอยู่ทำงานเองผ่าน Boom ไม่ต้องจ่ายโมเดลที่สอง และลดจำนวนรอบด้วยเครื่องมือที่ทำหลายขั้นในครั้งเดียว
4. **AI ตัวอื่นอีก:** Grok หรือ Local LLM ต่อพร้อมกันได้หลายตัว และทุกบันทึกบอกว่า AI ตัวไหนสั่ง
6. **AI ช่วยกันในเครื่อง:** ให้ AI ปรึกษา ตรวจงาน และส่งงานต่อกันในเครื่อง (เช่น GPT วางแผน Claude ตรวจ Gemini ลงมือ) ผ่านโปรแกรมของแต่ละเจ้าที่ใช้บัญชีเดิมของคุณ

## ก่อนปล่อย v0.5.0

ตัวติดตั้งที่มีลายเซ็นดิจิทัล, การเก็บรหัสลับอย่างปลอดภัย และการทดสอบติดตั้งบนเครื่องใหม่ตั้งแต่ต้นจนรีสตาร์ต

---

## English

Updated 2026-12-23 · latest release: 0.8.0 (r91, 0.8.0-7)

### Released in 0.8.0: Boom starts by itself after a restart, and Computer Use in Rust (experimental)

Details: "What's new in 0.8.0" in [README.md](README.md).

### Released in 0.7.17: sharing the screen with a countdown, and Boom steps aside for you

Details: "What's new in 0.7.17" in [README.md](README.md).

### Released in 0.7.16: no second look when a page changes, browser developer tools, and task cards that name the real work

Details: "What's new in 0.7.16" in [README.md](README.md).

Also: the AI no longer looks again when a page or window changes, developer tools in Boom's own browser (`browser_devtools`), task cards that name the real work and its checks, one approval read the same everywhere, and clearer reasons when a command or delete fails.

### Released in 0.7.15: honest Boom Control on a busy PC, and a refused restart stops nothing

Details: "What's new in 0.7.15" in [README.md](README.md).

### Released in 0.7.14: terminal errors the AI can read, long MCP calls kept, one approvals store

Details: "What's new in 0.7.14" in [README.md](README.md).

### Released in 0.7.13: move the program and data from Boom Control, and no more stuck lock

Details: "What's new in 0.7.13" in [README.md](README.md).

### Released in 0.7.12: a new task card, and no false "update failed"

Details: "What's new in 0.7.12" in [README.md](README.md).

### Released in 0.7.11: Boom Control opens again after an update

Details: "What's new in 0.7.11" in [README.md](README.md).

### Released in 0.7.10: updates no longer stop while the MCPs Hub is open

Details: "What's new in 0.7.10" in [README.md](README.md).

### Released in 0.7.9: start-up and Setup in Rust, Boom without the Tunnel, choose where Boom is installed

Details: "What's new in 0.7.9" in [README.md](README.md).

### Released in 0.7.8: the MCPs Hub in Rust, and the MCP page shows updates right

Details: "What's new in 0.7.8" in [README.md](README.md).

### Released in 0.7.7: works better with Gemini and Antigravity, and a new Boom Control

Details: "What's new in 0.7.7" in [README.md](README.md).

### Released in 0.7.6: the AI works in your own browser, in the background

Details: "What's new in 0.7.6" in [README.md](README.md).

### Released in 0.7.5: background screen work no longer brings apps forward or takes the keyboard

Details: "What's new in 0.7.5" in [README.md](README.md).

### Released in 0.7.4: Automation stops less, background screen work, Boom's browser on any site, MXC 1.2.0

Details: "What's new in 0.7.4" in [README.md](README.md).

This plan gives the order, not dates. Each item is designed before it is coded. None of them weakens Boom's safety: approvals, the record of every command and your final decision always stay in Boom.

### Released in r35: craft know-how for 3D work

Every AI works the same craftsperson's way, so the results are things you can use, not boxes stuck together:
- **Knowledge from validated standards.** It comes from occupational standards that national bodies have validated (Thailand's TPQI, the EU's ESCO), per kind of work:
  - perspective and thinking in 3D;
  - 3D modelling;
  - characters, for games and animation;
  - architecture;
  - construction;
  - product design.
- **Software procedures kept apart from the knowledge:** Blender for characters, organic forms and objects; SketchUp for houses, buildings and furniture.
- **The level of detail is asked first:** mock-up, detailed, or super-detailed. A super-detailed model can be taken apart and made for real: cut the wood to size and cut the joints as modelled, or print the parts separately and assemble them.
- **How the parts connect, and why:** tenons and mortises, slots, dowels, bolts, screws, and joints for printed parts.
- **Every model checked from every side:** top, bottom, left, right, front, back, iso and eye level. Each stage has a checkpoint, and a hand-over note lets you or another AI continue.

Tried already: the same chair built both ways. With know-how it was usable; without it, a mock-up. The buildable version fits at every joint, no two parts overlap, and it comes apart and goes back together at every step.

See section 7 of the guide.

### Released in 0.7.3: Boom stops growing in memory, and approval history says which app asked

- **Boom no longer grows in memory and hangs:** a long session used to make the runtime slowly take more memory until it slowed down or hung; 0.7.3 stops that growth (ctypes types are built once, and the caches are bounded).
- **Approval history and activity say which app asked:** the approval list and the activity feed name the app (ChatGPT, Codex, Claude or a connected app) instead of "ChatGPT" for every request.
- **Boom Control's page has the same look, rebuilt:** the page you know is built with TypeScript + Vite now, so it stays correct as it grows.
- **The old 0.5 upgrade track is gone:** Boom uses only the fresh native installation track; an install that already runs needs nothing.
- **The test suite no longer touches your data:** Boom's tests run in a temporary data folder, never your Boom folder.
- **For developers:** this release carries the internal rebuild A1-A13 and N1-N17: modules split by responsibility, one data root, a layering test and facts, no top-level import cycles, and the approvals and actor-identity designs.
- **After updating, press Refresh on Boom's connector in ChatGPT once** (tool schemas changed).

### Released in 0.7.2 (r65, 0.7.2-1): a new task card, continue in what is open, and no doubled dev servers

- **One goal, one card:** a plan set later fills the same card, and a card handed to another chat or app by its task id stays the same card. Silence never makes a card "done": it reads "paused" and can always be continued.
- **The card shows five things first:** the goal, one status word, the latest result, what is not checked yet, and the next step. Everything else folds under "รายละเอียด".
- **"Done" needs a check:** when the AI says done and something is still unchecked, the card reads "waiting for review"; accept it (or all of them) in Boom Control. A task with no checks reads "done (AI says)" and needs nothing from you.
- **Who did the work, as it is:** an app Boom cannot confirm reads "unknown app" instead of a guessed "ChatGPT". Connect Codex as a local app from the "แอป AI" page.
- **Continue in what is open:** apps, windows, tabs, files, Excel, Word, SketchUp, Blender and dev servers are reused by default when already open, and the AI is told about other candidates; asking for a new one always works. A file is not opened again only when Boom can verify it is the same file, and a tab of your own browser is reused only for the very same page.
- **Dev servers:** reused when running; two starts at once give one server; a stop ends the whole tree and is checked before it is reported; a changed package.json or .env asks for a restart instead of a second server; after a Boom restart Boom says the server stopped with it.
- **Boom Control's new "งาน" page:** needs you / working / paused / finished, "what this task is using", one "copy text to continue" button, closing a task apart from stopping its programs, and metrics added up at the parent task.
- Before it first changes the task database, Boom keeps a copy as `tasks.sqlite3.pre-0.7.2.bak`.
- **After updating, press Refresh on Boom's connector in ChatGPT once.**

### Released in 0.7 (r64, 0.7.0-1): real-use measurement, fewer tools for AI apps, the screen as text, and Live View

- **Measured from real work:** for every task Boom counts the AI's rounds, where the time went (AI thinking, Boom working, waiting for you) and repeated calls. The AI reports nothing.
- **"Worth it?" in Boom Control:** rate each task, optionally with the minutes it would have taken by hand and whether it was right. The "วัดผล" page compares this week with last week per AI app. Only you can rate.
- **Fewer tools, faster chats:** ChatGPT, Codex and other apps that are not Claude see the 48 core tools that are really used (about 24,000 fewer tokens per chat); `tool_find` finds the rest and `tool_use` runs one through the same approvals as a direct call. Claude apps keep the full list. Switch back to all tools on the "แอป AI" page. **After updating, press Refresh on Boom's connector in ChatGPT once.**
- **The screen as text:** `cu_view` can return only what changed since the last look, with the windows and dialogs that opened or closed, and `cu_steps` checks each step's expected result itself and stops when the screen is not what was expected, without asking the AI at every step.
- **Live View ("ดูจอ AI"):** see the window the AI works in, with the controls it read and its last action. On only while work runs or when you press "ดูตอนนี้"; it can be turned off; the picture stays on this PC and never goes to an AI.
- **Password and money windows are black:** password managers, banking, payment and card-entry pages are black in Live View and in every picture sent to an AI, and the AI cannot read or operate them. Add your own entries in Settings.
- **The approval card answers at once:** after Enter or Esc the card says so immediately; a red card says to hold Enter and fills a bar; every card shows its keys.

### Released in r63 (0.6.0-4): a task card that keeps itself, many Word edits in one call, and timing that shows where time goes

- **The task card keeps itself:** the AI no longer reports its progress (about 18% of all tool calls went to that). Boom opens a card when the AI starts work and moves it through explore → do → check → deliver from the tools the AI uses. The card and Boom Control show the last action, the time spent and who the work waits on (your approval, Boom, or the AI thinking). After 30 minutes with no work the card rests; after 3 hours it closes itself. For work with requirements or a step plan, the AI can still open a card itself.
- **Many Word edits in one call (`word_batch_edit`):** many edits across many Word files in one call and one Word, with a backup first, a check after saving and a report per file and per edit; a dry run shows what would change. About five times faster than one edit at a time.
- **Where time goes:** Boom times every tool call, and when Boom stalls it records what each part was doing. This is the measurement for making Boom faster next.

### Released in r62 (0.6.0-3): a live Boom Control, know-how by line of work, and updates that MCP changes no longer stop

- **Boom Control:** every press shows it is working (a spinner, a bar at the top), the open page refreshes itself, a Boom update shows a progress bar and its steps, the menu is in clear groups, and secondary lists fold away.
- **Know-how:** a must-read item reaches only work of its line, within a size a chat can take. The core for all work is two items (understanding the work; working by principle, now with choosing tools and methods as the best in the field do). The library is 19 items; merged or removed items are kept in an archive.
- **Update and downgrade:** a Boom file changed while an app's MCP was updated no longer stops an update (a copy is kept, every file is still checked against the signature); a repaired update can be undone; MCP servers the user added survive an update or a downgrade.
- **The yellow line round the screen** is not Boom's: Codex's Computer Use keeps a screen capture open. Closing the Codex app removes it.

### Released in r61 (0.6.0-2): SketchUp 0.4.0+ out of the box, and confirmed repair updates

- **SketchUp 0.4.0+ without manual edits:** Boom reads the installed SketchUp extension's version directly for its handshake and still falls back cleanly for `0.3.1`.
- **Updates recover cleanly when an installed file was modified:** when an installed file differs from its recorded inventory, Boom names the modified file, backs it up under `repaired-from/`, and lets you confirm a repair update while still verifying every signature and file in the new release.

### Released in r60 (0.6.0-1): check work against its reference, and answer the approval card with keys

- **Enter approves, Esc denies:** on the bar while Boom uses the screen, in Boom Control and on the local approval page. A key the AI sends does not count, and a red card needs Enter held down. The card in the ChatGPT chat still takes a tap or a click.
- **`web_inspect` compares with a reference:** a picture, a drawing with sections, or a `.glb`, from the same camera, with a picture of where the form differs and cuts.
- **Gaps and joints:** a look from all round for structure showing through gaps (`web_inspect` and `blender_inspect`), and each kind of joint proved on web pages.
- **Must-read by kind of work:** principles go with all work; the others only with their own kind.
- **Know-how:** what to find from what to ask, finding a reference when none is given, a new item on working by principle, and an old rule that rounded every edge is gone.

Not yet: finding the camera of a single picture automatically.

### Released in r59 (0.5.5-11): every guidance text rewritten, code mode works, and updates no longer stop halfway

r59 carries everything in r58, which was not published on its own.

- **Everything the AI reads from Boom, rewritten:** what matters in the instructions comes in the first 512 characters, all 150 tool descriptions are rewritten, and the Boom note names the know-how for the app in use.
- **Code mode works on the installed Boom:** run_code runs on the Python packed with Boom, in its sandbox, with no python.exe on the PC.
- **Updates no longer stop halfway:** when Boom's worker is slow to exit, setup waits up to 60 more seconds and carries on, with no second run and nothing forced closed.
- **Safety:** an app on the local connector is always named by its own connection.

Refresh the plugin in ChatGPT and Codex, and reopen Claude Desktop.

### Released in r57 (0.5.5-9): the AI uses Boom without being told

- **Boom note:** Boom's first answer in each chat carries your must-read Skills, the know-how matching the work, and a line on opening a task card for multi-step work. Nothing waits or is blocked.
- **SketchUp through Boom works again** (r56 left out win32ui), and code mode says why at once instead of failing silently.
- **A refused app connector** waits 30 seconds between tries and tells the app why.

Refresh the plugin in ChatGPT and Codex, and reopen Claude Desktop.

### Released in r56 (0.5.5-8): every MCP is equal, SketchUp included

- **SketchUp is no longer native to Boom:** its MCP ships with Boom as a preset you can turn off, remove, replace or add again, like any other server (as in DeepSeek Harness).
- **Updates no longer fail because an AI app is open:** setup renames the connector an app holds aside and puts the new one in place.

### Released in r55 (0.5.5-7): Boom stays up, works without ChatGPT, a Skill page and MCP update checks

- **Boom stays up:** a stumbling health probe no longer kills it; it keeps serving local apps when the tunnel drops or without ChatGPT; app connectors reconnect when Boom restarts; the new Claude Desktop config is found.
- **Skill page:** on/off and must-reads (understanding the work first); the AI adds or changes Skills (knowhow_write); Backup, Export and Import.
- **Apps' MCP servers:** versions shown; update checks (npm, PyPI, git, GitHub releases) with notifications; the AI reports versions (mcp_update_done); what needs an update is apart from the history.

Refresh the plugin in ChatGPT, Codex and Claude: new tools knowhow_write and mcp_update_done.

### Released in r54 (0.5.5-6): understand the work first, and build the form from the reference pictures

- **Understanding the work (any task):** new know-how for the AI to ask and study what is asked, what the thing is, its parts and their jobs, what holds and moves, which details must be right, and what repeats or differs.
- **reference_hull:** the shape the reference pictures allow, with the camera solved.
- **reference_match checks corners** and scores regions separately.
- **bpy kit:** loft keeps corners, extract_faces makes trims and filigree from the host's faces, pivot hangs moving parts on a real pivot, mirror only for symmetric parts.
- **Armour know-how** reads any kind of armour, with visor pivots.

Refresh the plugin in ChatGPT, Codex and Claude: new tool reference_hull.

### Released in r53 (0.5.5-5, includes r52): 3D parts that make sense, and know-how is optional

- **Know-how is optional (r52):** the AI's own method comes first and it takes only the know-how that helps; nothing waits for "Ask first"; a reference is judged by outline overlap from the picture's own camera.
- **blender_inspect checks contacts:** floating parts, parts through each other, hidden parts and rivets that hold nothing. A Blender model finishes only after Boom finds no contact problem in the final file.
- **reference_match:** compares the model with reference pictures from their camera, scoring outline, dark/bright pattern and edges separately.
- **Real assembly:** bpy kit helpers seat, rivet_join, joint, body_proxy, drape (cloth simulation), and new know-how on armour and wearables.

Refresh the plugin in ChatGPT, Codex and Claude: new tool reference_match.

### Released in r51 (0.5.5-3): Boom no longer dies after use, and the AI works better with files and long jobs

- **Fixed: Boom died after use.** While idle, Boom stopped answering health checks; the supervisor retired it, the exit came after the wait, and Boom stayed FAILED until a manual Stop. Now the supervisor confirms the late exit itself and restarts Boom (never a kill). Cutting big results moved off Boom's main loop, and a stall now records where in the code it happened.
- **Read before edit:** the AI replaces an existing file only after reading it in this chat, and only if it has not changed since.
- **What changed:** every task lists the files Boom changed with lines added and removed; the card shows "(+12 -3)"; Boom Control's task page shows the diff.
- **Long work runs to the end:** inspections, builds, tests and renders continue past 90 s as background jobs (up to 10 minutes); job_kill stops them, app MCP calls included.
- **A terminal that keeps its state (needs Code mode):** PowerShell that remembers its folder and variables, in the MXC sandbox: workspace only, no network; it closes after 15 idle minutes or before an update.
- **Earlier work across chats and apps:** earlier_work finds tasks from ChatGPT, Codex or Claude by words or folder, with where they stopped and the files changed.
- **mcp_tools** lists a long tool set as names and short descriptions, with one tool in full on request.

Refresh the plugin in ChatGPT and Codex: new tools task_changes, terminal_run, terminal_close, earlier_work.

### Released in r50 (0.5.5-2): the AI gets more out of Boom in ChatGPT, Codex and Claude

- **ChatGPT reads each result once.** ChatGPT reads content and structuredContent both, so screen results were read twice (about 15,000 characters each). Now one copy goes to ChatGPT and Codex.
- **Claude Code reads all of Boom's instructions.** It cuts server instructions at 2,048 characters; Boom's were 3,006, so the newest rules were lost. Now 1,857, key rules first (OpenAI's guidance too).
- **Big results are no longer silently cut by Codex.** Codex cuts tool output over about 10,000 tokens. Boom's budget is now in tokens (Thai text costs more), and the result_id is on the first line.
- **Tool descriptions match the approval mode.** They no longer tell the AI that Send or Confirm always needs approval.
- **A shorter, clearer tool list**: 9 old tools replaced by Computer Use are hidden from the AI.
- **Three test prompts to compare ChatGPT, Codex and Claude**: docs/testing/AI_TEST_PROMPTS.md.

### Released in r49 (0.5.5-1): the AI works on its own, without repeated confirmations, and really works in the background

- **Approval modes: Automation or Strict** (Settings). Automation, the default, lets the AI decide and act without repeated confirmations. It asks you itself before a step it judges risky (hard to undo, costly, or sent to other people). Deleting files always asks, and everything is still recorded. Choose Strict to approve each action.
- **Green approve buttons**, on the overlay and in Boom Control.
- **The AI sees the window it works in, never your screen.** A covered window is never pictured from your screen. A minimized window comes back behind your work without taking the front. The AI brings a window forward only when it wants you to look, and says so.
- **Browsers keep working when covered or minimized** (Settings switch, Brave, Chrome, Edge; check brave://policy).
- **Code mode (optional)**: the AI writes one program that calls many Boom tools, in Microsoft's MXC sandbox (no network, only allowed folders). Install it from Settings (about 12 MB) or in Setup. Boom lists missing coding tools (Git, Node.js, Python) and installs them when you click. Uninstall can remove them.
- **Long work goes on in the background** past 45 s (job_output), even if the chat stopped waiting.
- **Big results** keep their start, end, errors and warnings in view; the rest is kept for result_read.
- **The AI always sees why a call failed**, and is reminded when it repeats the same call.
- **MCP Python SDK 2.2.0.**

Refresh the plugin in ChatGPT and Codex: new tools run_code, job_output, job_kill, result_read, ask_user.

### Released in r48 (patch for r47): background work that stays in the background, replies that load

- **Much smaller screen pictures for the AI.** Before, every look or press on the screen sent a PNG of up to 900 KB, so a long job put tens of MB of pictures into one reply, and ChatGPT showed "This response couldn't load" or sent nothing back after finishing. Now they are JPEG of about 200 KB at most, and a press through UI Automation returns only what changed, without a picture (one can be asked for).
- **The browser no longer jumps over your work again and again.** Opening a tab in your browser was reported as failed although it opened (the address bar hides "www."), so the AI opened it again and the browser came forward each time. Now the tab is found, and the window you were using comes back to the front right after the tab opens.
- **The old click and text tools no longer use the real mouse.** They press through UI Automation only and never bring a window forward; the real mouse goes through Computer Use, which asks you first.
- **If a reply does not load, tell the AI "summarize".** It reads what Boom already did before answering, instead of doing it again.
- **The overview in Boom Control lists the programs Boom started**, with Show window and Force close (only programs Boom started itself).

### Released in r47: work that is delivered must work

- **Work always starts; open questions go on the task card.** Before, Boom refused to start until every question was answered, and the AI went on without a card or checks. Now only opening or changing SketchUp and Blender waits for the answer.
- **Problems you point out during the work stay on the card until fixed.** The AI cannot finish as "done" while one is unanswered.
- **A 3D web page's work finishes only after Boom's own clean look at the final page.** The AI's own report is not enough.
- **Web pages are checked more closely:** parts with no position (not drawn), parts sized unlike their group, parts facing the wrong way, unnamed parts, and buttons and keys played without touching your screen.
- **New know-how:** world and local axes, moving and turning in 3D; security audits (Cloudflare's skill as published; an AI with its own skill uses its own first).
- **Computer Use:** a click on a control goes through UI Automation first and leaves your mouse alone; the real mouse and keyboard are asked for once per task and app.
- **Ask first:** understands "make it another file", and a follow-up keeps working in the same file.

### Released in r46 (patch for r45): updates no longer wait on the browser driver

- **Boom stops the browser driver (Playwright's node.exe) when the last browser it opened for an AI closes.** Before, the driver stayed after the browser closed, so Boom still would not update or stop. The next browser starts it again.
- **If r43–r45 still cannot update:** close the open browser on the overview, restart Boom, then update to this release.

### Released in r45 (patch for r44): updates no longer wait on a forgotten browser

- **A browser Boom opened for an AI and nobody uses is closed after 15 minutes.** Before, one an AI (WorkBuddy) opened and never closed kept Boom from updating or stopping for good.
- **The overview lists every such browser with a Close button**, including one whose window was closed by hand but not yet closed by Boom.
- **The "could not update" message** says where to see and close the open work.

### Released in r44: every AI app, work that runs on an ordinary PC, lighter screen work

From real use with WorkBuddy (a chair in SketchUp, two Chinese timber halls in Three.js, and a drawing in Paint):
- **AI apps:** Cline and Freebuff connect from Boom Control, and any other app gets a named connection to paste into its MCP settings, with its own key.
- **The task card names the app that did the work**, for example "WorkBuddy reported", instead of ChatGPT for every task.
- **New know-how:** clean, light models; a 3D model as a Three.js web page (drawn only when something changes, checked from every side with Chrome on the graphics card); Chinese timber halls by the 营造法式 (the frame on every slope, bracket sets at every corner, the roof curve computed by its rule, doors on pivots); and drawing in Paint.
- **Your brief decides**, and doors are shown partly open.
- **Solid Tools are a recommendation, not a rule:** the AI picks SketchUp's own tool that fits each part.
- **Boom's SketchUp check also reports the model's weight:** faces, triangles, textures, shadows and slivers left by cuts.
- **Boom checks 3D web pages itself (web_inspect):** every side and X-ray, parts counted by type with their positions, and the idle cost, in one call, with no test harness for the AI to write.
- **Lighter, surer screen work:** after each action the AI gets only the controls that changed (about 97% less in Paint), clicks work on drawing canvases, and controls can be found by name.

### Released in r43 (patch): AI apps really connect

- **WorkBuddy:** Boom writes the file WorkBuddy actually reads (`.workbuddy-ai\mcp.json`). If you connected it on r42, press connect once more.
- **Claude Desktop from the Microsoft Store:** Boom finds it now, and writes in the app's own folder.
- **Your apps' MCP:** another app's "boom" entry is no longer offered for import, because Boom would call itself in a loop; Boom refuses it if anyone tries.

### Released in r42: Claude, WorkBuddy and other AI apps on Boom

- **AI apps on this PC connect to Boom:** Claude Desktop, Claude Code, WorkBuddy, Antigravity and Cline. Press connect in Boom Control → แอป AI, then open the app again once.
- **The same Boom for every app:** the same know-how, your apps' MCP, inspectors, task card and approvals as ChatGPT. Every record says which app asked.
- **Approvals from apps without Boom's card** come up in Boom Control at once, with a notification.
- **Safe:** the connector reaches only this Windows user's Boom. An app that is not connected is refused, and you can disconnect it at any time.

### Released in r41: routes and checks, building from plans, working in your own model

- **Detailed is the default level:** the level is no longer asked before starting. Want it quick? Say "mock-up" or "quick" in the chat. To make it for real, say "buildable".
- **Every piece of work has a route and checks:** Boom tells the AI which know-how to read, which checks to pass (for example a chair's load path, or matching the reference picture) and that every one of your requests must be answered before the work is done. The task card and Boom Control show them all.
- **From a PDF floor plan or a layout picture:** Boom shows the plan to the AI; the AI finds and checks its scale, lays it under the model at real size and builds on it.
- **In your own model:** edit, update, or make a new object in place of one you name; the old one is hidden, not deleted.
- **SketchUp carries on:** you can look and click in the AI's SketchUp window; the AI carries on in the same file, and new files come without the template's figure.
- **Boom's check is faster and sharper:** it always answers in time, continues where it stopped, finds a part buried inside another, and gives no verdict on parts it has not finished checking.

### Released in r40: checking that structures really hold

- **What people sit, stand, lean on or live in is checked before it is handed over:** the AI does a hand check first, then a beam model of the frame under the standard's test loads (for example EN 16139 for chairs), and always says it is a calculation, not a test or an engineer's approval.
- **Houses and buildings:** live loads and wind from Thailand's B.E. 2566 regulation, and the work the law reserves for a licensed civil engineer (for example 3 storeys or more, or columns 5 m or more apart).
- **Steel furniture:** no steel through the seat, welded joints that meet directly instead of short lugs that break, a back that follows a round seat, and tube sizes from the calculation, with a steel chair example tested in SketchUp 2026.
- **Matching a reference photo:** its proportions are measured before building, and the model is compared from the photo's own camera.
- SketchUp's helpers weld steel frames more reliably, and Boom's check no longer counts a welded frame as a fastener.

### Released in r39: the MCP hub, and the AI app's own tools first

- **MCP hub:** an app's MCP (SketchUp built in; Blender and others imported or added) is added to Boom once, and every AI app on Boom can use it with no setup in each. Boom opens the app with its MCP on and checks for conflicts every time.
- **Much faster SketchUp work:** scripts run through its MCP and return the result or the failing line at once, with tested helpers (tubes, rings, welds, scenes, saving). The Ruby Console is never needed.
- **The AI app's own tools first:** when the AI app has its own tools (for example Codex), it uses them; Boom brings know-how, the apps' MCP, checks and approvals.
- **Files where you said:** no folder list to set up; if you don't say where, the AI asks. Boom still never touches Windows, programs, other apps' settings, its own data or secret files.
- **Know-how says how to open every app ready:** how to open it, how to work in it, where its menus are, and what never to do.
- The task card shows each step's time from Boom's own clock.

### Released in r38: Boom checks the work itself and says what it saw

- Boom checks SketchUp models itself: overlapping parts, loose parts, fasteners that hold nothing, and the cut list from the model.
- Buildable work is not done until Boom's check passes.
- The task card shows what Boom itself saw last, and when ChatGPT is thinking or writing.

### Released in r37: asking before the work, for real

- The work does not start, and SketchUp or Blender does not open, until your own answers settle the questions it needs. The AI cannot guess them for you.
- You can answer "up to you" or drop the work. Work with no questions runs as usual.
- SketchUp screenshots are no longer blank white.

### Released in r36: know-how for every task, asking only what is unclear, apps found on every PC

- The AI checks know-how at the start of every task, not only 3D, and takes what fits the kind of work.
- It asks only what you have not said clearly. It does not ask again what you said clearly, may ask what you said unclearly, and asks before starting what you did not say.
- SketchUp opens with its MCP started in one step, when the MCP Server for SketchUp extension is installed.
- Boom finds apps on your PC, including other drives, and remembers where each app was opened from.

### Now: more AI apps on Boom, and the DeepSeek Harness

**v0.6.0 (major update): DeepSeek Harness capabilities rebuilt in Boom, one model**
1. **Code mode, background jobs, the loop guard and big results:** released in r49.
2. **Read before editing, what each task changed, a confined terminal and searching earlier work:** released in r51.
3. Next: code navigation by structure (find a function and where it is used; an optional package) and an API mode for those who give their own key.

Tested on ChatGPT, Codex, Claude and WorkBuddy with the same work, before and after.

### After that

1. **Know-how for art:** anime, black and white, watercolour, colour, illustration and line art.
2. **Know-how for coding, QA and design:** built into the AI's workflow, so it finds the real problem first, then chooses, designs and fixes correctly.
3. **Coding with one model:** the ChatGPT you are chatting with does the work through Boom, with no second model to pay for. Tools that do several steps in one call cut the round-trips.
4. **Still more AI apps:** Grok or a local LLM. Several can be connected at once, and every record says which AI asked.
6. **AIs working together on your PC:** AIs consult, review and hand work to each other (for example, GPT plans, Claude reviews and Gemini executes) through each vendor's own app on your existing account.

### Before v0.5.0

A code-signed installer, secure storage for secrets, and a full install test on a clean PC through restart.
