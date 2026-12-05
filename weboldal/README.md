# TecForce – "Legutóbbi munka" poszt (kapumotor-telepítés)

Ezek a fájlok a tecforce.ro-ra készültek. Az oldal forráskódja nincs ebben a repóban, ezért kész, beilleszthető darabok.

| Fájl | Hova kerül az oldalon |
|---|---|
| `munkaink/kapu-motor-telepites/index.html` | új oldal: `/munkaink/kapu-motor-telepites/` (magyar) |
| `ro/lucrari/instalare-motor-poarta/index.html` | új oldal: `/ro/lucrari/instalare-motor-poarta/` (román) |
| `images/ref/*.jpg` | a webhely `/images/ref/` mappájába |
| `reszletek/fooldali-csalogato*.html` | főoldal, a Referenciák szakasz elé (HU: `/`, RO: `/ro/`) |
| `reszletek/referencia-kartya*.html` | a Referenciák rácsába, a többi kártya mellé |

Kitöltendő: a referenciakártyában `[TELEPÜLÉS]` / `[MEGYE]` (RO: `[LOCALITATE]` / `[JUDEȚ]`).
Ellenőrizendő: a "Motorline Persa" név és az "alsó kihajtású" kifejezés, valamint a záró bekezdés ("a próba aznap este").
Ne felejtsd: a `sitemap.xml`-be vedd fel a két új oldalt, és a főoldali CSP (`img-src 'self'`) miatt a képeknek a saját tárhelyen kell lenniük.
Az oldalak a site saját CSS-ét és fejlécét/láblécét használják (`/assets/site.3995819115.css`); ha az építés új hash-t ad a CSS-nek, frissítsd a `<link>`-et.
