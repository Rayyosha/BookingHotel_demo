# Talablar

## Rollar

- **Mehmon** — xona qidiradi, bron qiladi, bron holatini tekshiradi.
- **Administrator** — (keyingi bosqichlarda) xonalar va bronlarni boshqaradi.

## Funksional talablar

### FR-1. Bo'sh xonalarni ko'rish

- Mehmon kelish sanasi (`check_in`) va ketish sanasini (`check_out`) kiritadi.
- Tizim shu oraliqda boshqa bron bilan kesishmaydigan xonalarni qaytaradi.
- Har bir xona uchun ko'rsatiladi: raqami, turi, sig'imi (necha kishi), bir kecha narxi.
- `check_out` sanasi `check_in` dan keyin bo'lishi shart; o'tgan sanalar qabul qilinmaydi.

### FR-2. Bron qilish

- Mehmon xonani, sanalarni va o'z ma'lumotlarini (ism, telefon yoki email) kiritadi.
- Tizim bron qilishdan oldin xona hali ham bo'shligini qayta tekshiradi.
- Muvaffaqiyatli bron uchun noyob bron raqami va umumiy narx qaytariladi.
- Bitta xona bir xil sanalarga ikki marta bron qilinmasligi kerak.

### FR-3. Bron holatini tekshirish

- Mehmon bron raqamini kiritadi.
- Tizim bron ma'lumotlarini va holatini qaytaradi: `confirmed`, `cancelled`.
- Mavjud bo'lmagan raqam uchun tushunarli xabar qaytariladi.

## Nofunksional talablar

- **NFR-1.** Python 3.10+, faqat standart kutubxona.
- **NFR-2.** Ma'lumotlar `var/` papkasida saqlanadi va git'ga kirmaydi.
- **NFR-3.** Asosiy biznes qoidalari (sanalar kesishuvi, narx hisoblash) unit testlar bilan qoplanadi.
- **NFR-4.** Kod, fayl va identifikator nomlari ingliz tilida; foydalanuvchi hujjatlari o'zbek tilida.

## Hozircha kiritilmagan

- Onlayn to'lov
- Foydalanuvchi ro'yxatdan o'tishi va autentifikatsiya
- Bir nechta mehmonxona
