# บันทึกการเปลี่ยนแปลง

## 0.46.0
- แก้ "ติดต่อเซิร์ฟเวอร์ GAC ไม่ได้" บนกล่อง Android 13 ลงไป: GAC เปลี่ยนใบรับรองความปลอดภัยเมื่อ 28 ธ.ค. 2026 ไปใช้ผู้ออกรุ่นใหม่ที่ Android รุ่นเก่ายังไม่รู้จัก แอปจึงแนบใบรับรองของผู้ออกรายนั้น (GlobalSign) มาให้ ใช้กับเซิร์ฟเวอร์ GAC เท่านั้น
- ถ้าต่อเซิร์ฟเวอร์ GAC ไม่ได้ แอปจะบอกสาเหตุพร้อมรหัสสั้น ๆ เช่น DNS, TLS หรือ TIMEOUT
- Fixes "Cannot reach the GAC server" on Android 13 and older: on 28 Dec 2026 GAC moved to a certificate from a newer GlobalSign root that older Android does not know, so the app now carries that root, for GAC's servers only. Connection failures also say what broke (DNS, TLS, TIMEOUT...)
- ช่องความเร็วออกแบบใหม่ให้คล้ายเรือนไมล์ของรถจริง: วงแหวนฟ้าขาวมีขีดวิ่งตามความเร็ว ขอบล่างสีฟ้า และตัวเลขทรงเหลี่ยมมน ป้ายจำกัดความเร็วย้ายไปมุมขวาล่างของวง วิ่งเกินป้ายแล้วทั้งวง ขอบล่าง และตัวเลขเปลี่ยนเป็นสีแดง
- The speed panel now looks like the car's own cluster: a blue and white ring with a pointer that follows the speed, a blue foot and rounded-square numerals. The speed limit sign moves to the lower right of the ring; the ring, foot and number turn red over the limit
- ทดสอบด้วยเทสต์อัตโนมัติและภาพจำลองแล้ว แต่ตอนออกรุ่นยังไม่ได้ลองบนกล่องจริง · Checked by automated tests and rendered screens; not yet tried on a real box at release

## 0.45.2
- แบตลูกใหญ่เก็บข้อมูลได้ต่อเนื่องขึ้น: ชาร์จ AC แล้วกล่องหลับกลางทาง แอปจะวัดต่อจากเดิมเมื่อกล่องตื่นและรถยังชาร์จอยู่ เดิมหายไปเกิน 10 นาทีต้องเริ่มวัดใหม่
- ค่าที่ GAC ส่งมาไม่ครบบางครั้ง ไม่ทำให้การวัดถูกตัดกลางคันแล้ว
- เปิดแอปอื่นระหว่างชาร์จ แอปจะพยายามอ่านข้อมูลรถต่อจนชาร์จเสร็จ (ไม่อ่านออกเสียงเตือนช่วงนั้น)
- หน้าสุขภาพแบตบอกว่ากำลังวัดถึงไหน วัดแล้วกี่ครั้ง และการชาร์จครั้งล่าสุดที่ไม่ได้นับวัดได้แค่ช่วงไหน
- Main battery measurements survive the box sleeping during an AC charge, readings with figures missing, and another app being opened while charging. Battery health shows the charge being measured and the last one that did not count

## 0.45.1
- แจ้งเลขเวอร์ชันแอป GAC เป็น 2.0.36 (เดิม 2.0.33) เพราะ GAC ไม่ส่งรหัส SMS ให้เลขเวอร์ชันที่เก่าเกินไป
- ถ้าเคยพิมพ์เลขเวอร์ชันแอป GAC ไว้เองและเก่ากว่าเลขในแอป จะใช้เลขใหม่ให้อัตโนมัติ
- ถ้าล็อกอินแล้วแต่อ่านข้อมูลรถไม่ได้หลายครั้งติดกัน แอปจะบอกสาเหตุ จากเดิมที่ขึ้นแค่ "กำลังรอข้อมูล"
- Presents GAC app version 2.0.36 (was 2.0.33), because GAC refuses to send SMS codes to versions it considers too old. An older version typed by hand no longer overrides it. Repeated failures to read the car now show the reason instead of only "waiting for data"

