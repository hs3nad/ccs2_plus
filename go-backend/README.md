# go-backend

Backend CCS-2PLUS PRO ภาษา Go ให้บริการ REST/SSE และจัดเก็บข้อมูลด้วย SQLite; main.go โหลดค่าตั้ง room map, store, รายงาน และเลือก transport ของระบบ

[ภาพรวม ccs2_plus](../README.md) · [สารบัญโปรเจคย่อย](../README_SUBPROJECTS.md)

## ไฟล์หลัก

| ไฟล์ | ใช้ตรวจอะไร |
|---|---|
| [main.go](main.go) | ซอร์สสำหรับตรวจพฤติกรรมและลำดับการทำงาน |
| [go.mod](go.mod) | ค่าตั้งเครื่องมือและ dependencies/build |

## Runtime และเครื่องมือ

ค่าที่บันทึกในไฟล์โครงการ (อาจมีหลาย configuration):

| รายการ | ค่า | หลักฐาน |
|---|---|---|
| module | `ccs2plus/go-backend` | [go.mod](go.mod) |
| go | `1.23.0` | [go.mod](go.mod) |
| toolchain | `go1.23.8` | [go.mod](go.mod) |

## จุดเริ่มอ่านพฤติกรรม

พบชื่อฟังก์ชันในซอร์สที่ใช้ไล่ตรวจงาน: `main`. การพบชื่อฟังก์ชันยังไม่ยืนยันว่าเรียกใช้งานทุกเส้นทางหรือเปิดทุกเงื่อนไขคอมไพล์

## ค่าตั้งและระบบที่เชื่อมต่อ

ค่าตั้งอ่านจาก [internal/config/app.go](internal/config/app.go) ผ่าน command-line flags:

| Flag | หน้าที่ / ค่าเริ่มต้นที่พบ |
|---|---|
| `-listen` | HTTP listen address: `:8080` |
| `-roommap` | ตำแหน่ง room mapping JSON; มี [roommap.example.json](roommap.example.json) ให้ศึกษา schema |
| `-serial` | อุปกรณ์ USB-RS485; เมื่อไม่ระบุ main.go ใช้ MemoryWriter |
| `-baud` | baud rate ของ serial: `9600` |
| `-write-delay-ms` | ระยะห่างการเขียนเฟรม: `30` มิลลิวินาที |
| `-db-path` | SQLite: `./data/ccs2plus.db` |
| `-export-dir` | โฟลเดอร์รายงาน Excel: `./exports` |
| `-export-timezone` | เขตเวลารายงาน: `Asia/Bangkok` |
| `-dashboard-dir` | โฟลเดอร์ Flutter web assets ที่ build แล้ว |
| `-gdrive-credentials`, `-gdrive-folder-id` | ไฟล์ credentials และปลายทางอัปโหลดรายงาน; ไม่ใส่ค่าลับจริงใน README |

ข้อมูลใน [data/](data) ใช้กับบริการฝั่ง backend ให้ตรวจสิทธิ์เขียนและแผนสำรอง SQLite ก่อนใช้งานจริง อ่านสัญญา API ที่ [docs/api_contract.md](../docs/api_contract.md) และลำดับสถานะห้องที่ [docs/state_machine.md](../docs/state_machine.md)

## วิธีเตรียมและ build

คำสั่งต่อไปนี้ใช้จากโฟลเดอร์ที่มี README นี้ และยังไม่ได้รันยืนยันในรอบจัดทำเอกสาร

รันจากโฟลเดอร์ module นี้ด้วย Go ตามค่าที่ระบุใน `go.mod`:

```bash
go test -buildvcs=false ./...
go build -buildvcs=false ./...
```

ตรวจค่าตั้งของบริการก่อนใช้ `go run .` คำสั่งทดสอบข้างต้นเป็นวิธีตรวจที่เสนอ ยังไม่ได้รันในงานเอกสารครั้งนี้

## สถานะและสิ่งที่ต้องยืนยัน

- ตรวจข้อมูลจากไฟล์เมื่อ 10 ตุลาคม 2026; ยังไม่ได้ build/flash หรือทดสอบพฤติกรรมกับฮาร์ดแวร์ในรอบนี้
- ยืนยัน runtime, dependencies, endpoint และระบบภายนอกที่ต้องใช้ก่อนรันจริง
- บันทึกเวอร์ชันเครื่องมือ คำสั่งที่ผ่าน และผลทดสอบร่วมกับบริการหรืออุปกรณ์คู่เมื่อยืนยันแล้ว
