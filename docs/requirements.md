# Talablar

Atamalar ta'rifi: [glossary.md](glossary.md). Jamoa va asboblar: [team.md](team.md).

## Rollar va ehtiyojlar

| Kim | Ehtiyoj (harakat) | Kutilgan natija |
|-----|-------------------|-----------------|
| **Mehmon** | Sanalarni kiritib bo'sh xonalarni ko'radi | Shu sanalarda bo'sh xonalar ro'yxati |
| **Mehmon** | Xonani tanlab bron qiladi | Bron raqami va sanalar |
| **Mehmon** | Bron raqami bilan holatni tekshiradi | Bron ma'lumotlari va holati |
| **Administrator** | Kunlik bronlar ro'yxatini ko'radi | Qaysi xonaga kim, qachon kelishi aniq bo'ladi |
| **Yordam xizmati** | Mehmon murojaat qilganda bronni raqam bo'yicha topadi | Mehmonga bron holati haqida aniq javob beradi |

## 1-versiya chegarasi

**Kiradi:**
- bo'sh xonalarni ko'rish (FR-1)
- bron qilish (FR-2)
- bron holatini tekshirish (FR-3)

**Chiqariladi:**
- xona turlari va narxlar
- to'lov
- bronni bekor qilish
- kutish ro'yxati
- foydalanuvchi ro'yxatdan o'tishi va autentifikatsiya
- bir nechta mehmonxona

## Funksional talablar

### FR-1. Bo'sh xonalarni ko'rish

- **Boshlang'ich holat:** tizimda xonalar va mavjud bronlar saqlangan.
- **Harakat:** mehmon kelish (`check_in`) va ketish (`check_out`) sanalarini kiritadi.
- **Ko'rinadigan natija:** shu oraliqda bo'sh xonalar ro'yxati (xona raqamlari).
  Bo'sh xona bo'lmasa — "Bo'sh xona yo'q" xabari.
- **Saqlangan ma'lumotdagi o'zgarish:** o'zgarish yo'q.
- `check_out` sanasi `check_in` dan keyin bo'lishi shart; o'tgan sanalar qabul qilinmaydi.

### FR-2. Bron qilish

- **Boshlang'ich holat:** tanlangan xona shu sanalarda bo'sh; mehmonda tasdiqlangan bron yo'q.
- **Harakat:** mehmon xonani, sanalarni va o'z ma'lumotlarini (ism, telefon yoki email) kiritib,
  "Bron qilish" tugmasini bosadi.
- **Ko'rinadigan natija:** bron raqami, xona raqami va sanalar.
- **Saqlangan ma'lumotdagi o'zgarish:** `bookings` jadvaliga `confirmed` holatidagi yangi yozuv qo'shiladi.
- Tizim saqlashdan oldin BR-1 va BR-2 qoidalarini qayta tekshiradi. Qoida buzilsa, bron rad etiladi
  va hech narsa saqlanmaydi.
- Bron faqat ma'lumot diskka yozilgandan keyin muvaffaqiyatli hisoblanadi.

### FR-3. Saqlangan holatni tekshirish

- **Boshlang'ich holat:** mehmonda bron raqami bor.
- **Harakat:** mehmon bron raqamini kiritadi.
- **Ko'rinadigan natija:** bron ma'lumotlari va holati. Raqam topilmasa — "Bron topilmadi" xabari.
- **Saqlangan ma'lumotdagi o'zgarish:** o'zgarish yo'q.
- 1-versiyada yagona holat — `confirmed` (bekor qilish 1-versiyaga kirmaydi).

## Bron qoidalari

- **BR-1. Sig'im:** har bir kecha uchun tasdiqlangan bronlar soni mehmonxona sig'imidan
  (shu kechada bron qilish mumkin bo'lgan xonalar sonidan) oshmaydi. Bitta xonada bir kechada
  faqat bitta tasdiqlangan bron bo'ladi.
- **BR-2. Bir mehmon — bitta bron:** har bir mehmonda ko'pi bilan bitta tasdiqlangan bron bo'ladi.

**"Bo'sh xona yo'q" misoli:**
- Mehmonxonada 3 ta xona bor (sig'im = 3).
- 10-dekabr kechasi uchun 3 ta tasdiqlangan bron mavjud.
- Ali 10–11-dekabr uchun qidiradi → "Bo'sh xona yo'q".
- Ali baribir bron qilmoqchi bo'lsa → rad etiladi, yangi yozuv saqlanmaydi.

**Chegaraviy holat:** 9–10-dekabr va 10–11-dekabr bronlari kesishmaydi, chunki ketish kuni kecha hisoblanmaydi.

## Sifat talablari

### Q1. Klaviatura bilan foydalanish
- **Shartlar:** mehmon faqat klaviatura (Tab, Enter) ishlatadi.
- **Natija:** mehmon sanalarni kiritadi, "Bron qilish" tugmasiga yetib, uni bosadi va natija
  xabarini (bron raqami yoki xato) o'qiy oladi.
- **Tekshiruv:** butun bron jarayonini faqat klaviatura bilan qo'lda o'tish.

### Q2. Ortiqcha bron bo'lmasligi
- **Shartlar:** ikki mehmon bir vaqtda oxirgi bo'sh xonani bron qiladi.
- **Natija:** faqat bittasi `confirmed` bo'ladi, ikkinchisi "Bo'sh xona yo'q" javobini oladi.
  Saqlangan bronlar sig'imdan oshmaydi.
- **Tekshiruv:** ikki parallel bron so'rovini yuboradigan avtomatik test va `bookings` jadvalini tekshirish.

### Q3. Javob tezligi
- **Shartlar:** odatiy hajmdagi ma'lumot bilan bo'sh xonalarni qidirish.
- **Natija:** natija **[N] soniya — kelishiladi** ichida chiqadi.
- **Tekshiruv:** test ma'lumotlari bilan qidiruv vaqtini o'lchash. Hali o'lchanmagan.

### Texnik talablar
- Python 3.10+, faqat standart kutubxona ([ADR 0001](adr/0001-python-stdlib-only.md)).
- Ma'lumotlar `var/` papkasida saqlanadi va git'ga kirmaydi.
- Bron qoidalari (sanalar kesishuvi, sig'im, bir mehmon — bitta bron) unit testlar bilan qoplanadi.
- Kod, fayl va identifikator nomlari ingliz tilida; foydalanuvchi hujjatlari o'zbek tilida.

## Ochiq savollar

| Savol | Kim javob bera oladi |
|-------|----------------------|
| Bitta mehmon bir vaqtda nechta faol bronga ega bo'lishi mumkin (masalan, oila uchun ikki xona)? BR-2 hozircha tasdiqlanmagan. | Mehmonxona rahbariyati / administrator; yordam xizmati murojaatlar statistikasini beradi |