## 0.45.0
- หน้าสถิติการเดินทางออกแบบใหม่ทั้ง 5 แท็บให้เข้าชุดกับหน้าหลัก: เกจอัตราสิ้นเปลือง รูปรถของคุณกับข้อมูลเที่ยวนี้ และวงค่าชาร์จที่แยกบ้านกับนอกบ้าน
- แท็บภาพรวมสลับเป็นปฏิทินรายเดือนได้: แต่ละวันบอกระยะทาง แตะวันเพื่อดูเที่ยวและการชาร์จของวันนั้น แอปจำมุมมองที่เลือกไว้
- สุขภาพแบตแสดงเป็นเกจ และแรงดันแบต 12V เป็นกราฟเส้น คำอธิบายยาวซ่อนไว้หลังปุ่ม กดเปิดอ่านได้
- The trip statistics pages are redesigned to match the dashboard: a consumption dial, your car with this trip's figures, and charging cost split between home and away. The overview can switch to a monthly calendar; tap a day for its trips and charges. Battery health is a dial, the 12V voltage a line chart

## 0.44.1
- AION i60 มีรูปรถแบบเดียวคือรูป 3D ของรุ่นเอง (เปิดประตู ฝาท้าย และไฟได้) เอาตัวเลือกรูปวาดมุมบนออกสำหรับรุ่นนี้
- The i60 shows only its own 3D picture; the top-view drawing is no longer offered for it

## 0.44.0
- เลือกรุ่นรถได้ในการตั้งค่า: อัตโนมัติตามบัญชี GAC, AION Y Plus, AION V หรือ AION i60
- AION V มีรูปรถ 3D ของรุ่นเอง 4 มุม (ด้านหน้า หน้าอีกฝั่ง ด้านข้าง ด้านหลัง) ประตูและฝาท้ายเปิดตามรถจริง และสีรถที่ขายในไทย 5 สี
- AION V และ i60 มีเซนเซอร์ลมยาง: แสดงค่าลมยางทั้ง 4 ล้อ (psi) รอบรูปรถ ล้อที่อ่อนเป็นช่องสีส้มหรือแดง พร้อมเตือนในแถบแจ้งเตือนและตอบด้วยเสียงได้
- ขนาดแบตตามรุ่น (Y Plus 63.2, V 75.2, i60 77.6 kWh) ใช้คิดค่าไฟและสุขภาพแบต ถ้าเคยแก้ค่าเองจะคงค่าของคุณไว้
- AION i60 มีรูป 3D ของรุ่นเอง 4 มุม ประตูและฝาท้ายเปิดตามรถจริง ไฟหน้าสว่างตามไฟรถ และสีรถ 4 สี
- เปลี่ยนชื่อแอปเป็น GAC AION (รองรับหลายรุ่นแล้ว) ไฟล์ติดตั้งชื่อ GAC-AION-vX.Y.Z.apk
- Pick the car model in Settings (automatic, Y Plus, V or i60); the V and i60 get their own 3D pictures and colours, and V and i60 show tyre pressures
## 0.43.4
- แผนที่หมุนตามทิศที่รถวิ่ง ให้ทางข้างหน้าอยู่ด้านบนจอเสมอ ลูกศรรถชี้ขึ้นตลอด เมื่อรถหยุดแผนที่จะค้างทิศเดิมไว้ ถ้าเลื่อนแผนที่เองจะหยุดหมุนจนกดกลับมาที่รถ
- The map turns with the car so the way ahead is always at the top (heading up)

## 0.43.3
- การชาร์จที่กล่องดับและเปิดใหม่ระหว่างทาง (ล็อกรถแล้วกล่องหลับ เดินผ่านพร้อมกุญแจแล้วกล่องตื่น) นับเป็นการชาร์จครั้งเดียว จำนวนครั้งตรงจริง และไม่ทิ้งช่วงเล็ก ๆ
- ช่วงที่รุ่นก่อนตัดแยกไว้ในบันทึกเดิม ถูกรวมกลับเป็นครั้งเดียวให้อัตโนมัติ
- A charge with the box sleeping and waking in the middle now counts as one; pieces logged apart before are joined

