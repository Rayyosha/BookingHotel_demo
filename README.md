# BookingHotel

Mehmonxona xonalarini onlayn bron qilish tizimi.

## Loyiha nima qiladi

Mehmon uchun asosiy imkoniyatlar:

1. **Bo'sh xonalarni ko'rish** — kelish va ketish sanasini kiritib, shu oraliqda bo'sh bo'lgan xonalar ro'yxatini olish (xona turi, sig'imi, bir kecha narxi).
2. **Bron qilish** — tanlangan xonani ko'rsatilgan sanalarga band qilish; natijada bron raqami beriladi.
3. **Bron holatini tekshirish** — bron raqami orqali bron holatini ko'rish (masalan: tasdiqlangan, bekor qilingan).

Batafsil talablar: [docs/requirements.md](docs/requirements.md).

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

> Ilova hozircha boshlang'ich bosqichda: `src/booking_hotel/` paketi bo'sh.
> Ishga tushirish buyrug'i funksionallik qo'shilgani sari shu yerda yangilanadi.

## Loyiha tuzilmasi

```
BookingHotel_demo/
├── README.md
├── docs/
│   ├── requirements.md     # funksional va nofunksional talablar
│   ├── architecture.md     # arxitektura tavsifi
│   └── adr/                # arxitektura qarorlari (ADR)
├── src/
│   └── booking_hotel/      # asosiy Python kodi
├── tools/                  # yordamchi skriptlar
├── tests/                  # testlar (unittest)
└── var/                    # ish vaqtidagi ma'lumotlar (git'ga kirmaydi)
```

## Hujjatlar

- [Talablar](docs/requirements.md)
- [Arxitektura](docs/architecture.md)
- [Arxitektura qarorlari (ADR)](docs/adr/)
