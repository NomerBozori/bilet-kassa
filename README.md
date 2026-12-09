# Umra Avia B2B — Ombor Boshqaruvi

**Umra Avia B2B** operator terminali uslubida qurilgan ombor (inventar) boshqaruvi moduli. Bitta sahifa — `index.html` — HTML, CSS va Vanilla JavaScript asosida yozilgan, hech qanday build bosqichisiz ishlaydi.

Tovarlar, miqdor, narx va ombor qiymatini real vaqtda kuzatib boring. Barcha ma'lumotlar brauzer xotirasida (LocalStorage) saqlanadi, shuning uchun sahifa yangilanganda ham ro'yxat yo'qolmaydi.

## Imkoniyatlar

- Yangi tovar qo'shish (nom, kategoriya, miqdor, narx)
- Formani tekshirish (bo'sh nom, manfiy miqdor yoki narx)
- Miqdorni `−` / `+` tugmalari bilan kamaytirish yoki ko'paytirish
- Tovarni "Mavjud" / "Tugagan" deb belgilash
- Sevimlilar ro'yxati (★ toggle)
- Nom yoki kategoriya bo'yicha qidiruv
- Kategoriya, sevimlilar va "mavjudlar" filtrlari
- Saralash: yangi qo'shilganlar, nom, miqdor, narx
- Real vaqt statistikasi: jami tovar, sevimlilar, kategoriyalar, jami dona va ombor qiymati (`$`)
- Bitta tovarni yoki butun omborni o'chirish (tasdiqlash oynasi bilan)
- LocalStorage orqali avtomatik saqlash
- Telefonga moslashgan (responsiv) qorong'i interfeys

## Interfeys

Dizayn operator terminali palitrasi bilan bir xil:

- Interfeys tili: **o'zbekcha**
- Ranglar: `slate-950` fon, `emerald` brend aksenti
- Shriftlar: **Inter** va **JetBrains Mono** (raqamlar uchun)
- Tailwind CSS (CDN orqali) va SVG ikonkalar

## Ishlatilgan texnologiyalar

- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript (ES6+)
- LocalStorage

## Ma'lumot tuzilishi

Har bir tovar quyidagi ko'rinishda saqlanadi:

```js
{
  id: "lq3k2a9x",              // unikal ID
  name: "Pasport qopqog'i",
  category: "Kantselyariya",   // Elektronika | Kantselyariya | Ofis jihozlari | Marketing | Boshqa
  quantity: 24,
  price: 3.5,                  // AQSh dollari ($)
  favorite: true,
  inStock: true,
  createdAt: "2026-12-09T09:00:00.000Z"
}
```

LocalStorage kaliti: `umra_inventory_v1`.

## Ishga tushirish

Build talab qilinmaydi — `index.html` ni brauzerda oching yoki istalgan statik server orqali xizmat ko'rsating:

```bash
python3 -m http.server 8000
# yoki
npx serve .
```

So'ngra `http://localhost:8000` manziliga o'ting.

## Eslatma

- Ma'lumotlar faqat o'sha brauzerda saqlanadi; boshqa brauzer yoki qurilmaga avtomatik ko'chirilmaydi.
- Birinchi tashrifda namuna tovarlar yuklanadi — ular o'chirilsa, keyingi ochilishda bo'sh ombor ko'rsatiladi.
