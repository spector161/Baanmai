# Baanmai Business Suite

ระบบตัวอย่างสำหรับบัญชี พนักงาน ลงเวลา เงินเดือน และรายงาน สร้างด้วย Next.js App Router, TypeScript, Tailwind CSS, Supabase และติดตั้งเป็น PWA ได้

## ความสามารถและแผนงาน

- **Phase 1: Foundation & Security**: Next.js, Supabase Auth, workspace isolation, RLS, audit events และหน้าภาพรวม
- **Phase 2: Operations**: รายการบัญชี, ทะเบียนพนักงาน, ลงเวลา, เงินเดือน และบทบาทผู้ใช้
- **Phase 3: Reports & Delivery**: ส่งออก CSV ที่เปิดใน Excel ได้/PDF, PWA shell, responsive UI และ deployment guide

การส่งออกตารางใช้ CSV แบบ UTF-8 พร้อม BOM เพื่อให้ Excel แสดงภาษาไทยได้ และ escape ค่าเซลล์ที่อาจถูกตีความเป็นสูตรก่อนดาวน์โหลด

แดชบอร์ดมีข้อมูลตัวอย่างสำหรับทดลอง UX; รายการที่เพิ่มในหน้าเว็บจะอยู่ใน state ของ browser จนกว่าจะต่อ repository เข้ากับ Supabase ใน deployment จริง

## ติดตั้งในเครื่อง

ต้องใช้ Node.js 20.9 ขึ้นไป และ npm

```powershell
npm.cmd install
Copy-Item .env.example .env.local
npm.cmd run dev
```

เปิด `http://localhost:3000` สำหรับโหมดตัวอย่าง หากใช้ PowerShell ที่ปิดการรันสคริปต์ ให้เรียก `npm.cmd` แทน `npm`

## ตั้งค่า Supabase

1. สร้าง project ใน Supabase แล้วคัดลอก Project URL และ publishable/anon key ลง `.env.local` ตาม `.env.example`
2. เปิด SQL Editor และรัน `supabase/schema.sql`
3. สร้างผู้ใช้จาก Supabase Dashboard > Authentication > Users โดยปิด public sign-up หากเป็นระบบภายใน
4. สร้าง workspace และเพิ่มสมาชิกคนแรกจาก SQL Editor โดยแทนค่า UUID และชื่อบริษัท:

```sql
insert into public.workspaces (id, name)
values ('<workspace-uuid>', 'ชื่อบริษัท');

insert into public.workspace_members (workspace_id, user_id, role)
values ('<workspace-uuid>', '<auth-user-uuid>', 'owner');
```

5. เปิดแอปใหม่ ผู้ใช้ที่ยังไม่เข้าสู่ระบบจะถูกส่งไปหน้า `/login` เมื่อกำหนด Supabase env vars

อย่านำ `service_role` key มาใส่ใน `NEXT_PUBLIC_*` หรือส่งไป browser; ใช้เฉพาะ anon/publishable key และให้ RLS เป็นตัวบังคับสิทธิ์ทุก query

## ตรวจสอบและ build

```powershell
npm.cmd run build
npm.cmd run start
```

ก่อน deploy ให้ตั้ง environment variables ใน hosting provider, รัน SQL migrations กับ Supabase project, ตรวจ redirect URLs ใน Auth และทดสอบ role/RLS ด้วยบัญชีแยกบทบาท

## ขอบเขตข้อมูลและความปลอดภัย

- ตารางธุรกิจทุกชุดมี `workspace_id` และเปิด Row Level Security
- เงินเดือนอยู่ในตารางค่าตอบแทนแยกจากทะเบียนพนักงาน จำกัดการอ่านไว้ที่ owner, admin, HR และ accountant; พนักงานทั่วไปไม่มี policy อ่านเงินเดือน
- รายการบัญชีจำกัดการอ่าน/แก้ไขไว้ที่ owner, admin และ accountant
- `workspace_members` ไม่มี policy แก้ role ทำให้ admin เพิ่มหรือลบสมาชิกได้ แต่ยกระดับ role ตัวเองผ่าน client ไม่ได้
- audit events ให้สมาชิกเพิ่มบันทึกของตัวเอง และให้ owner/admin อ่าน
- Service worker cache เฉพาะ app shell กับ static assets ไม่ cache API หรือ response ข้อมูลบัญชี
- ไม่มี service-role secret ใน client bundle; demo mode ที่ไม่ตั้ง Supabase เหมาะกับ local preview เท่านั้น ไม่ควรใช้เป็น deployment production

## หมายเหตุการใช้งานจริง

ตารางและ policy เป็นฐานสำหรับเชื่อมข้อมูล; การคำนวณภาษี ประกันสังคม OT วันลา การอนุมัติสองชั้น และการจ่ายเงินจริงต้องกำหนดตามนโยบายบริษัท/กฎหมายไทยก่อนเปิดใช้ payroll production แอปชุดนี้ยังใช้ข้อมูลตัวอย่างในหน้าแดชบอร์ดและยังไม่ใช่ระบบบัญชีที่ผ่านการรับรอง