## 0.43.2
- สุขภาพแบตไม่ค้างที่ 100% แล้ว: รถรายงานไฟที่หัวชาร์จจ่าย ซึ่งรวมไฟที่สูญเสียระหว่างชาร์จ (ราว 14% จากที่วัดได้) จึงได้ค่าเกิน 63.2 kWh ตอนนี้เทียบกับ 3 ครั้งแรกที่วัด และไม่ตัดที่ 100% ถ้าแบตเสื่อมจะเห็น % ลดลง
- แสดงไฟจากหัวชาร์จต่อแบตเต็ม % ที่สูญเสีย และแต่ละครั้งเป็น AC หรือ DC
- Battery health no longer sticks at 100%: it is measured against the first charges, uncapped, with the charging loss and AC/DC shown

## 0.43.1
- ชาร์จตอนกล่องเปิดอยู่ (เช่นนั่งรอในรถที่ตู้ชาร์จ DC) ถูกนับเป็นการชาร์จแล้ว และแยกเที่ยวก่อนกับหลังชาร์จออกจากกัน เดิมทั้งเที่ยวและการชาร์จนั้นไม่ถูกคิดเงินเลย
- ค่าไฟต่อเที่ยวและต้นทุนต่อกิโลเมตรรวมไฟที่สูญเสียระหว่างชาร์จราว 10% ให้ตรงกับค่าไฟเดือนนี้
- มิเตอร์ TOU: เที่ยวที่ยังไม่รู้ว่าชาร์จจากไหน คิดราคา Off-Peak ของบ้าน (เดิมคิด On-Peak ซึ่งแพงเกินจริง)
- Charging seen with the box on is now counted and splits the drive; trip costs include charging losses; TOU trips with no known charge use the night rate

## 0.43.0
- เลือกมุมมองรถ 3D ได้ 4 มุมในหน้าตั้งค่า: ด้านหน้า อีกฝั่ง ด้านข้าง และด้านหลัง ทุกมุมเปิดประตูและฝาท้ายตามรถจริง เปลี่ยนสีรถได้ ไฟหน้าเปิดปิดตามรถ และล้อหมุนตอนขับ
- Choose the 3D car's view under Settings: front, other side, side or rear. Every view shows open doors, takes the body colour, follows the lights and turns its wheels
- ใส่เครดิตผู้สร้างโมเดล 3D ตามไลเซนส์ CC BY / Credit for the 3D model's author, as its CC BY licence asks

## 0.42.1
- แก้แอปปิดตัวเองตอนเปิดแท็บสุขภาพแบต: กราฟแบต 12V พังเมื่อมีค่าตอนจอดตั้งแต่ 13 V ขึ้นไป
- ค่าเกิน 13.2 V ตอนรถดับ (รถยังชาร์จแบต 12V อยู่) ไม่นับเป็นค่าตอนจอดแล้ว
- Fixed a crash opening Battery health when a parked 12V reading was 13 V or more

## 0.42.0
- สุขภาพแบตลูกใหญ่ (ประมาณ): วัดพลังงานที่ชาร์จเข้าเทียบกับ % ที่เพิ่ม แล้วคิดเป็นความจุและ % สุขภาพแบต ดูได้ในหน้าสถิติ แท็บ "สุขภาพแบต"
- ระยะวิ่งได้จริง: คิดจากการขับ 30 วันล่าสุดว่าแบต 1% วิ่งได้กี่กิโลเมตร แสดงบนหน้าหลักคู่กับระยะที่รถบอก
- Main battery health estimated from measured charges, and a real-range figure learnt from the last 30 days of driving

## 0.41.3
- แบตวูบตอนจอดรถถูกบันทึกแล้ว: เดิมจับเฉพาะที่ลดลงภายใน 30 นาที ตอนนี้ถ้ารู้เลขไมล์ทั้งสองครั้ง จะเทียบได้ไม่ว่าจอดนานแค่ไหน รวมถึงตอนกลับมาเสียบชาร์จแล้วเพิ่งเห็นว่า % ลดลง
- Battery drops while parked are now logged, including one first seen when charging starts

## 0.41.2
- แก้แอปค้าง ("ไม่ตอบสนอง") ตอนพิมพ์ค่าไฟในหน้าค่าไฟและตั้งค่า: เดิมทุกครั้งที่กดตัวเลข แอปบันทึกค่าทั้งหมดพร้อมเขียนบันทึกการเดินทางและแบตทั้งก้อนลงเครื่องใหม่ ตอนนี้บันทึกครั้งเดียวเมื่อหยุดพิมพ์หรือปิดหน้า และแยกบันทึกขนาดใหญ่ไปเก็บอีกไฟล์
- Typing a price no longer stalls the app: settings are saved once typing pauses, and the large logs live in their own file

