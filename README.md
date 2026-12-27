# GAC AION Dashboard

แอป Android สำหรับกล่อง AI Box ในรถ (ทดสอบกับ Ottocast P3, Android 12 จอแนวนอน) ใช้เป็นหน้าโฮมของกล่อง
แสดงข้อมูลรถ GAC AION (Y Plus, V, i60) แบบสด และสั่งรถผ่าน cloud ของแอป GAC

*An Android home screen for in-car AI boxes that shows live data from a GAC AION (Y Plus, V or i60) and sends remote commands through GAC's cloud. Thai and English. See [English summary](#english-summary).*

> **ไม่ใช่แอปทางการของ GAC** แอปนี้ใช้ API ที่ GAC ไม่ได้เปิดให้ใช้อย่างเป็นทางการ อาจใช้ไม่ได้ทันทีถ้า GAC เปลี่ยนระบบ
> และอาจขัดกับเงื่อนไขการใช้งานของ GAC ใช้กับรถและบัญชีของคุณเองเท่านั้น และรับความเสี่ยงเอง

![หน้าหลักขณะขับ](images/3_dashboard_driving.png)

## ดาวน์โหลด

ไปที่หน้า [Releases](../../releases/latest) แล้วดาวน์โหลดไฟล์ `GAC-AION-vX.Y.Z.apk` ของรุ่นล่าสุด

## ทำอะไรได้

**ข้อมูลรถ**
- ความเร็วจาก GPS ของกล่อง พร้อมป้ายความเร็วจำกัดของถนน
- เปอร์เซ็นต์แบต ระยะวิ่งที่เหลือ สถานะชาร์จและเวลาที่เหลือ
- ล็อก ประตู หน้าต่าง ฝาท้าย แอร์ ไฟ
- อุณหภูมิในรถและนอกรถ อัตราสิ้นเปลือง เลขไมล์ อุณหภูมิแบต แบต 12V
- รูปรถ 3 มิติเปลี่ยนตามจริง: ประตูและฝาท้ายที่เปิดอยู่ ไฟหน้า และล้อหมุนขณะรถวิ่ง เลือกสีรถได้ 7 สีตามที่ขายในไทย

**สั่งรถ** (แถวปุ่มด้านล่าง ทุกคำสั่งถามยืนยันก่อนส่ง)
- เปิดปิดแอร์ (เมื่อรถดับเครื่องและล็อกอยู่ ตามเงื่อนไขของ GAC) และแสดงอุณหภูมิที่แอร์ตั้งไว้
- ล็อก ปลดล็อก (ปิดไว้ตั้งแต่แรก ต้องเปิดในตั้งค่าและใส่ PIN ทุกครั้ง)
- หน้าต่าง หลังคา ฝาท้าย กระพริบไฟ บีบแตร อุ่นแบต

**แผนที่และการเดินทาง**
- แผนที่ OpenStreetMap ค้นหาสถานที่ บันทึกบ้านและที่ทำงาน หาสถานีชาร์จใกล้รถ
- บอกว่าแบตพอถึงจุดหมายหรือไม่ แล้วส่งต่อให้แอปนำทางในกล่อง
- สถิติการเดินทาง ค่าไฟ ระยะทางรายวัน และเตือนบำรุงรักษา

![โหมดกลางคืน](images/19_dashboard_night.png)

**สั่งด้วยเสียง ทั้งไทยและอังกฤษ** (กดปุ่มไมค์ ฟังตามภาษาที่เลือกในตั้งค่า)
- "เปิดแอร์ 24 องศา", "ล็อกรถ", "แบตเหลือเท่าไร", "หาสถานีชาร์จ", "กลับบ้าน"
- "turn the A/C on at 24", "lock the car", "how much battery is left", "find chargers", "go home"
- คำสั่งที่เปิดรถ (ปลดล็อก หน้าต่าง หลังคา ฝาท้าย) ต้องกดยืนยันบนจอเสมอ

**หน้าโฮมของกล่อง**
- แผงแอปทั้งหมด ปักหมุดแอปโปรดได้ 6 แอปและลากสลับตำแหน่งได้
- แผงเพลงและวิดเจ็ต โหมดกลางวันกลางคืน ภาษาไทยและอังกฤษ
- แจ้งเตือนเมื่อมีเวอร์ชันใหม่ (จุดที่รูปเฟือง) และกดอัปเดตได้ในปุ่มเดียวจากตั้งค่า
- ค่าชาร์จแยกที่บ้าน (มิเตอร์ปกติหรือ TOU) และนอกบ้าน (PTT EV Station) ตามเวลาที่ชาร์จ

![สถิติการเดินทาง](images/26_trips.png)

