# Modul WHMCS e-Factura de la FireWeb: Automatizare completă cu ANAF, 25% reducere la abonament

Dacă ai un business care folosește WHMCS și te-a scos din minți obligația de a trimite manual facturile în sistemul e-Factura al ANAF, probabil că ai căutat deja o soluție. Ei bine, tocmai ai dat peste ea.

FireWeb, o companie românească cu sedii în Cluj-Napoca și Sibiu, a dezvoltat un modul dedicat integrării WHMCS cu sistemul e-Factura SPV/ANAF. Modulul e listat și pe WHMCS Marketplace, are un changelog activ și, cel mai important, e actualizat constant pentru a ține pasul cu cerințele ANAF.

<img width="2893" height="1591" alt="image" src="https://github.com/user-attachments/assets/de1d83cc-3251-4c6b-bba3-10e07f3fba59" />

---

## Ce face, concret, modulul WHMCS e-Factura?

Pe scurt: trimite facturile tale electronice direct în SPV-ANAF fără să ridici un deget. Dar hai să intrăm puțin în detalii, că sunt câteva chestii care merită menționate.

**Trimitere automată și manuală** — Poți seta trimiterea automată prin cron-ul WHMCS sau poți trimite manual, factură cu factură, dacă preferi controlul total.

**Integrare OAuth cu ANAF** — Autentificarea se face prin OAuth, tokenurile se reînnoiesc automat zilnic prin cron, fără să trebuiască să intri tu în sistem să „dai refresh".

**Facturi B2C cu CNP anonimizat** — De la 1 ianuarie 2025, e-Factura include și persoane fizice. Modulul suportă transmiterea cu CNP-ul anonimizat `0000000000000` (format 13 zerouri), conform noilor prevederi legale.

**Gestionarea facturilor primite de la furnizori** — Nu doar trimiți, ci și primești. Facturile de la furnizori apar direct în WHMCS, cu filtre, detalii companie și sume.

**Mesagerie SPV integrată** — Tot istoricul comunicărilor cu ANAF e accesibil din interfața WHMCS, cu alerte automate când primești comentarii sau mesaje noi.

**Suport pentru facturare în valută** — Sistemul e-Factura obligă transmiterea valorii TVA în RON chiar dacă factura e în euro sau altă valută. Modulul rezolvă asta printr-un sistem flexibil de mapare a cursului valutar.

👉 [Descoperă toate funcționalitățile modulului e-Factura](https://my.fireweb.ro/aff.php?aff=10)

---

## Prețuri și variante disponibile

Iată un tabel comparativ cu cele trei opțiuni disponibile:

| Variantă | Preț | Taxă inițială / suport instalare | Actualizări & suport | Ideal pentru |
|---|---|---|---|---|
| **Abonament lunar** | ~~15.90 EUR~~ **11.93 EUR**/lună *(cu cupon EFACTURA)* | 44.25 EUR | Incluse pe toată durata abonamentului | Companii care vor flexibilitate |
| **Abonament anual** | **159 EUR**/an | 44.25 EUR | Incluse pe toată durata abonamentului | Economie de 2 luni față de lunar |
| **One-Time (cod compilat)** | **345 EUR** | — | Opțional, 49 EUR/an | Plată unică, fără abonament |
| **Cod Sursă** | **1.475 EUR** | — | Opțional, 99 EUR/an | Max. 3 instalări, uz intern companie |

> 💡 **Cuponul activ acum:** Folosește codul **EFACTURA** la achiziție și ai abonamentul lunar cu **25% reducere timp de 1 an**. Prețul scade de la 15,90 EUR la **11,93 EUR/lună**. Toate prețurile sunt fără TVA.

👉 [Cumpără cu reducere 25% — abonament lunar](https://my.fireweb.ro/cart.php?a=add&pid=22&carttpl=fw_cart&promocode=EFACTURA)

---

## Ce spun utilizatorii

Pe WHMCS Marketplace, recenziile sunt cât se poate de clare:

- „*Un modul foarte bine realizat, care funcționează impecabil și este actualizat constant conform cerințelor ANAF.*"
- „*În mod clar cel mai bun și profesional modul WHMCS pentru e-Factura. Suportul oferit este foarte bun, discuți direct cu dezvoltatorul.*"
- „*Un modul excelent! Suportul tehnic este unul profesional iar instalarea foarte simplă. Recomand cu mare plăcere.*"

Un lucru care iese în evidență din recenzii: suportul tehnic. Când dai de o problemă, nu ajungi la un call center undeva, ci discuți direct cu echipa care a construit modulul. Asta contează mai ales când ANAF mai schimbă câte ceva și trebuie rezolvat rapid.

---

## Compatibilitate

Modulul funcționează cu WHMCS 7.7 și WHMCS 8.x, inclusiv versiunea 8.12 cu PHP 7.4 până la 8.2. Ultima versiune lansată este **1.6.5**, din 9 Mai 2025.

---

## Pentru cine e potrivit?

- Hosting provideri și reselleri din România care emit facturi fiscale prin WHMCS
- Companii care facturează atât persoane juridice (B2B) cât și persoane fizice (B2C)
- Firme care emit facturi în valută (EUR, USD) și au nevoie de convertire automată la RON pentru TVA
- Oricine vrea să scape definitiv de trimiterea manuală în SPV-ANAF

Dacă ești deja pe WHMCS și activezi în România, modulul nu e o opțiune, e practic o necesitate — mai ales că obligațiile legale privind e-Factura continuă să se extindă. Varianta cu abonament e accesibilă chiar și pentru firme mai mici, iar cu cuponul activ de reducere 25%, calculul devine și mai simplu.

👉 [Vezi toate opțiunile disponibile și pornește configurarea](https://my.fireweb.ro/aff.php?aff=10)
