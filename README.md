# 🌙 Paay · Planetary Hours Dashboard

แดชบอร์ดโหราศาสตร์ส่วนตัวสำหรับปาย — ดูดวง วางแผนไลฟ์ การเงิน Transit Center ตามดวงนาตาลและดาวบนฟ้าจริง (Swiss Ephemeris)

**เวอร์ชั่น:** v31

---

## 🚀 วิธีทำเป็นลิงค์เว็บ (ฟรี · เลือก 1 วิธี)

### ⭐ วิธีที่ 1 — Netlify Drop (ง่ายที่สุด · 30 วินาที)

1. เปิด **[app.netlify.com/drop](https://app.netlify.com/drop)** ในเบราว์เซอร์
2. **ลากโฟลเดอร์ `paay-deploy/` ทั้งโฟลเดอร์** ลงในกล่องของเว็บ
3. รอ 5-10 วินาที
4. ได้ลิงค์ทันที เช่น `https://wonderful-paay-12345.netlify.app` ✨

**เปลี่ยนชื่อเว็บให้สวย:**
- สมัครฟรีที่ Netlify (ใช้ Google login ก็ได้)
- ไปที่ Site settings → Change site name
- เปลี่ยนเป็น `paay-tarot` ก็จะได้ `paay-tarot.netlify.app`

### วิธีที่ 2 — Vercel

1. เปิด **[vercel.com/new](https://vercel.com/new)**
2. Sign up ฟรี (ใช้ Google ได้)
3. กด **Add New → Project → Upload folder**
4. ลากโฟลเดอร์ `paay-deploy/` เข้าไป
5. กด Deploy → ได้ URL `paay.vercel.app`

### วิธีที่ 3 — Cloudflare Pages (เร็วสุดในไทย)

1. ไปที่ **[pages.cloudflare.com](https://pages.cloudflare.com)**
2. สมัครฟรี
3. Create a project → Upload assets
4. ลากโฟลเดอร์เข้า

---

## 📱 ติดตั้งเป็นแอปบนมือถือ (PWA)

หลังจาก deploy แล้ว ลิงค์ของปายจะใช้เป็นแอปได้จริง:

**บน iPhone (Safari):**
1. เปิดลิงค์ใน Safari
2. กดปุ่ม Share (▢ มีลูกศรขึ้น)
3. เลื่อนลงหา **Add to Home Screen**
4. กด Add → ★ปายจะมีแอป Paay บนหน้าจอแอป★

**บน Android (Chrome):**
1. เปิดลิงค์ใน Chrome
2. กดเมนู ⋮ มุมขวาบน
3. เลือก **Install app** หรือ **Add to Home Screen**
4. กด Install → ★ได้แอป Paay เลย★

ใช้ได้ **offline** ด้วยนะคะ (service worker เก็บ cache ไว้)

---

## 📦 ไฟล์ในโฟลเดอร์นี้

| ไฟล์ | คืออะไร |
|------|---------|
| `index.html` | **ตัวแอปหลัก** — เปิดในเบราว์เซอร์ใช้ได้เลย |
| `manifest.json` | ทำให้ติดตั้งเป็นแอปบนมือถือได้ (PWA) |
| `sw.js` | Service worker — ทำให้ใช้ offline ได้ |
| `favicon.svg` | ไอคอนแสดงบนแท็บเบราว์เซอร์ |
| `icon-192.png` · `icon-512.png` | ไอคอนสำหรับมือถือ |
| `vercel.json` | config สำหรับ Vercel |
| `README.md` | คู่มือนี้ |

---

## 🆕 ฟีเจอร์ใน v31

- **Transit Center** — Sky Now, Active Aspects, Moon Status, Yearly Transits, Monthly Timeline, Retrograde Stack
- **Life Domains** 8 แท็บ — ทิศชีวิต · Content · ลุค · สุขภาพ · บ้าน · ทริป · บริวาร · ค้นหา keyword
- **Ephemeris ฝัง** 1,461 วัน (2025-2028) จาก Swiss Ephemeris
- **Warning expandable** — กด ⚠ ดูเหตุผล/นานแค่ไหน/มาจาก factor ไหน
- **Mercury/Venus/Mars Retrograde** ครบ พร้อมเงื่อนไขกระทบเฉพาะปาย
- ใช้ offline ได้ผ่าน service worker

---

## 💎 ใส่โดเมนเอง (ถ้าอยาก)

หลัง deploy แล้ว ปายซื้อโดเมนเองได้ที่ Namecheap / GoDaddy / Z.com (~฿200-1,500/ปี)
แล้วในเว็บ Netlify/Vercel ไปที่ Domain settings → Add custom domain

เช่น `lalasoul.com` → ให้แอป Paay อยู่ที่ `paay.lalasoul.com` 🌙

---

## 🔄 อัพเดทแอปในอนาคต

เวลามีเวอร์ชั่นใหม่:

**Netlify:**
- ไปที่ Site → Deploys → Drop new folder

**Vercel:**
- ไปที่ Project → Settings → Deploy → Upload new version

หลัง upload แล้ว แอปจะอัพเดทอัตโนมัติเมื่อเปิดครั้งถัดไป (service worker จะดึง index.html ใหม่)

---

ขอให้สนุกกับการใช้แอปนะคะ ✨🌙