## 0.41.1
- แก้หลุดล็อกอิน GAC: ตอนกล่องเพิ่งเปิด ถ้าระบบเก็บกุญแจของ Android ยังไม่พร้อม แอปจะรออ่านการล็อกอินที่บันทึกไว้ใหม่แทนการให้ล็อกอินใหม่ และจะไม่สร้างกุญแจใหม่ทับจนการล็อกอินเดิมอ่านไม่ได้
- ต่ออายุบัญชี GAC ทุก 6 ชั่วโมงระหว่างที่กล่องเปิด เพื่อให้หลังจอดรถข้ามคืนยังต่อการล็อกอินได้เอง
- ถ้ายังหลุดอีก ข้อความจะบอกสาเหตุ เช่น บัญชีถูกล็อกอินจากแอป GAC ในมือถือ
- กราฟระยะทางรายวันแสดงตัวเลขทุกวัน
- Sign-in kept across box start-up (Keystore not ready), account token refreshed every 6 h, the reason shown when a sign-in ends; daily distances labelled on every day

## 0.41.0
- เฝ้าดูแบต 12V: เก็บแรงดันตอนจอดรถทุกวัน แล้วบอกว่า "ปกติ" "เริ่มอ่อน" หรือ "ควรเปลี่ยน" พร้อมกราฟ 30 วัน ในหน้าสถิติ แท็บ "แบต 12V"
- ตรวจด้วยว่าตอนรถเปิด รถชาร์จแบต 12V ได้ปกติไหม และขึ้นข้อความเตือนเมื่อแบตเริ่มอ่อนหรือควรเปลี่ยน
- 12V battery monitor: daily resting voltage, a healthy / weak / replace verdict with a 30-day chart, and a charging-system check

## 0.40.1
- แก้ "ค่าไฟเดือนนี้" ให้ตรงกับที่จ่ายจริงขึ้น: คิดจากการชาร์จของเดือนนี้ รวมพลังงานที่สูญเสียระหว่างชาร์จราว 10% แทนการคิดจากพลังงานที่ใช้ขับ (ถ้ายังไม่พบการชาร์จในเดือนนี้ จะประมาณจากการขับ)
- % แบตที่ GAC ส่งมาช้าตอนดับรถ นับรวมเข้ากับเที่ยวนั้น ทำให้ค่าไฟต่อเที่ยวและต้นทุนต่อกิโลเมตรไม่ต่ำเกินจริง
- แจ้งเตือนเวอร์ชันใหม่ไม่หายแล้ว: ตรวจทุกชั่วโมงและทุกครั้งที่กลับมาหน้าแดชบอร์ด (เดิมตรวจ 12 ชั่วโมงครั้ง และนาฬิกาหยุดตอนกล่องหลับ) เมื่อพบเวอร์ชันใหม่จะขึ้นข้อความบอกบนหน้าจอด้วย
- "Electricity this month" now comes from this month's charges, including about 10% charging losses; late battery figures count toward the drive they belong to; new versions are checked hourly and whenever the dashboard returns, and announced on screen

## 0.40.0
- บันทึกอาการแบตวูบ: เมื่อ % แบตลดลงตั้งแต่ 3% ภายใน 30 นาที มากกว่าที่ระยะทางอธิบายได้ แอปจะบันทึกพร้อมข้อมูลก่อนและหลังเกิด (ความเร็ว อุณหภูมิแบต อุณหภูมินอกรถ แบต 12V ตำแหน่ง) ดูได้ในหน้าสถิติ แท็บ "แบตวูบ" และส่งออกเป็นไฟล์ให้ศูนย์บริการได้ แบตที่เด้งกลับขึ้นเองโดยไม่ชาร์จก็บันทึกด้วย
- Battery drop log: sudden falls (and rebounds without charging) are recorded with the conditions around them, shown in a new tab and exportable for a service centre

## 0.39.0
- ปุ่ม "หน้าจอรถ" ที่แถบบน กดแล้วกลับไปหน้าจอของรถ ผ่านแอป Exit ของกล่อง (แสดงเฉพาะกล่องที่มีแอป Exit)
- A "Car screen" button in the top bar returns to the car's own screen through the box's Exit app, on boxes that have one

