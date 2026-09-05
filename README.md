# AI Travel Agent (Duffel Edition)

ผู้ช่วยวางแผนการเดินทางด้วย AI (ภาษาไทย) — แชทกับ AI เพื่อวางแผนทริป ค้นหาเที่ยวบิน/ที่พัก/รถรับส่ง เปรียบเทียบตัวเลือก และจองได้จบในที่เดียว

เวอร์ชันนี้ใช้ **[Duffel API](https://duffel.com)** เป็นผู้ให้บริการค้นหา/จองเที่ยวบินหลัก แทน Amadeus (ดูเวอร์ชันดั้งเดิมที่ใช้ Amadeus ได้ที่ [ai-travel-agent](https://github.com/jissirs/ai-travel-agent))

## ภาพรวมระบบ

- **Backend:** FastAPI + LangGraph/LangChain orchestration, สถาปัตยกรรม Two-Pass ReAct (Controller/Responder) ควบคุมการสนทนาและ workflow (วางแผน → ค้นหา → เลือก → สรุป → จอง)
- **Frontend:** React + Vite + Tailwind CSS
- **Database:** MongoDB
- **LLM:** Google Gemini (หลัก) พร้อมรองรับ Groq เป็นทางเลือก
- **ผู้ให้บริการเที่ยวบิน/ที่พัก:** Duffel API (แทนที่ Amadeus self-service API ที่ปิดตัว)
- **Google Maps API:** คำนวณระยะทาง/เวลาเดินทาง และแนะนำโหมดการเดินทาง
- **การชำระเงิน:** Omise (บัตรเครดิต/PromptPay)
- **ระบบยืนยันตัวตน:** Firebase Auth + Google OAuth

## ฟีเจอร์หลัก

- แชทวางแผนทริปด้วยภาษาธรรมชาติ พร้อมความจำระยะยาว (ข้อมูลผู้ใช้/ครอบครัว/ความชอบ)
- วางแผนเส้นทางอัตโนมัติ รองรับหลายโหมดการเดินทาง (เครื่องบิน/รถยนต์/รถไฟ/รถบัส/เรือ) และเปลี่ยนโหมดกลางบทสนทนาได้ (REPLAN_ROUTE)
- ค้นหาและเปรียบเทียบเที่ยวบินแบบเรียลไทม์ผ่าน Duffel
- ระบบจองพร้อมชำระเงิน (บัตรเครดิต/PromptPay ผ่าน Omise)
- ระบบผู้จองร่วม/สมาชิกครอบครัว (family/co-booker)
- แจ้งเตือนในแอปพร้อมลิงก์ไปยังหน้าที่เกี่ยวข้อง
- ระบบยืนยันตัวตนด้วยอีเมล/Google OAuth

## โครงสร้างโปรเจกต์

```
AITravelAgent/
├── backend/
│   ├── app/
│   │   ├── api/            # REST endpoints (chat, booking, auth, ...)
│   │   ├── core/            # Config, settings
│   │   ├── engine/          # Agent orchestration (Controller/Responder, workflow)
│   │   ├── models/          # Pydantic models
│   │   ├── orchestration/   # LangGraph workflow state machine
│   │   ├── services/        # External integrations (Duffel, Amadeus, Maps, LLM, ...)
│   │   └── storage/         # MongoDB access layer
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── pages/            # หน้าจอหลัก (chat, home, profile, ...)
    │   └── components/       # Shared UI components
    └── package.json
```

## การติดตั้งและรันโปรเจกต์

### ข้อกำหนดเบื้องต้น
- Python 3.13
- Node.js 18+
- MongoDB (รันในเครื่องหรือ MongoDB Atlas)

### Backend

```bash
cd backend
pip install -r requirements.txt
```

สร้างไฟล์ `.env` ใน `backend/` (ดูตัวอย่างตัวแปรที่ต้องตั้งค่าด้านล่าง) แล้วรัน:

```bash
py -3.13 -m uvicorn main:app --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend จะรันที่ `http://localhost:5173` และเรียก backend ที่ `http://localhost:8000`

## ตัวแปรสภาพแวดล้อมหลัก (backend/.env)

```
LLM_PROVIDER=gemini
GEMINI_API_KEY=
GOOGLE_MAPS_API_KEY=

# duffel_test_... = sandbox (ไม่คิดเงินจริง) / duffel_live_... = จริง
DUFFEL_API_KEY=

OMISE_SECRET_KEY=
OMISE_PUBLIC_KEY=

MONGO_URI=mongodb://localhost:27017
MONGO_DB_NAME=travel_agent

GOOGLE_CLIENT_ID=
GOOGLE_SECRET_KEY=
FIREBASE_PROJECT_ID=
FIREBASE_CREDENTIALS_PATH=./serviceAccountKey.json
```

## License

Private project — สำหรับใช้งานภายในเท่านั้น
