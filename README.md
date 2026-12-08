# BookingHotel

Mehmonxona xonalarini onlayn bron qilish tizimi.

## 1-versiya nima qiladi

1. **Bo'sh xonalarni ko'rish** — mehmon kelish va ketish sanasini kiritadi va shu oraliqda bo'sh bo'lgan xonalar raqamlarini ko'radi.
2. **Bron qilish** — mehmon bo'sh xonani tanlaydi va o'z ma'lumotlarini kiritadi; natijada bron raqami beriladi.
3. **Bron holatini tekshirish** — mehmon bron raqami orqali bron ma'lumotlari va holatini ko'radi.

### Bron qoidalari

- Har bir kecha uchun tasdiqlangan bronlar soni sig'imdan (xonalar sonidan) oshmaydi.
- Bitta mehmonda ko'pi bilan bitta tasdiqlangan bron bo'ladi.
- Ketish kuni kecha hisoblanmaydi: bir mehmon ketgan kuni boshqasi o'sha xonaga kelishi mumkin.
- Barcha xonalar band bo'lsa, tizim "Bo'sh xona yo'q" deydi va bronni qabul qilmaydi.

### 1-versiyaga kirmaydi

- xona turlari va narxlar
- to'lov
- bronni bekor qilish
- kutish ro'yxati

Batafsil: [talablar](docs/requirements.md), [atamalar](docs/glossary.md).

## Talablar

- Python 3.10 yoki undan yangi
- Faqat Python standart kutubxonasi — tashqi paketlar o'rnatilmaydi

## Ishga tushirish

```bash
# 1. Virtual muhit yaratish va faollashtirish
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. Testlarni ishga tushirish
PYTHONPATH=src python -m unittest discover -s tests
```

> Ilova hozircha boshlang'ich bosqichda: `src/booking_hotel/` paketi bo'sh, testlar yo'q.
> Ishga tushirish buyrug'i funksionallik qo'shilgani sari shu yerda yangilanadi.

## Loyiha tuzilmasi

```
BookingHotel_demo/
├── README.md
├── docs/
│   ├── requirements.md     # talablar, bron qoidalari, 1-versiya chegarasi
│   ├── architecture.md     # kontekst diagrammasi va arxitektura
│   ├── glossary.md         # atamalar lug'ati
│   ├── team.md             # jamoa mas'uliyati va asboblar ro'yxati
│   ├── practice-log.md     # amaliy mashg'ulotlar jurnali
│   └── adr/                # arxitektura qarorlari (ADR)
├── src/
│   └── booking_hotel/      # asosiy Python kodi
├── tools/                  # yordamchi skriptlar
├── tests/                  # testlar (unittest)
└── var/                    # ish vaqtidagi ma'lumotlar (git'ga kirmaydi)
```
