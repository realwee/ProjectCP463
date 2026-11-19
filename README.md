# SlipGuard

ระบบตรวจสลิปโอนเงินปลอมใน LINE OA + หลังบ้านสรุปรายรับ

## โครงสร้าง

```
backend/              FastAPI (Python)
  app/core/           ค่าตั้งค่า + type ที่ใช้ร่วมกัน (contracts.py)       → วี (contracts)
  app/line/           LINE webhook, ตอบข้อความ ✅⚠️❌, แจ้งเตือนแม่ค้า    → แพรว
  app/vision/         อ่านสลิป L1 precheck / L2 QR / L3 OCR             → บีม
                      จับรูปตัดต่อ L5 + ชุดข้อมูล (datasets/, ml/l5/)     → ชิชา
  app/verify/         L6 ธนาคาร, L7 สลิปซ้ำ/บัญชีผู้รับ/สลิปเก่า,
                      ตาราง slips + shops, verify_slip()                → วี
  app/api/            API สรุปยอด วัน/เดือน/ปี + สลิปล่าสุด, summarize() → แอ๊น
  app/metrics/        จับเวลาแต่ละชั้น timed() + ตาราง p50/p95 (A6)       → แอ๊น
frontend/             Next.js หน้าเว็บสรุปยอดของแม่ค้า (localhost:3000)   → แอ๊น
.github/workflows/    CI รันเทสต์ทุก PR                                  → แอ๊นดูแล
docker-compose.yml    รันทั้งระบบ                                        → บีมดูแล
```

## รัน

ต้องมี Docker Desktop (Compose 2.24 ขึ้นไป) และเปิดค้างไว้

```bash
docker compose up --build
```

- API: http://localhost:8000/docs
- หลังบ้าน: http://localhost:3000
- หยุด: `Ctrl+C` แล้ว `docker compose down` (ข้อมูลใน DB ยังอยู่ ถ้าอยากล้าง DB ใช้ `docker compose down -v`)

ไม่ต้องมีไฟล์ `.env` ก็รันได้ ถ้าจะใส่ LINE token / Slip API key หรือเปลี่ยน port ให้สร้าง `.env` ก่อน (ห้าม commit):

```bash
cp .env.example .env        # Windows (cmd): copy .env.example .env
```

แก้โค้ดใน `backend/` หรือ `frontend/` แล้ว reload เองอัตโนมัติ ไม่ต้อง build ใหม่
ต้อง build ใหม่ (`docker compose up --build`) เมื่อแก้ `requirements.txt` หรือ `package.json`
ถ้าแก้ `package.json` แล้วยังหา package ไม่เจอ ใช้ `docker compose up --build -V`

### รันไม่ขึ้น

| อาการ | แก้ |
|---|---|
| `port is already allocated` / `5432` ชน | เครื่องมี Postgres อยู่แล้ว ใส่ `POSTGRES_PORT=5433` ใน `.env` (ทำนองเดียวกัน `API_PORT`, `FRONTEND_PORT`) |
| `env_file ... must be a string` / `required` ไม่รู้จัก | Docker Compose เก่าเกิน อัปเดต Docker Desktop |
| `Cannot connect to the Docker daemon` | ยังไม่ได้เปิด Docker Desktop |
| แก้โค้ดแล้วไม่ reload | ดู log ว่ามี error ไหม ถ้าไม่มี ลอง `docker compose restart api` |
| หน้าเว็บขึ้น "ยังเชื่อมต่อ API ไม่ได้" | เปิด http://localhost:8000/healthz ดูว่า API ขึ้นไหม แล้วดู `docker compose logs api` |

## รันเทสต์ backend

ใน docker (ไม่ต้องลง Python เอง):

```bash
docker compose run --rm api pytest -q
```

หรือบนเครื่อง:

```bash
cd backend
pip install -r requirements.txt
pytest
```

## รันโดยไม่ใช้ Docker (เครื่องที่ Docker มีปัญหา)

ใช้ฐานข้อมูล SQLite เป็นไฟล์ในเครื่องแทน Postgres (ต้องมี Python 3.12 และ Node 20) · คำสั่งด้านล่างสำหรับ Windows cmd