## 0.38.1
- แก้ระยะทางแต่ละเที่ยวน้อยกว่าที่วิ่งจริง: เมื่อ GAC ส่งเลขไมล์ค้าง (รถขึ้นว่าออฟไลน์) แอปใช้ระยะจาก GPS ของกล่องแทน และระยะที่เลขไมล์มาอัปเดตทีหลังตอนดับรถ จะนับรวมเข้ากับเที่ยวนั้น
- Fixed trips counting less distance than driven: a stale GAC odometer now falls back to the box's GPS, and odometer that catches up after switching off is added to the drive it belongs to

## 0.38.0
- หน้าสถิติการเดินทางใหม่ แบ่งเป็น 3 แท็บ: ภาพรวม (ตัวเลขหลัก กราฟ 14 วัน และเที่ยวล่าสุด), ประวัติ (การเดินทางและการชาร์จทั้งหมด) และค่าไฟและตั้งค่า
- Redesigned trip statistics with three tabs: overview, history, and prices and settings

## 0.37.0
- สถานะ GPS บอกสาเหตุชัดขึ้น: "กล่องนี้ไม่มี GPS", "ตำแหน่งของเครื่องปิดอยู่" (มีปุ่มเปิดตั้งค่า) หรือหาสัญญาณไม่เจอนานเกิน 5 นาที พร้อมคำแนะนำ
- กล่องที่ไม่มี GPS หรือยังหาสัญญาณไม่เจอ ใช้ตำแหน่งจาก Wi‑Fi/เครือข่ายมือถือแทนสำหรับแผนที่และตำแหน่งบ้าน (ความเร็วและป้ายจำกัดความเร็วยังใช้ GPS จริงเท่านั้น)
- The GPS status now tells a box without GPS, a location switch that is off (with a settings button) and a long search apart
- Boxes without GPS fall back to Wi‑Fi/network location for the map; speed and speed limits still need real GPS

## 0.36.0
- ปักหมุดแอปได้ 8 แอป (จากเดิม 6)
- กดค้างที่แอปในแถบล่างโดยไม่ลาก จะมีปุ่ม × ขึ้นที่แต่ละแอป กดเพื่อเอาออกจากหมุด (กดค้างแล้วลากยังใช้สลับตำแหน่งได้เหมือนเดิม) ส่วนการปักเพิ่ม กดค้างที่แอปในหน้ารวมแอป
- ถ้าปักครบ 8 แล้ว แอปจะบอกให้เอาออกก่อน แทนที่จะลบแอปเก่าทิ้งเอง
- Up to 8 pinned apps; press and hold one in the bottom bar to show remove marks, and pinning a ninth asks you to remove one first

## 0.35.1
- แก้เปลี่ยนสีรถแล้วรูปไม่เปลี่ยนทันที ต้องออกแล้วเข้าแอปใหม่ (เจอบนกล่อง Carlinkit)
- Fixed the car picture keeping its old colour until the app was reopened

## 0.35.0
- ค่าชาร์จแยกที่บ้านกับนอกบ้าน: ที่บ้านเลือกได้ว่าเป็นมิเตอร์ปกติ (ค่าเริ่มต้น 4.64 บาท/หน่วย) หรือมิเตอร์ TOU (6.33 / 2.95 บาท) นอกบ้านใช้ราคา PTT EV Station (7.9 / 6.6 บาท) แก้ได้ทุกช่อง
- แอปเดาว่าชาร์จที่ไหนจากตำแหน่งบ้าน (กด "ตั้งที่นี่เป็นบ้าน" ในหน้าสถิติ) หรือจากความเร็วการชาร์จ และกดที่ป้าย บ้าน/นอกบ้าน ของแต่ละครั้งเพื่อแก้ได้
- Home and away charging priced separately: home on a normal meter (4.64 THB/kWh) or a TOU meter (6.33 / 2.95), away at PTT EV Station (7.9 / 6.6); all editable
- Where each charge happened is guessed from your home location or the charging speed, and can be corrected with a tap

