# 🍊 Baraka — Meva-sabzavot savdo va ombor tizimi

[![CI — Sifat nazorati](https://github.com/Bahodir236/meva-sabzavot-ombor/actions/workflows/ci.yml/badge.svg)](https://github.com/Bahodir236/meva-sabzavot-ombor/actions/workflows/ci.yml)
[![Demo — GitHub Pages](https://img.shields.io/badge/Demo-GitHub%20Pages-1D6A48?logo=githubpages&logoColor=white)](https://bahodir236.github.io/meva-sabzavot-ombor/)
[![HTML5](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](index.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](index.html)
[![LocalStorage](https://img.shields.io/badge/Storage-localStorage-2B8A60)](index.html)

**Baraka** — meva-sabzavot savdosi va omborini boshqarish uchun bitta HTML faylda yozilgan to‘liq ishlaydigan web ilova. Mahsulotlar, kilogramm bo‘yicha hisob-kitob, kirim-chiqim, kassa (sotuv), chek chop etish va hisobotlar bir joyda.

🔗 **Demo (jonli):** [bahodir236.github.io/meva-sabzavot-ombor](https://bahodir236.github.io/meva-sabzavot-ombor/)

![Baraka boshqaruv paneli](docs/preview.png)

## 👤 Muallif

| | |
|---|---|
| **Talaba** | Saparov Baxadir Babajanovich |
| **Yo‘nalish / guruh** | Kompyuter injiniring fakulteti, KIDT yo‘nalishi, 236-guruh |
| **University** | Abu Rayhon Beruniy nomidagi Urganch davlat universiteti |
| **Fan** | Loyihalarni boshqarish |
| **Qabul qildi** | Xusainov Shixnazar |
| **Loyiha mavzusi** | Meva-sabzavot savdo va ombor tizimi |
| **Platforma** | Web ilova (HTML + CSS + JavaScript) |

## ✨ Asosiy imkoniyatlar

- **Boshqaruv paneli** — ombor qiymati, bugungi tushum, sotuvlar soni, kam qolgan mahsulotlar, 7 kunlik savdo diagrammasi va so‘nggi harakatlar.
- **Mahsulotlar** — kartochka qo‘shish/tahrirlash/o‘chirish, kategoriya, kelish va sotuv narxi, qoldiq, minimal zaxira, qidiruv, filtr va saralash.
- **Kirim** — yetkazib beruvchi va hujjat raqami bilan partiya qabul qilish; qoldiq va o‘rtacha tannarx avtomatik qayta hisoblanadi.
- **Chiqim** — yaroqsiz holat, qaytarish yoki inventarizatsiya farqini sababi bilan hisobdan chiqarish.
- **Sotuv (kassa)** — kilogramm bo‘yicha savat, qoldiqni nazorat qilish, Naqd/Karta/Nasiya to‘lovi, chekni ko‘rish va chop etish.
- **Hisobotlar** — davr bo‘yicha tushum, sof foyda, chiqim va kirim; ombor bahosi, harakatlar tarixi hamda CSV eksport.
- **Ma’lumotlar** — brauzerning `localStorage` xotirasida saqlanadi; demo ma’lumotlarni bir bosishda tiklash mumkin.

## 🛠 Texnologiyalar

- HTML5 (semantik tuzilma, inline SVG ikonkalar)
- CSS3 (responsive dizayn, `@media print` orqali chek chop etish)
- JavaScript (ES6+, tashqi kutubxonalarsiz)
- `localStorage` (ma’lumotlarni saqlash)
- GitHub Actions (CI) va GitHub Pages (demo hosting)

## 🚀 Ishga tushirish

1. Repozitoriyani klon qiling yoki `index.html` faylini yuklab oling.
2. `index.html` faylini istalgan zamonaviy brauzerda oching — ilova tashqi serverga muhtoj emas.
3. Yoki jonli demo sahifasidan foydalaning: <https://bahodir236.github.io/meva-sabzavot-ombor/>.

## 📁 Loyiha tuzilmasi

```text
meva-sabzavot-ombor/
├── index.html                  # Baraka web ilovasi (bitta fayl)
├── README.md                   # Loyiha tavsifi
├── .github/workflows/ci.yml    # GitHub Actions CI pipeline
└── docs/
    ├── preview.png             # Boshqaruv paneli ko‘rinishi
    ├── Texnik_topshiriq.docx
    ├── L1_Loyiha_xartiyasi_va_repozitoriy.docx
    ├── L2_User_story_va_Planning_Poker.docx
    ├── L3_Jira_sprint_backlog_va_Pull_Request.docx
    ├── L4_Gantt_va_risk_registri.docx
    ├── L5_Code_Review_va_GitHub_Actions_CI.docx
    ├── L6_Sprint_retrospektivasi_va_burndown.docx
    └── L7_COCOMO_MLOps_va_yakuniy_himoya.docx
```

## 📚 Loyiha hujjatlari

| Hujjat | Tavsif |
|---|---|
| [Texnik topshiriq](docs/Texnik_topshiriq.docx) | Loyiha maqsadi, talablari, ma’lumotlar modeli va qabul mezonlari |
| [L1 — Loyiha xartiyasi](docs/L1_Loyiha_xartiyasi_va_repozitoriy.docx) | Loyiha xartiyasi, GitHub repozitoriyasini yaratish va sozlash |
| [L2 — User story va Planning Poker](docs/L2_User_story_va_Planning_Poker.docx) | Foydalanuvchi hikoyalari, qabul mezonlari, hikoya ballari |
| [L3 — Jira, sprint va Pull Request](docs/L3_Jira_sprint_backlog_va_Pull_Request.docx) | Backlog, sprintlar, branch va Pull Request amaliyoti |
| [L4 — Gantt va risklar](docs/L4_Gantt_va_risk_registri.docx) | Gantt diagrammasi va risk registri |
| [L5 — Code Review va CI](docs/L5_Code_Review_va_GitHub_Actions_CI.docx) | Kod ko‘rib chiqish va GitHub Actions pipeline |
| [L6 — Retrospektiva va burndown](docs/L6_Sprint_retrospektivasi_va_burndown.docx) | Sprint retrospektivasi va burndown tahlili |
| [L7 — COCOMO, MLOps va himoya](docs/L7_COCOMO_MLOps_va_yakuniy_himoya.docx) | Hajm bahosi, MLOps rejasi va yakuniy himoya |

## ✅ Sifat nazorati (CI)

Har bir `main` ga push va Pull Request’da **GitHub Actions** workflow ishga tushadi:

1. Repozitoriyani checkout qilish (`actions/checkout@v4`);
2. Node.js 22 muhitini o‘rnatish (`actions/setup-node@v4`);
3. `index.html` tarkibida zaruriy bo‘limlar va funksiyalar mavjudligini tekshirish;
4. inline JavaScript sintaksisini `new Function(...)` orqali tekshirish;
5. tashqi CDN resurslari yo‘qligi va fayl hajmini nazorat qilish.

## 📄 Litsenziya

O‘quv loyihasi sifatida tayyorlangan. Muallif: **Saparov Baxadir Babajanovich**, 2026-yil.
