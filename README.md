# AvtoIjara — avtomobil ijarasi tizimi

**Muallif:** Ollaberganov Nazarbek Otabek o'g'li  
**Guruh:** masofaviy ta'lim, 236-guruh  
**Fan:** Loyihalarni boshqarish  
**Qabul qiluvchi:** Xusainov Shixnazar

AvtoIjara — avtomobil ijarasi kompaniyasi uchun yagona HTML faylda yozilgan boshqaruv ilovasi. Ilova avtomobillar, mijozlar, ijara shartnomalari, to'lovlar va qaytarish holatini bitta interfeysda yuritadi. Ma'lumotlar brauzerning `localStorage` xotirasida saqlanadi, tashqi server yoki ma'lumotlar bazasi talab qilinmaydi.

**Demo:** [https://nazarbek236.github.io/avtoijara/](https://nazarbek236.github.io/avtoijara/)  
**Repository:** [https://github.com/Nazarbek236/avtoijara](https://github.com/Nazarbek236/avtoijara)

![AvtoIjara boshqaruv paneli](screenshots/01_dashboard.png)

---

## 1. Texnik topshiriq

### 1.1. Loyiha maqsadi

Avtomobil ijarasi bilan shug'ullanuvchi kichik kompaniya uchun avtomobillar parkini, mijozlar bazasini, ijara muddatlarini, to'lovlarni va avtomobil qaytarilishini yagona joyda yuritish imkonini beruvchi yengil web-ilovani yaratish.

### 1.2. Funksional talablar

| № | Talab | Tavsif |
|---|-------|--------|
| F-01 | Avtomobillar hisobi | Avtomobil qo'shish, tahrirlash, o'chirish; davlat raqami, marka, model, yil, kategoriya, uzatish qutisi, yoqilg'i, o'rindiqlar, kunlik narx va yurgan masofani saqlash. |
| F-02 | Mijozlar hisobi | Mijoz qo'shish, tahrirlash, o'chirish; F.I.Sh., telefon, pasport, guvohnoma, manzil va ro'yxatga olingan sanani saqlash. |
| F-03 | Ijara shartnomasi | Mavjud avtomobil va mijozni tanlab, ijara davrini, kunlik narxni va garov summasini kiritish; shartnoma avtomatik hisoblanadi. |
| F-04 | Avtomobil qaytarish | Qaytarish sanasini, kechikish kunlarini va zarar summasini kiritish; yakuniy summa avtomatik qayta hisoblanadi. |
| F-05 | To'lovlar | Ijara bo'yicha to'lov qo'shish; naqd, plastik karta yoki bank o'tkazmasi usulini tanlash; qoldiq qarzni avtomatik hisoblash. |
| F-06 | Holat nazorati | Avtomobil holati (`available`, `rented`, `maintenance`) va ijara holati (`active`, `returned`) real vaqtda yangilanadi. |
| F-07 | Qidiruv va filtr | Har bir jadvalda matnli qidiruv va holat bo'yicha filtr. |
| F-08 | Hisobot | Oylik tushum, kategoriyalar bo'yicha taqsimot, eng daromadli avtomobillar, avtopark bandligi. |
| F-09 | Eksport | Hisobot ma'lumotlarini CSV formatida yuklab olish va chop etish uchun ko'rinish. |
| F-10 | Demo ma'lumotlar | Ilova birinchi ochilganda 10 avtomobil, 8 mijoz, 37 ijara va 33 to'lovdan iborat demo baza yaratiladi. |
| F-11 | Shartnoma chop etish | Ijara tafsilotlaridan A4 formatidagi shartnomani alohida oynada ochish va chop etish. |

### 1.3. Nofunksional talablar

- **NF-01 — Texnologiya:** faqat HTML5, CSS3 va sof JavaScript; tashqi kutubxona va CDN ishlatilmaydi.
- **NF-02 — Mustaqillik:** ilova bitta `index.html` faylidan iborat; internet uzilganda ham ochiq sahifada ishlaydi.
- **NF-03 — Moslashuvchanlik:** 1440 px, 1024 px, 768 px va 390 px ekran kengliklarida to'g'ri ko'rinish.
- **NF-04 — Saqlash:** barcha o'zgarishlar `localStorage`'da saqlanadi va sahifa yangilanganda tiklanadi.
- **NF-05 — Xavfsizlik:** foydalanuvchi kiritgan matn HTML'ga chiqarishdan oldin ekranlanadi (XSS himoyasi).
- **NF-06 — Tezlik:** ilova birinchi yuklanishda 1 soniyadan tez ochilishi, 1000 tagacha yozuv bilan ishlashi.
- **NF-07 — Brauzerlar:** Chrome, Edge, Firefox va Safari'ning joriy versiyalari.
- **NF-08 — Tillar:** interfeys to'liq o'zbek tilida, sana `dd.mm.yyyy`, pul birligi so'm.

### 1.4. Ma'lumotlar modeli

```text
cars       : id, brand, model, plate, year, category, transmission,
             fuel, seats, dailyPrice, mileage, status, color
customers  : id, fullName, phone, passport, license, address, registeredAt
rentals    : id, carId, customerId, startDate, endDate, dailyPrice, days,
             total, deposit, status, returnedAt, lateDays, lateFee,
             damageFee, createdAt, notes
payments   : id, rentalId, amount, date, method, note, createdAt
```

Hisoblash qoidalari:

```js
total   = dailyPrice * days + lateFee + damageFee
paid    = sum(payments.amount where rentalId = rental.id)
debt    = max(0, total - paid)
lateFee = lateDays * dailyPrice
```

### 1.5. Interfeys tuzilmasi

| Sahifa | Vazifasi |
|--------|----------|
| Boshqaruv paneli | KPI kartalar, oylik tushum diagrammasi, avtopark holati, oxirgi ijaralar, yaqin qaytarishlar. |
| Avtomobillar | Park jadvali, qidiruv, holat filtri, CRUD amallari. |
| Mijozlar | Mijozlar jadvali, qidiruv, CRUD amallari, faol ijara soni. |
| Ijaralar | Shartnomalar jadvali, yaratish, tafsilotlar, qaytarish. |
| To'lovlar | To'lovlar jadvali, qo'shish, qarz holati. |
| Hisobotlar | Oylik va kategoriya tahlili, reyting, bandlik, CSV eksport. |

### 1.6. Qabul qilish mezonlari

1. Ilova `index.html` faylini brauzerda ochish bilan ishlaydi.
2. Har bir CRUD amali `localStorage`'da saqlanadi va qayta yuklashda yo'qolmaydi.
3. Avtomobil ijaraga berilganda holati `rented`ga, qaytarilganda `available`ga o'tadi.
4. Ijara summasi kunlik narx va kunlar sonidan to'g'ri hisoblanadi.
5. To'lovlar yig'indisi va qarz qoldig'i mos keladi.
6. 390 px kenglikda yon menyu tugma orqali ochiladi va kontent siqilmaydi.
7. HTML validatsiyadan xatosiz o'tadi (`html-validate`).
8. GitHub Actions `CI` ish oqimi har bir push va pull request'da yashil bo'ladi.

---

## 2. Arxitektura

Ilova uch qatlamli sodda arxitekturaga ega:

```text
┌─────────────────────────────────────────────┐
│  Ko'rinish (HTML + CSS)                     │
│  sidebar, sahifalar, jadvallar, modal oynalar│
├─────────────────────────────────────────────┤
│  Mantiq (JavaScript)                        │
│  render*, open*Modal, save*, returnRental   │
├─────────────────────────────────────────────┤
│  Ma'lumot (localStorage)                    │
│  avtoijara_v1 → { cars, customers, ... }    │
└─────────────────────────────────────────────┘
```

Asosiy JavaScript funksiyalari:

| Funksiya | Vazifasi |
|----------|----------|
| `seedDb()` | Demo ma'lumotlarni yaratadi. |
| `loadDb()` / `persist()` | Ma'lumotlarni o'qish va saqlash. |
| `renderAll()` | Barcha sahifalarni qayta chizadi. |
| `renderDashboard()` | KPI, diagramma va ro'yxatlarni yangilaydi. |
| `openRentalModal()` / `saveRental()` | Ijara shartnomasini yaratish. |
| `openReturnModal()` / `returnRental()` | Qaytarish va yakuniy hisob. |
| `openPaymentModal()` / `savePayment()` | To'lovni qo'shish. |
| `exportCsv()` | Hisobotni CSV faylga chiqarish. |

---

## 3. Ishga tushirish

Lokal:

```bash
git clone https://github.com/Nazarbek236/avtoijara.git
cd avtoijara
python3 -m http.server 8000
# brauzerda: http://127.0.0.1:8000/
```

Yoki `index.html` faylini to'g'ridan-to'g'ri brauzerda ochish kifoya.

Demo ma'lumotlarni tiklash: yon menyudagi **Demo ma'lumotlarni tiklash** tugmasi.

---

## 4. Test qilish

| Test | Kutilgan natija | Holat |
|------|-----------------|-------|
| Avtomobil qo'shish | Jadvalda yangi qator, `localStorage`'da yozuv | O'tdi |
| Avtomobil tahrirlash | Narx va ma'lumotlar yangilanadi | O'tdi |
| Mijoz qo'shish | Ro'yxatda ko'rinadi, telefon formati saqlanadi | O'tdi |
| Ijara yaratish | Avtomobil `rented`, summa to'g'ri | O'tdi |
| Qaytarish | Holat `available`, kechikish va zarar qo'shiladi | O'tdi |
| To'lov | Qarz kamayadi, to'lovlar jadvalida ko'rinadi | O'tdi |
| Qidiruv va filtr | Faqat mos yozuvlar qoladi | O'tdi |
| Sahifani yangilash | Ma'lumotlar saqlanib qoladi | O'tdi |
| Mobil ko'rinish | 390 px'da menyu va jadvallar ishlaydi | O'tdi |
| CSV eksport | `avtoijara_hisobot_YYYY-MM-DD.csv` yuklanadi | O'tdi |
| Shartnoma chop etish | A4 shartnoma oynasi to'lovlar bilan ochiladi | O'tdi |

CI: `.github/workflows/ci.yml` — har push va PR'da `html-validate` ishlaydi.

---

## 5. Fayl tuzilmasi

```text
avtoijara/
├── index.html                 # butun ilova (HTML + CSS + JS)
├── README.md                  # texnik topshiriq va qo'llanma
├── .htmlvalidate.json         # HTML validatsiya qoidalari
├── .github/workflows/ci.yml   # GitHub Actions CI
├── screenshots/               # hisobot va README uchun rasmlar
└── docs/                      # 7 ta laboratoriya hisoboti (.docx)
```

---

## 6. Laboratoriya hisobotlari

| № | Hisobot | Fayl |
|---|---------|------|
| L1 | Loyiha xartiyasi va GitHub sozlash | [L1_Loyiha_xartiyasi_va_GitHub.docx](docs/L1_Loyiha_xartiyasi_va_GitHub.docx) |
| L2 | User story va Planning Poker | [L2_User_story_va_Planning_Poker.docx](docs/L2_User_story_va_Planning_Poker.docx) |
| L3 | Sprint backlog va Pull Request | [L3_Sprint_backlog_va_Pull_Request.docx](docs/L3_Sprint_backlog_va_Pull_Request.docx) |
| L4 | Gantt diagrammasi va risk registri | [L4_Gantt_va_Risk_registri.docx](docs/L4_Gantt_va_Risk_registri.docx) |
| L5 | Code review va CI | [L5_Code_review_va_CI.docx](docs/L5_Code_review_va_CI.docx) |
| L6 | Sprint retrospektivi va Burndown | [L6_Sprint_retrospektiv_va_Burndown.docx](docs/L6_Sprint_retrospektiv_va_Burndown.docx) |
| L7 | COCOMO, MLOps va yakuniy himoya | [L7_COCOMO_MLOps_va_yakuniy_himoya.docx](docs/L7_COCOMO_MLOps_va_yakuniy_himoya.docx) |

---

## 7. Muallif

**Ollaberganov Nazarbek Otabek o'g'li**  
Urganch davlat universiteti, Kompyuter injiniring fakulteti  
KIDT yo'nalishi, masofaviy ta'lim, 236-guruh  
2026-yil
