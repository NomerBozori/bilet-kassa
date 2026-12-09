# Umra Avia B2B — Aktual Reyslar va Ombor

**Umra Avia B2B** operator terminali uslubida qurilgan **aktual reyslar (kassa)** va ombor boshqaruvi moduli. Bitta sahifa — `index.html` — HTML, CSS va Vanilla JavaScript asosida yozilgan, hech qanday build bosqichisiz ishlaydi.

Asosiy ish oqimi: Telegramdagi kassa e'lonini **butunlay nusxalab**, sahifadagi maydonga qo'yish — ilova nechta blok bo'lsa (1 ta yoki 50 ta) hammasini o'qib, reyslarni kartochka ko'rinishida ro'yxatga qo'shadi. Barcha ma'lumotlar brauzer xotirasida (LocalStorage) saqlanadi.

## Imkoniyatlar

### Aktual reyslar (kassa)
- Telegram matnini yopishtirish — **nechta blok bo'lsa hammasi** avtomatik o'qiladi
- Telegram e'lonidagi **egasi** (sarlavhadagi `FARRUX PAXLAVON (Admin)` kabi qator) ajratib olinadi va **kartochka tepasida** hamda import **preview** oynasida umumiy sarlavha sifatida ko'rsatiladi
- Har bir blokdan ajratib olinadi: sana (`11.12.26`), uchish/qo'nish vaqti (`21:45 / 05:40`), aeroportlar (`JED → FEG`), reys raqami (`7Q1710`) va kassa soni (`KASSA 330`)
- Qo'shishdan oldin **tekshirish (preview)**: nechta yangi, nechta dublikat ekani ko'rsatiladi
- Dublikatlar (bir xil sana + vaqt + aeroport + reys) avtomatik qo'shilmaydi
- Kartochkada: katta sana, uchish/qo'nish vaqtlari, yo'nalish, reys raqami, kassa soni
- Kassa sonini `−` / `+` bilan tuzatish, holatni "Aktual"/"Yopilgan" qilish
- "Bugun" va "O'tdi" belgilari; yaqin reyslar ro'yxat boshida turadi
- `📋 Matn` — reysni yana Telegram formatida nusxalash
- "Faqat reyslar" tezkor filtri, qidiruv (`JED`, `7Q1710`, sana bo'yicha)
- Yo'nalish filtri: `JED → FEG`, `MED → FEG` kabi variantlar reyslardan avtomatik yig'iladi

### Ombor
- Yangi bilet qo'shish (bilet nomi, bilet turi, biletlar soni, narx)
- Formani tekshirish (bo'sh bilet nomi, manfiy miqdor yoki narx)
- Miqdorni `−` / `+` tugmalari bilan kamaytirish yoki ko'paytirish
- Tovarni "Mavjud" / "Tugagan" deb belgilash
- Sevimlilar ro'yxati (★ toggle)
- Bilet raqami, reys va yo'nalish bo'yicha qidiruv (`7Q1710`, `JED`, `11.12.26`)
- Yo'nalish, sevimlilar va "mavjudlar" filtrlari
- Saralash: yangi qo'shilganlar, nom, o'rinlar, narx
- Real vaqt statistikasi: jami yozuv, aktual reyslar, sevimlilar, jami o'rin va ombor qiymati (`$`)
- Bitta tovarni yoki butun omborni o'chirish (tasdiqlash oynasi bilan)
- LocalStorage orqali avtomatik saqlash
- Telefonga moslashgan (responsiv) qorong'i interfeys

## Interfeys

Dizayn **"Arzon Ticket"** logotipi palitrasi asosida qurilgan — chuqur navy fon, cyan neon aksent va minimalistik komponentlar:

- Interfeys tili: **o'zbekcha**
- Ranglar:
  - Fon: `slate-950` → `#070c18` (chuqur navy, "osmon g'arbi")
  - Panel/karta: `slate-900` → `#101c2e`, gradient bilan yuzasi yumshoq
  - Brend aksenti: `emerald` shkalasi **cyan** ga qayta belgilangan (`#22d3ee`, `#06b6d4`)
  - Matn: `slate-100` → `#e6eef7` (kumush-oq)
- Shriftlar: **Inter** va **JetBrains Mono** (raqamlar uchun)
- Tailwind CSS (CDN orqali) va SVG ikonkalar

### Bosilish (press) effektlari

Har bir tugma bosinganda aniq "bosilgan" holatni ko'rsatadi:

- **Pastga surilish** — `translateY(1px) scale(0.985)` (110ms)
- **Ichki soya** — `inset` soya element "bosilgan" taassurotini beradi
- **Ripple (to'lqin)** — bosingan nuqtadan tarqaladigan yumshoq cyan doira
- **Neon halos** — asosiy tugmalar (`Qo'shish`) bosilganda cyan nur kuchayadi
- **Mikro-animatsiya** — `+` / `−` tugmalari bosinganda "ping" effekti beradi

Barcha effektlar `prefers-reduced-motion: reduce` da avtomatik o'chadi.

## Ishlatilgan texnologiyalar

- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript (ES6+)
- LocalStorage

## Telegram matnini qanday o'qiydi

Quyidagi ko'rinishdagi matn to'liq qo'llab-quvvatlanadi (emoji va status qatorlari e'tiborsiz qoldiriladi, lekin egasi saqlanadi):

```
FARRUX PAXLAVON (Admin)

🔴 🟠🟠🟠🔴🟠🔴🔴

🅰🅰🅰🅰🅰

KASSA 330 👇👇👇

11.12.26 JED 21:45 FEG 05:40 7Q1710

KASSA 300 👇👇👇

13.12.26 MED 18:40 FEG 02:30 C63028
```

- Birinchi haqiqiy matn qatori (KASSA/reys/emoji qatorlari emas) **egasi** deb olinadi va har bir reysga `owner` sifatida biriktiriladi
- Egasi kartochkaning yuqorisida (`👤 FARRUX PAXLAVON (Admin)`) va import preview-da sarlavha sifatida ko'rsatiladi

- `KASSA <son>` qatori **keyingi** reysga tegishli bo'ladi
- Sana `11.12.26`, `11.12.2026`, `2026-12-11` yoki `11 dekabr` ko'rinishida bo'lishi mumkin
- Birinchi vaqt — uchish, ikkinchisi — qo'nish vaqti
- Uch harfli so'zlar aeroport kodlari deb olinadi (birinchi — qayerdan, ikkinchi — qayerga)
- Reys raqami `7Q1710`, `C63028`, `HY1234` kabi ko'rinishda aniqlanadi
- Kassa raqami topilmasa, miqdor `0` bo'ladi va ogohlantirish chiqadi

## Ma'lumot tuzilishi

Reyslar ham oddiy yozuv sifatida, `category: "Avia reyslar"` bilan saqlanadi; nomi `11.12.26 21:45 / 05:40 · JED → FEG · 7Q1710 · KASSA 330` ko'rinishida bo'ladi, `quantity` esa kassa soni.

Har bir tovar quyidagi ko'rinishda saqlanadi:

```js
{
  id: "lq3k2a9x",              // unikal ID
  name: "Pasport qopqog'i",
  category: "Kantselyariya",   // Avia reyslar | Elektronika | Kantselyariya | Ofis jihozlari | Marketing | Boshqa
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
- Birinchi tashrifda namuna yozuvlar (3 ta reys + bir nechta tovar) yuklanadi — ular o'chirilsa, keyingi ochilishda bo'sh ro'yxat ko'rsatiladi.
