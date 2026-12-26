<img width="1920" height="929" alt="ttt" src="https://github.com/user-attachments/assets/9d6e6e37-71c3-4bc6-b275-2dc56180a1b1" />



# 🧠 Logika Műhely

Interaktív, magyar nyelvű logikai és gondolkodásfejlesztő webalkalmazás első osztályos kisiskolásoknak, amely 12 minijátékon keresztül építi a problémamegoldást, a mintafelismerést és a stratégiai gondolkodást.

> **Mottó:** *Logikai játékok, ahol a gondolkodás a kaland* — magyar hangalámondással, olvasási kényszer nélkül, érintőképernyőn és számítógépen egyaránt könnyen kezelhetően.

## ✨ Főbb jellemzők

* **Pedagógiai alapok:** Dienes & Varga Tamás-féle logikai szemlélet, vizuális és téri gondolkodás, valamint végrehajtó funkciók támogatása
* **Olvasásmentes fókusz:** minden feladat meghallgatható magyar hangalámondással
* **Találgatás helyett gondolkodás:** kísérletezésre, hibakeresésre és stratégiára építő mechanikák
* **Mai 3 Kaland:** napi ajánlott, 3 lépéses küldetésblokk haladáskövetéssel (`0/3 kész`)
* **Játékos jutalmazás:** csillagok gyűjtése és jutalomjelvények (pl. „5 a jelvényig”)
* **Fejlécbeli vezérlők:** hangbeállítás, játékajánló/meglepetés indítás és tanári/szülői nézet

## 🎮 Fejlesztő játékok (12 db)

| # | Játék neve | Fókusz / röviden |
| :- | :--- | :--- |
| 1 | **Kovács Műhelye** | Tulajdonságok, formák és kovácsszabályok felfedezése |
| 2 | **Bűvös Útvesztő** | Hibakeresés és útvonalak helyreállítása a labirintusban |
| 3 | **Mérleg-Vásár** | Egyensúlyozás, összehasonlítás és következtetés mérleggel |
| 4 | **Szabály-Kaméleon** | Változó szabályokhoz való alkalmazkodás és figyelem |
| 5 | **Tükör-Vár** | Szimmetria, tükrözés és téri tájékozódás |
| 6 | **Erdei Nyomozó** | Nyomok és kizárásos logika alapján a tettes/állat megtalálása |
| 7 | **Postás Süni** | Útvonaltervezés és kézbesítés feltételek mentén |
| 8 | **Minta-Vonat** | Sorozatok, ismétlődő minták és vagonok kiegészítése |
| 9 | **Kertész Vakond** | Kerti ágyások, térbeli elrendezés és logikai szabályok |
| 10 | **Varázsgép** | Bemenet–kimenet szabályok és titkos átalakítások kitalálása |
| 11 | **Idő-Manó** | Napi ritmus, időrend és órás összefüggések |
| 12 | **Torony-Építő** | Korongok/gyűrűk mozgatása és rendezése szabályok szerint

*(A képernyőmentés alacsony felbontása miatt a kártyák apróbb címkéi és a pontos módszertani címkék a forráskódból pontosítandók.)*

## 📁 Ajánlott projektstruktúra

```text
.
├── index.html            # Főoldal, „Mai 3 Kaland” és kártyarács
├── styles/               # Reszponzív és pasztell tematikus stíluslapok
├── js/
│   ├── app.js            # Állapotkezelés, napi kaland, mentés
│   ├── audio.js          # Magyar hangalámondás és hangeffektek
│   └── games/            # A 12 logikai játék moduljai
└── assets/               # Ikonok, illusztrációk, hangfájlok
