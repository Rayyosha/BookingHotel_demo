# 0001. Python 3.10+ va faqat standart kutubxona

- **Holat:** Qabul qilingan
- **Sana:** 2026-12-08

## Kontekst

Loyiha o'quv kursi davomida bosqichma-bosqich rivojlantiriladi. Uni har qanday kompyuterda
qo'shimcha o'rnatishlarsiz ishga tushirish va kodning har bir qismini tushunish muhim.

## Qaror

- Python 3.10 yoki yangiroq versiya ishlatiladi (`match`, `X | Y` turlari, `dataclasses`).
- Faqat standart kutubxona: tashqi paketlar (`pip install`) ishlatilmaydi.
  Masalan: saqlash uchun `sqlite3` yoki `json`, testlar uchun `unittest`,
  HTTP uchun `http.server`, CLI uchun `argparse`.

## Oqibatlar

- O'rnatish oddiy: faqat Python kerak.
- Ba'zi qulayliklar (veb-freymvork, ORM) qo'lda yoziladi — bu ko'proq kod, lekin o'quv maqsadiga mos.
- Yangi tashqi bog'liqlik qo'shish uchun avval yangi ADR yoziladi.
