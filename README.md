# ccs2_plus

ระบบ CCS-2PLUS PRO สำหรับจัดการสถานะห้อง งาน front office/cashier และงานพนักงาน ประกอบด้วย Go backend และแอป Flutter สามชุด เชื่อมผ่าน REST และ Server-Sent Events (SSE)

## ขอบเขตและจุดเริ่มต้น

go-backend/main.go เปิด SQLite store และมีทางเลือก serial transport แล้ว ขณะที่ CONTEXT.md บางส่วนยังระบุ state ในหน่วยความจำ ให้เทียบเอกสารกับ implementation ปัจจุบันก่อนเปลี่ยนพฤติกรรม

## โครงสร้างสำคัญ

รายการระดับรากที่ใช้ค้นงาน (ไม่แสดง metadata, cache และไฟล์ชั่วคราว):

| ตำแหน่ง | หน้าที่ |
|---|---|
| [AMP_V2D.C](AMP_V2D.C) | ซอร์สระบบเดิมสำหรับอ้างอิง |
| [CCS-2PLUS_PRO_Presentation.pptx](CCS-2PLUS_PRO_Presentation.pptx) | เอกสารนำเสนอ |
| [CONTEXT.md](CONTEXT.md) | เอกสารข้อความ |
| [ChatGPT Image 19_12_55.png](ChatGPT%20Image%2019_12_55.png) | ภาพประกอบ |
| [ChatGPT Image 19_13_23.png](ChatGPT%20Image%2019_13_23.png) | ภาพประกอบ |
| [ChatGPT Image 19_13_29.png](ChatGPT%20Image%2019_13_29.png) | ภาพประกอบ |
| [ChatGPT Image 19_13_40.png](ChatGPT%20Image%2019_13_40.png) | ภาพประกอบ |
| [ChatGPT Image 19_13_45.png](ChatGPT%20Image%2019_13_45.png) | ภาพประกอบ |
| [ChatGPT Image 19_14_03.png](ChatGPT%20Image%2019_14_03.png) | ภาพประกอบ |
| [bin/](bin/) | ไฟล์โปรแกรมหรือผลลัพธ์ build ที่เก็บไว้ |
| [boards/](boards/) | แผนและข้อมูล deployment ตามบอร์ด |
| [docs/](docs/) | เอกสารประกอบระบบ |
| [flutter-cashier/](flutter-cashier/) | แอป cashier |
| [flutter-dashboard/](flutter-dashboard/) | แอป dashboard/front office |
| [flutter-handheld/](flutter-handheld/) | แอปสำหรับพนักงาน |
| [frpc/](frpc/) | ค่าตั้งและชุดงาน tunnel |
| [go-backend/](go-backend/) | บริการ Go, REST/SSE, SQLite และ logic ของระบบ |
| [scripts/](scripts/) | สคริปต์ช่วยงาน; อ่านค่าตั้งก่อนเรียก |

## ซอร์สที่ใช้เริ่มอ่าน

ตัวอย่างไฟล์ที่ตรวจพบในชุดงานนี้:

- [AMP_V2D.C](AMP_V2D.C)
- [go-backend/main.go](go-backend/main.go)
- [go-backend/cmd/mock-scenario/main.go](go-backend/cmd/mock-scenario/main.go)

## การเปิดใช้งานและเครื่องมือ

### Flutter

เลือกโฟลเดอร์แอปที่มี `pubspec.yaml` แล้วใช้ Flutter SDK ที่ตรงกับข้อกำหนดในไฟล์นั้น:

- [flutter-cashier/pubspec.yaml](flutter-cashier/pubspec.yaml)
- [flutter-dashboard/pubspec.yaml](flutter-dashboard/pubspec.yaml)
- [flutter-handheld/pubspec.yaml](flutter-handheld/pubspec.yaml)

ตัวอย่างตรวจแอปจากโฟลเดอร์ README นี้:

```bash
cd flutter-cashier
flutter pub get
flutter analyze
```

ก่อน `flutter run` ให้ตั้ง backend endpoint และเลือก device ที่แอปรองรับตาม README ของแอป

### Go backend

ไฟล์ [go-backend/go.mod](go-backend/go.mod) ระบุ Go 1.23.0 (toolchain go1.23.8) เริ่มตรวจ build/test ใน module นี้:

```bash
cd go-backend
go test -buildvcs=false ./...
go build -buildvcs=false ./...
```

การรันบริการให้ตรวจค่าตั้งใน [go-backend/internal/config](go-backend/internal/config) ก่อน แล้วใช้ `go run .` จาก `go-backend/` ส่วน `boards/` และ `frpc/` ใช้สำหรับ deployment ตามสภาพแวดล้อม

## เอกสารอ่านต่อ

- [docs/current_architecture.md](docs/current_architecture.md)
- [docs/api_contract.md](docs/api_contract.md)
- [docs/state_machine.md](docs/state_machine.md)
- [docs/db_model.md](docs/db_model.md)
- [CONTEXT.md](CONTEXT.md)
- [boards/README.md](boards/README.md)
- [boards/lyra/README.md](boards/lyra/README.md)
- [boards/raspi1/README.md](boards/raspi1/README.md)
- [flutter-cashier/README.md](flutter-cashier/README.md)

## สถานะเอกสาร

จัดทำจากโครงสร้างไฟล์ ซอร์สตัวอย่าง และค่าตั้งที่ตรวจพบเมื่อ 10 ตุลาคม 2026 การเพิ่ม README ครั้งนี้ไม่ได้รัน build, deploy หรือทดสอบกับอุปกรณ์จริง จึงใช้เป็นคู่มือเริ่มค้นงาน ไม่ใช่ผลรับรองรุ่นพร้อมใช้งาน

## สารบัญโปรเจคย่อย

ดู [รายการโปรเจคย่อยและ README](README_SUBPROJECTS.md) สำหรับไฟล์โครงการที่ตรวจพบในกลุ่มนี้ พร้อม [ผลสำรวจและข้อจำกัดของข้อมูล](../README_COVERAGE.md)

<!-- WORK-INDEX:START -->
## สารบัญอัตโนมัติ

ส่วนนี้อัปเดตจากโฟลเดอร์จริงโดย `update_indexes.py`

- [สารบัญโฟลเดอร์ย่อยที่มี README](README_SUBPROJECTS.md)
<!-- WORK-INDEX:END -->
