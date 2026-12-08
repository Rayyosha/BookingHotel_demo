# Amaliy mashg'ulotlar jurnali

## P01 — Loyiha talablari

**Sana:** 2026-12-08

### Maqsad

Bron tizimining 1-versiyasi uchun kimlar foydalanishini, ular nima qilishini va qaysi qoidalar amal qilishini kod yozishdan oldin aniqlash va hujjatlashtirish.

### Nima qilindi

- Loyiha tuzilmasi yaratildi: `docs/`, `src/booking_hotel/`, `tools/`, `tests/`, `.gitignore`.
- Rollar aniqlandi: mehmon, administrator, yordam xizmati — har biri uchun harakat va natija.
- 1-versiya chegarasi belgilandi: bo'sh xonalarni ko'rish, bron qilish, holatni tekshirish.
- Uchta funksional talab (FR-1…FR-3) boshlang'ich holat, harakat, natija va saqlangan ma'lumotdagi o'zgarish ko'rinishida yozildi.
- Ikki bron qoidasi (BR-1 sig'im, BR-2 bir mehmon — bitta bron) va "Bo'sh xona yo'q" misoli yozildi.
- Uchta sifat talabi (klaviatura, ortiqcha bron yo'qligi, javob tezligi) yozildi; raqamli maqsadlar "kelishiladi" deb qoldirildi.
- Kontekst diagrammasi va 5 ta atama ta'rifi tayyorlandi.
- Jamoa mas'uliyati jadvali va asboblar ro'yxati haqiqiy buyruq natijalari bilan to'ldirildi.

### Ishlatilgan narsalar

- PyCharm (editor), Markdown
- Terminal: `git --version`, `python3 --version`, `sw_vers`, `sqlite3 --version`
- Python 3.13.5 (`.venv`), SQLite 3.51.0 (CLI)

### Qabul qilingan qarorlar

| Qaror | Nega | Rad etilgan muqobil variant |
|-------|------|-----------------------------|
| Python 3.10+, faqat standart kutubxona | Qo'shimcha o'rnatishsiz ishlaydi, kodning har bir qismi tushunarli | Django/Flask kabi freymvork — o'quv bosqichi uchun ortiqcha bog'liqlik |
| 1-versiyada faqat 3 funksiya | Kichik, tugallanadigan va sinab ko'rsa bo'ladigan hajm | To'lov, bekor qilish, kutish ro'yxatini ham qo'shish — ko'p ochiq siyosat, muddat cho'ziladi |
| Xona turlari va narxlar 1-versiyaga kirmaydi | Asosiy qoida — sig'im va sanalar; narx hisoblash undan mustaqil | Narxni darhol qo'shish — qo'shimcha qoidalar (mavsum, chegirma) kerak bo'ladi |
| Ketish kuni kecha hisoblanmaydi (`[check_in, check_out)`) | Bir mehmon ketgan kuni boshqasi kela oladi — mehmonxona amaliyotiga mos | Ketish kunini ham band deb hisoblash — xonalar bekor turib qoladi |
| Bron faqat `confirmed` holatida saqlanadi | Bekor qilish yo'q, boshqa holat kerak emas | `pending`/`cancelled` holatlari — 1-versiyada ishlatilmaydi |
| Asosiy qidiruv bron raqami bo'yicha | Ism noyob emas | Faqat `guest_name` bo'yicha qidirish — bir nechta "Ali" chiqishi mumkin |

### O'zgargan fayllar

- `README.md`
- `.gitignore`
- `docs/requirements.md`
- `docs/architecture.md`
- `docs/glossary.md` (yangi)
- `docs/team.md` (yangi)
- `docs/practice-log.md` (yangi)
- `docs/adr/README.md`, `docs/adr/0000-template.md`, `docs/adr/0001-python-stdlib-only.md`
- `src/booking_hotel/__init__.py`, `tests/__init__.py`, `tools/README.md`

### Qanday tekshiriladi

- `docs/glossary.md` da 5 ta atama bor va ular `docs/requirements.md` dagi BR-1, BR-2 qoidalariga zid emas.
- `docs/architecture.md` dagi kontekst diagrammasida 5 ishtirokchi va ular orasidagi xabarlar nomi bor.
- `docs/team.md` dagi versiyalar buyruqlarni qayta ishga tushirganda bir xil chiqadi.
- `README.md` da xona turi, narx va bekor qilish 1-versiya funksiyalari sifatida ko'rsatilmagan.
- Hujjatlararo havolalar ochiladi.

### Ochiq savollar va keyingi qadam

**Ochiq savollar:**
- Bitta mehmon nechta faol bronga ega bo'la oladi (BR-2 tasdiqlanmagan)? Javob beradi: mehmonxona rahbariyati / administrator.
- Javob tezligi maqsadi ([N] soniya) hali kelishilmagan.
- Sherikning kompyuterida asboblar tekshirilmagan.

**Keyingi qadam:**
- P02 — jarayonlar va OS: parent/child jarayon, PID kuzatish, exit kodi, runtime qarori (ADR).
- Domen modellari (`Room`, `Booking`) va sanalar kesishuvi qoidasi uchun birinchi testlarni yozish.
