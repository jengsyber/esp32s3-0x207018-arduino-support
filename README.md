# ESP32-S3 N16R8 / XMC 0x207018 — Arduino IDE support

แพ็กเกจนี้ช่วยให้บอร์ด ESP32-S3 N16R8 บางล็อตที่ใช้ SPI flash ของ XMC และรายงาน JEDEC ID เป็น `0x207018` สามารถใช้งานกับ Arduino IDE ได้ตามปกติ

## ทำไมต้องติดตั้งไฟล์นี้

บอร์ดบางตัวมีชิป Flash ที่ระบุรหัสผู้ผลิต/รุ่นเป็น `0x20 0x70 0x18` แต่ bootloader มาตรฐานของ ESP32 Arduino core บางรุ่นยังไม่ยอมรับรหัส XMC นี้ จึงอาจเห็นข้อความประมาณนี้ตอนเปิดเครื่อง:

```text
bootloader_flash: XMC flash startup fail
boot.esp32s3: failed when running XMC startup flow, reboot!
```

อาการคือบอร์ดรีบูตวน, อัปโหลดไม่ผ่าน หรือโปรแกรมที่อัปโหลดแล้วไม่เริ่มทำงาน แพ็กเกจนี้ติดตั้ง bootloader ที่ปรับให้รองรับ `0x207018` โดยเฉพาะ จึงไม่ใช่ไดรเวอร์ USB และไม่ใช่ไฟล์สำหรับบอร์ด ESP32 ทุกรุ่น

## ก่อนเริ่ม

- ใช้ Windows และติดตั้ง Arduino IDE แล้ว
- ใน Arduino IDE ติดตั้งบอร์ด `esp32 by Espressif Systems`
- ปิด Arduino IDE ให้หมดก่อนติดตั้ง
- แตกไฟล์ ZIP ไปไว้ในโฟลเดอร์ปกติ เช่น Desktop หรือ Downloads
- ใช้กับบอร์ด ESP32-S3 N16R8 ที่มี Flash 16MB และ PSRAM 8MB เป็นหลัก

## วิธีติดตั้ง: `install.bat`

1. แตกไฟล์ `esp32s3_0x207018_arduino_support.zip`
2. ปิด Arduino IDE
3. ดับเบิลคลิก `install.bat`
4. รอให้หน้าต่างแจ้งว่า installation สำเร็จ แล้วกดปุ่มใดก็ได้เพื่อปิด
5. เปิด Arduino IDE ใหม่

สคริปต์จะค้นหา ESP32 Arduino core ที่ติดตั้งอยู่และสำรอง bootloader เดิมเป็นไฟล์ `.stock-backup` ก่อนติดตั้งไฟล์ที่แก้แล้ว หากติดตั้งหลายเวอร์ชัน สคริปต์จะจัดการเวอร์ชันที่พบทั้งหมด

## การตั้งค่า Arduino IDE

เลือกเมนู `Tools` แล้วตั้งค่าอย่างน้อยดังนี้:

| รายการ | ค่า |
|---|---|
| Board | `ESP32S3 Dev Module` |
| Flash Mode | `DIO` |
| Flash Size | `16MB` |
| PSRAM | `OPI PSRAM` |
| Upload Speed | `921600` หรือค่าที่คอมพิวเตอร์เสถียร |
| Erase All Flash Before Sketch Upload | `Disabled` / `Only Sketch` |
| USB CDC On Boot | `Disabled` เมื่อใช้ USB-UART เช่น CH343 |
| USB DFU On Boot | `Disabled` เมื่อใช้ USB-UART เช่น CH343 |

สำคัญ: ให้เลือก `DIO` ไม่ใช่ `OPI 80MHz` สำหรับชุดนี้ แม้บอร์ดจะมี OPI PSRAM ก็ตาม เพราะ Flash ของบอร์ดรุ่นนี้ทำงานผ่านโหมด DIO ส่วน PSRAM ให้เลือก `OPI PSRAM` แยกกัน

## ทดสอบหลังติดตั้ง

1. ต่อบอร์ดและเลือกพอร์ต COM ที่ถูกต้อง
2. เปิดตัวอย่างหรือไฟล์ `esp32_s3_n16r8_serial_test.ino`
3. กด Upload
4. เปิด Serial Monitor ที่ `115200 baud`

ถ้าทำงานถูกต้อง จะเห็นข้อมูลลักษณะนี้:

```text
=== ESP32-S3 N16R8 Serial Test ===
Chip cores: 2
CPU frequency: 240 MHz
Flash size: 16777216 bytes (16 MB)
PSRAM size: 8388608 bytes (8 MB)
uptime=...
```

## หากอัปโหลดไม่ผ่านหรือบูตไม่ขึ้น

- ตรวจว่า Flash Mode เป็น `DIO` และ Flash Size เป็น `16MB`
- ปิด Serial Monitor แล้วลอง Upload ใหม่
- กดปุ่ม `BOOT` ค้างไว้ กด `EN/RESET` หนึ่งครั้ง แล้วปล่อย `BOOT` เมื่อเริ่มอัปโหลด
- ลด Upload Speed เป็น `460800` หรือ `115200`
- ตรวจสาย USB, พอร์ต COM และไดรเวอร์ CH343/USB-UART
- ถ้าเพิ่งอัปเดต ESP32 Arduino core ให้รัน `install.bat` ซ้ำ เพราะการอัปเดตอาจเขียน bootloader มาตรฐานทับไฟล์แพตช์
- หากเลือกค่าอื่นแล้วบอร์ดไม่บูต ให้เปลี่ยนกลับเป็น `DIO`, `16MB`, `OPI PSRAM` แล้วลองใหม่ได้ การตั้งค่าผิดโดยทั่วไปไม่ทำให้บอร์ดเสียถาวร

## การคืนค่า bootloader เดิม

สคริปต์จะเก็บไฟล์เดิมไว้เป็น `.stock-backup` ในโฟลเดอร์ variant ของ Arduino core หากต้องการคืนค่า ให้ปิด Arduino IDE แล้วเปลี่ยนชื่อไฟล์สำรองกลับเป็น `bootloader.bin` จากนั้นเปิด Arduino IDE ใหม่

## ขอบเขตและข้อควรทราบ

- แพตช์นี้ตั้งใจแก้ปัญหา XMC JEDEC ID `0x207018` เท่านั้น ไม่ควรนำไปใช้กับรหัส Flash อื่นโดยไม่ทดสอบ
- เป็น workaround ที่ควรทดสอบกับบอร์ดแต่ละล็อตก่อนจำหน่ายจริง
- หากบอร์ดใช้งานได้อยู่แล้ว ไม่จำเป็นต้องติดตั้งแพ็กเกจนี้
- ไฟล์ `bootloader.bin` สร้างจาก ESP-IDF 5.5.5 โดยเปิดการรองรับ XMC `0x70/0x17..0x20`, Flash 16MB, DIO 40MHz และทดสอบ Upload/Serial Monitor บนบอร์ดจริงแล้ว

## ไฟล์ในแพ็กเกจ

- `install.bat` — วิธีติดตั้งง่ายสำหรับลูกค้า
- `install_arduino_bootloader.ps1` — สคริปต์ติดตั้งและตรวจสอบ SHA-256
- `bootloader.bin` — bootloader ที่แก้แล้ว
- `README.md` — คู่มือฉบับนี้