## 0.34.0
- อัปเดตแอปได้ในปุ่มเดียว: กด "อัปเดต" ในตั้งค่า แอปดาวน์โหลดเองแล้วเปิดหน้าติดตั้งของ Android (ครั้งแรก Android จะให้อนุญาตแอปนี้ติดตั้งแอปก่อน)
- ค่าไฟแยก On-Peak 7.9 และ Off-Peak 6.6 บาท/kWh (ราคา PTT EV Station PluZ แก้ได้ทั้งคู่) แต่ละเที่ยวคิดตามช่วงเวลาของการชาร์จก่อนหน้า และรายการชาร์จบอกช่วงเวลากับค่าไฟ
- One-button update: press "Update" in Settings and the app downloads the new version and opens Android's installer
- Separate On-Peak (7.9) and Off-Peak (6.6 THB/kWh) prices; each trip is priced by the period of the charge before it

## 0.33.5
- แก้แอปค้างเป็นพักๆ บนกล่องสเปกต่ำ: ย้ายงานหนัก (อ่านข้อมูลป้ายความเร็ว ระบายสีรถ) ออกจากหน้าจอหลัก และเปิด "ลดเอฟเฟกต์" ให้เองบนกล่องที่แรมน้อยหรือคอร์น้อย
- Fixed intermittent stalls on slower boxes: heavy work moved off the main thread, and fewer effects by default on low-memory boxes

## 0.33.4
- เอาลูกศรปรับอุณหภูมิออก แสดงเฉพาะอุณหภูมิที่แอร์รถตั้งไว้
- Removed the temperature arrows; the row now only shows the temperature the car's A/C is set to

## 0.33.3
- ตอนรถเปิดอยู่ ปุ่มปรับอุณหภูมิไม่ส่งคำสั่งแล้ว เพราะ GAC รับคำสั่งแอร์จากระยะไกลเฉพาะตอนดับเครื่องและล็อกรถ ค่าที่ตั้งจะใช้ตอนสั่งเปิดแอร์ครั้งหน้า
- While the car is on, the temperature arrows no longer send a command (GAC takes remote A/C commands only with the car off and locked); the value is kept for the next remote start

## 0.33.2
- แก้ปรับอุณหภูมิแอร์ไม่ได้เมื่อรถยังทำคำสั่งก่อนหน้าไม่เสร็จ: แอปรอแล้วส่งค่าล่าสุดให้เอง และลองใหม่เมื่อรถยังไม่ว่าง
- Fixed A/C temperature changes refused with "another vehicle operation not complete": the app now waits for the car and sends the latest setting

## 0.33.1
- เอาช่อง PM2.5 ออก เพราะ Aion Y Plus ไม่มีเซนเซอร์ PM2.5 (มีแค่แผ่นกรอง)
- Removed the PM2.5 reading: the Aion Y Plus has a PM2.5 filter but no sensor

## 0.33.0
- เลือกสีรูปรถ 3 มิติได้ 7 สีตามที่ขายในไทย ในตั้งค่า
- Choose the 3D car picture's colour from the seven colours sold in Thailand, under Settings
- ค่าไฟเริ่มต้นในหน้าสถิติการเดินทางเป็นราคา PTT EV Station PluZ (DC On-Peak 7.9 บาท/kWh)
- Default electricity price on the trip page is PTT EV Station PluZ DC On-Peak (7.9 THB/kWh)

## 0.32.0
- แจ้งเตือนเมื่อมีเวอร์ชันใหม่: จุดที่รูปเฟือง และปุ่มดาวน์โหลดในตั้งค่า
- Notice when a newer version is available, with a download button in Settings

## 0.31.0
- สั่งด้วยเสียงได้ทั้งภาษาไทยและอังกฤษ
- Voice commands in English as well as Thai

## 0.30.0
- เลือกภาษาแสดงผลไทยหรืออังกฤษได้ในตั้งค่า
- Display language: Thai or English, under Settings

## 0.29.0
- ปุ่มเปิดปิดหลังคาในแถวควบคุม และสั่งด้วยเสียงได้

## 0.28.0
- ล้อของรูปรถหมุนขณะรถวิ่ง เร็วขึ้นตามความเร็ว
- ไฟหน้าของรูปรถดับและสว่างตามไฟจริงของรถ
- ค้นหาสถานที่ในแผนที่หาเจอง่ายขึ้น และวางพิกัดได้

## 0.27.0
- ลากสลับตำแหน่งแอปที่ปักหมุดได้
- ตัวเลขอุณหภูมิแอร์เริ่มจากค่าที่แอร์รถตั้งไว้