## ติดตั้ง

1. ดาวน์โหลดไฟล์ APK จากหน้า [Releases](../../releases/latest) บนกล่องโดยตรง หรือคัดลอกผ่าน USB
2. เปิดไฟล์ APK บนกล่อง อนุญาต "ติดตั้งแอปที่ไม่รู้จัก" แล้วติดตั้ง
3. เปิดแอป หน้าต้อนรับจะขอสิทธิ์ตำแหน่ง (สำหรับความเร็ว) และไมโครโฟน (สำหรับสั่งด้วยเสียง)
4. ล็อกอินด้วยบัญชีแอป GAC: เบอร์มือถือ จิ๊กซอว์ และรหัส SMS
5. ถ้าต้องการใช้เป็นหน้าโฮม กดปุ่ม Home แล้วเลือก "GAC AION" และ "ทุกครั้ง"

ต้องใช้ Android 8.0 ขึ้นไป และกล่องต้องต่ออินเทอร์เน็ต

## ความปลอดภัยและความเป็นส่วนตัว

- แอปไม่เก็บเบอร์โทรหรือรหัส SMS เก็บเฉพาะ token แบบเข้ารหัสไว้ในกล่อง
- ล็อกอินในกล่องจะทำให้แอป GAC ในมือถือถูกล็อกเอาต์ 1 ครั้ง ล็อกอินมือถือใหม่ได้ตามปกติ
- ปลดล็อกปิดไว้ตั้งแต่แรก และต้องใส่ PIN ทุกครั้ง
- ขณะรถวิ่ง คำสั่งที่เปิดรถจะส่งไม่ได้
- ตำแหน่งรถใช้ในกล่องเท่านั้น การค้นหาสถานที่ส่งเฉพาะคำค้นและพื้นที่โดยประมาณ ส่วนการหาเส้นทางส่งจุดเริ่มและจุดหมาย
- ถ้ากล่องหาย ให้ล็อกอินแอป GAC ในมือถือใหม่เพื่อตัดการเชื่อมต่อเดิม

## ข้อจำกัด

- Aion Y Plus ไม่มีเซนเซอร์ลมยางและเซนเซอร์ PM2.5 (มีแค่แผ่นกรอง) จึงไม่แสดงสองค่านี้
- ข้อมูลจากรถมาตามรอบที่รถส่งขึ้น cloud ไม่ใช่ทุกวินาที
- บางคำสั่ง GAC กำหนดให้รถต้องดับเครื่องและล็อกอยู่ แอปจะแสดงเหตุผลเมื่อรถปฏิเสธ

## English summary

GAC AION Dashboard is an unofficial Android launcher for in-car AI boxes (tested on an Ottocast P3, Android 12, landscape).
It shows live data from a GAC Aion Y Plus (GPS speed, battery, range, charging, doors, climate) and sends remote
commands through GAC's cloud: A/C with temperature and fan level, lock and unlock (PIN protected), windows, roof,
tailgate, lights, horn and battery preheat. It includes an OpenStreetMap panel with place search and nearby chargers,
trip statistics, voice commands in Thai and English, and a display language switch under Settings.

![English](images/31_dashboard_driving_english.png)

Install: download the APK from [Releases](../../releases/latest), open it on the box, allow installing unknown apps,
then sign in with your GAC app account. **Not affiliated with GAC.** It relies on an API GAC has not published,
may stop working at any time, and is for use with your own car and account at your own risk.

## เครดิต

- โปรโตคอลของ GAC พอร์ตมาจาก [gac-connect](https://github.com/wattferry/gac-connect) (MIT)
- แผนที่และข้อมูลสถานที่ © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors ค้นหาโดย Nominatim และ Photon เส้นทางโดย OSRM
- รูปรถ 3D เรนเดอร์จากโมเดล ["GAC Aion Y"](https://sketchfab.com/3d-models/gac-aion-y-5ed12ad3574c46529064875faa11b748) โดย Nieve5677 ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) ปรับวัสดุ ท่าประตู มุมกล้อง และสีรถ
- รูปรถ AION V เรนเดอร์จากโมเดล ["GAC AION V"](https://sketchfab.com/3d-models/gac-aion-v-98f3b76c66974067ae037d095787b75a) โดย GARAGISTA ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) ปรับวัสดุ ท่าประตู มุมกล้อง และสีรถ
- รูปรถ AION i60 เรนเดอร์จากโมเดล ["aion i60"](https://sketchfab.com/3d-models/aion-i60-f68886d2175f4616935990fe53153844) โดย GARAGISTA ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) ปรับวัสดุ ท่าประตู มุมกล้อง และสีรถ
