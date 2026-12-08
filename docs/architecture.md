# Arxitektura

> Hujjat loyiha rivojlangani sari yangilanadi. Muhim qarorlar [adr/](adr/) papkasida qayd etiladi.

## Umumiy tuzilma

Ilova qatlamlarga bo'lingan:

```
┌──────────────────────────────┐
│  Interfeys (CLI / HTTP)      │  foydalanuvchi so'rovlarini qabul qiladi
├──────────────────────────────┤
│  Servislar                   │  bron qilish, qidirish, holatni tekshirish
├──────────────────────────────┤
│  Domen modellari             │  Room, Guest, Booking va biznes qoidalari
├──────────────────────────────┤
│  Saqlash (repository)        │  ma'lumotlarni var/ ichida saqlaydi
└──────────────────────────────┘
```

- Yuqori qatlam faqat pastki qatlamga murojaat qiladi.
- Domen modellari saqlash usulini bilmaydi — bu testlashni osonlashtiradi.

## Asosiy domen tushunchalari

| Tushuncha | Tavsif |
|-----------|--------|
| `Room`    | Xona: raqam, tur, sig'im, bir kecha narxi |
| `Guest`   | Mehmon: ism, aloqa ma'lumoti |
| `Booking` | Bron: raqam, xona, mehmon, `check_in`, `check_out`, holat |

## Asosiy qoida: sanalar kesishuvi

Ikki bron `[a_in, a_out)` va `[b_in, b_out)` kesishadi, agar `a_in < b_out` va `b_in < a_out` bo'lsa.
Ketish kuni yarim ochiq hisoblanadi: bir mehmon ketgan kuni boshqasi o'sha xonaga kelishi mumkin.

## Papkalar

| Papka | Vazifasi |
|-------|----------|
| `src/booking_hotel/` | Ilova kodi |
| `tests/` | Unit va integratsion testlar (`unittest`) |
| `tools/` | Yordamchi skriptlar (masalan, boshlang'ich ma'lumotlarni yuklash) |
| `var/` | Ish vaqtidagi ma'lumotlar; git'ga kirmaydi |
| `docs/` | Talablar, arxitektura, ADR |