```bat
:: หน้าต่างที่ 1: API
cd backend
:: ครั้งแรกครั้งเดียว: สร้าง venv + ลง package (ทำใหม่เมื่อแก้ requirements.txt)
python -m venv ..\.venv
..\.venv\Scripts\pip install -r requirements.txt
:: ทุกครั้ง: ตั้งฐานข้อมูล SQLite, สร้างตาราง, เปิด API
set "DATABASE_URL=sqlite:///./dev.db"
..\.venv\Scripts\python -m app.verify.db
..\.venv\Scripts\python -m uvicorn app.main:app --reload --port 8000

:: หน้าต่างที่ 2: หน้าเว็บ (npm install ครั้งแรกครั้งเดียว) แล้วเปิด http://localhost:3000
cd frontend
npm install
npm run dev
```

PowerShell ตั้งตัวแปรด้วย `$env:DATABASE_URL="sqlite:///./dev.db"` · macOS/Linux ใช้ `../.venv/bin/python` และ `export DATABASE_URL=sqlite:///./dev.db`

ไฟล์ `backend/dev.db` ห้าม commit · ทุกหน้าต่างใหม่ต้องตั้ง `DATABASE_URL` ใหม่

## หน้าเว็บสรุปยอด

ข้อมูลบนหน้าเว็บมาจากตาราง `slips` เท่านั้น (สลิปที่ลูกค้าส่งใน LINE แล้ว `verify_slip()` บันทึก) ไม่มีข้อมูลปลอมใน API
วิธีใช้ ใส่แถวทดสอบ และอาการ Docker ติดของส่วนหน้าเว็บ ดูที่ `frontend/README.md`

วิธีแบ่งงานและ push ดูที่ `CONTRIBUTING.md`

## โครงสร้าง

```
backend/            FastAPI (Python)
  app/core/         ค่าตั้งค่า + type ที่ใช้ร่วมกัน   → คน A
  app/line/         LINE webhook, ตอบข้อความ          → คน B
  app/vision/       ตรวจภาพสลิป L1–L5                 → คน C
  app/verify/       ตรวจธุรกรรม L6–L7 + Fraud Score    → คน D
  app/api/          API สรุปยอดสำหรับหลังบ้าน          → คน D
frontend/           Next.js หลังบ้าน + LIFF             → คน E
```

## รัน

ต้องมี Docker Desktop (Compose 2.24 ขึ้นไป) และเปิดค้างไว้

```bash
docker compose up --build
```

- API: http://localhost:8000/docs
- หลังบ้าน: http://localhost:3000
- หยุด: `Ctrl+C` แล้ว `docker compose down` (ข้อมูลใน DB ยังอยู่ ถ้าอยากล้าง DB ใช้ `docker compose down -v`)

ไม่ต้องมีไฟล์ `.env` ก็รันได้ ถ้าจะใส่ LINE token / Slip API key หรือเปลี่ยน port ให้สร้าง `.env` ก่อน (ห้าม commit):

```bash
cp .env.example .env        # Windows (cmd): copy .env.example .env
```

แก้โค้ดใน `backend/` หรือ `frontend/` แล้ว reload เองอัตโนมัติ ไม่ต้อง build ใหม่
ต้อง build ใหม่ (`docker compose up --build`) เมื่อแก้ `requirements.txt` หรือ `package.json`
ถ้าแก้ `package.json` แล้วยังหา package ไม่เจอ ใช้ `docker compose up --build -V`

### รันไม่ขึ้น

| อาการ | แก้ |
|---|---|
| `port is already allocated` / `5432` ชน | เครื่องมี Postgres อยู่แล้ว ใส่ `POSTGRES_PORT=5433` ใน `.env` (ทำนองเดียวกัน `API_PORT`, `FRONTEND_PORT`) |
| `env_file ... must be a string` / `required` ไม่รู้จัก | Docker Compose เก่าเกิน อัปเดต Docker Desktop |
| `Cannot connect to the Docker daemon` | ยังไม่ได้เปิด Docker Desktop |
| แก้โค้ดแล้วไม่ reload | ดู log ว่ามี error ไหม ถ้าไม่มี ลอง `docker compose restart api` |
| หน้าเว็บขึ้น "ยังเชื่อมต่อ API ไม่ได้" | เปิด http://localhost:8000/healthz ดูว่า API ขึ้นไหม แล้วดู `docker compose logs api` |

## รันเทสต์ backend

ใน docker (ไม่ต้องลง Python เอง):

```bash
docker compose run --rm api pytest -q
```

หรือบนเครื่อง:

```bash
cd backend
pip install -r requirements.txt
pytest
```

วิธีแบ่งงานและ push ดูที่ `CONTRIBUTING.md`
