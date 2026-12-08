# Arxitektura

> Hujjat loyiha rivojlangani sari yangilanadi. Muhim qarorlar [adr/](adr/) papkasida qayd etiladi.

## Kontekst

```
                     qidiruv so'rovi / bron so'rovi / holat so'rovi
  +----------+  ------------------------------------------------>  +----------------+
  |  Mehmon  |                                                     |  Bron ilovasi  |
  +----------+  <------------------------------------------------  +----------------+
                  bo'sh xonalar ro'yxati / bron raqami / holat        |   ^    |   ^
                                                                      |   |    |   |
                                        kunlik bronlar ro'yxati       |   |    |   |
  +----------------+  <-----------------------------------------------+   |    |   |
  | Administrator  |  ------------------------------------------------>---+    |   |
  +----------------+    xonalar ro'yxatini yangilash                           |   |
                                                                               |   |
  +----------------+    bronni raqam bo'yicha qidirish                         |   |
  | Yordam xizmati |  ---------------------------------------------------------+   |
  +----------------+  <---------------------------------------------------------+  |
                        bron ma'lumotlari va holati                              |  |
                                                                                 |  |
  +------------------+  <--------------------------------------------------------+  |
  | Email provayder  |    bron tasdig'i xati (mehmonga)                              |
  +------------------+  ------------------------------------------------------------+
                         yetkazish natijasi (yuborildi / xato)
```

## Umumiy tuzilma

Ilova qatlamlarga bo'lingan:

```
┌──────────────────────────────┐
│  Interfeys (CLI / HTTP)      │  foydalanuvchi so'rovlarini qabul qiladi
├──────────────────────────────┤
│  Servislar                   │  bron qilish, qidirish, holatni tekshirish
├──────────────────────────────┤
│  Domen modellari             │  Room, Guest, Booking va bron qoidalari
├──────────────────────────────┤
│  Saqlash (repository)        │  ma'lumotlarni var/ ichida saqlaydi
└──────────────────────────────┘
```

- Yuqori qatlam faqat pastki qatlamga murojaat qiladi.
- Domen modellari saqlash usulini bilmaydi — bu testlashni osonlashtiradi.
- Ishchi ma'lumot operativ xotirada turadi va ilova yopilganda yo'qoladi; bron faqat diskka
  yozilgandan keyin muvaffaqiyatli hisoblanadi.

## Asosiy domen tushunchalari

| Tushuncha | Tavsif |
|-----------|--------|
| `Room`    | Xona: raqam (1-versiyada xona turi va narx yo'q) |
| `Guest`   | Mehmon: ism, aloqa ma'lumoti |
| `Booking` | Bron: raqam, xona, mehmon, `check_in`, `check_out`, holat (1-versiyada faqat `confirmed`) |

## Biznes atamalari

Atamalar ta'rifi: [glossary.md](glossary.md).

## Asosiy qoida: sanalar kesishuvi

Ikki bron `[a_in, a_out)` va `[b_in, b_out)` kesishadi, agar `a_in < b_out` va `b_in < a_out` bo'lsa.
Ketish kuni yarim ochiq hisoblanadi: bir mehmon ketgan kuni boshqasi o'sha xonaga kelishi mumkin.

## Saqlash (taxminiy)

`bookings` jadvali hali yaratilmagan. Mehmon bronini qidirish namunasi:

```sql
SELECT booking_id, room_number, check_in, check_out, status
FROM bookings
WHERE booking_id = 'BK-0001';
```

Ism (`guest_name`) noyob emas, shuning uchun asosiy qidiruv bron raqami bo'yicha.

## Papkalar

| Papka | Vazifasi |
|-------|----------|
| `src/booking_hotel/` | Ilova kodi |
| `tests/` | Unit va integratsion testlar (`unittest`) |
| `tools/` | Yordamchi skriptlar (masalan, boshlang'ich ma'lumotlarni yuklash) |
| `var/` | Ish vaqtidagi ma'lumotlar; git'ga kirmaydi |
| `docs/` | Talablar, arxitektura, ADR |
