# Digitális számlafeldolgozás – automatizálási pilot

**Hogyan lehet a számlák ismétlődő adatbevitelét átláthatóbbá tenni úgy, hogy az eltéréseknél ember dönthessen?** Ez a pilot egy lehetséges megoldást mutat be: a beérkező PDF-ből adatokat olvas ki, ellenőrzi azokat, naplózza az eredményt és értesítést küld.

> **Az oldalon látható számlaadatok és nevek fiktívek.** Az ábrák szemléltető folyamatábrák, nem a felület képernyőfelvételei. A fizetési köteg kizárólag szimuláció: nem történik banki utalás.

## Miért készült?

A számlák kézi rögzítése ismétlődő munka, az eltérések utólagos visszakeresése pedig időigényes lehet. A pilot célja annak bemutatása, hogyan kapcsolható össze az automatizált adatkinyerés, az ellenőrzés és az emberi felülvizsgálat egy követhető munkafolyamatban. Nem mértem vele tényleges munkaidő-megtakarítást vagy üzemi teljesítményt.

## Így működik

### 1. Beérkezés

A folyamat Drive-mappába feltöltött, szövegréteggel rendelkező PDF-et kezel. A bemutató saját, fiktív számlát használ.

![Fiktív számla érkezik a Drive-mappába](images/01-beerkezes.svg)

### 2. Kinyerés és ellenőrzés

A Python kiolvassa a PDF szövegét, majd a DeepSeek modelltől strukturált számlaadatokat és forrásidézeteket kér. Az alkalmazás ellenőrzi többek között a dátumokat, a pénznemet, a forrásban megtalálható bizonyítékokat és az összegek összefüggését.

![Számlaadatok kinyerése és ellenőrzése](images/02-kinyeres.svg)

### 3. Napló és értesítés

Az eredmény Google Sheets naplóba kerül. A Gmail mellett opcionális Telegram-értesítés is beállítható; a két csatorna kézbesítési állapota külön követhető. Bizonytalan küldésnél a rendszer nem próbálkozik újra automatikusan.

![Naplózás és fiktív értesítési állapotok](images/03-naplo.svg)

### 4. Emberi felülvizsgálat

Eltérés esetén a számla felülvizsgálatra kerül. Az ellenőrző személy javíthatja az adatokat, jóváhagyhatja vagy elutasíthatja a tételt; a gépi eredmény megőrződik. Az azonos tartalmú ismételt feltöltés duplikátumként jelenik meg.

![Felülvizsgálat és emberi döntés](images/04-felulvizsgalat.svg)

### 5. Szimulált fizetési köteg

Egy alkalmas számlát külön fizetési jóváhagyás után helyi szimulált kötegbe lehet tenni. A példa egy 12 700 HUF-os fiktív tételt mutat. A rendszer nem készít banki fájlt és nem indít utalást.

![Külön jóváhagyás és szimulált köteg](images/05-koteg.svg)

## Mit sikerült ellenőrizni?

- Egy tíz PDF-ből álló tanfolyami mintán 2026. december 11-én **9 helyes automatikus elfogadás**, egy felülvizsgálat és **0 téves automatikus elfogadás** született. A helyesen elfogadott minták között HUF, EUR és USD is szerepelt. Ez a konkrét mintára és futásra érvényes eredmény, nem általános pontossági mérés.
- Egy fiktív számla élő n8n-próbájában mind a nyolc vizsgált mező egyezett; a Gmail és a Telegram kézbesítési állapota egyaránt `SENT` lett.
- Egy külön jóváhagyott szintetikus számlából helyi, egytételes, 12 700 HUF-os szimulált köteg készült, amelyet a helyi nyilvántartásban visszaellenőriztünk.

## Technikai megvalósítás

A folyamat két módon valósul meg: **n8n** vizuális workflow-ként és külön **Python**-feldolgozóként. A közös kiolvasó a PDF szövegét dolgozza fel, a DeepSeek válaszát ellenőrzi, és az eredményt a Google Drive, Sheets és Gmail szolgáltatásokhoz kapcsolja. A Telegram opcionális csatorna. Az ismétlődő tartalom felismerését tartalmi hash támogatja; a szimulált köteg helyi SQLite-nyilvántartást használ, külön jóváhagyással és a módosított adatok ellenőrzésével.

## Határok és továbbfejlesztés

A pilot nem használ OCR-t, és nem dolgozza fel közvetlen bemenetként a Gmail-mellékleteket. A modell a PDF kiolvasott szövegét megkapja, ezért a nyilvános demóhoz kizárólag szintetikus adatokat használunk. A helyi kötegnyilvántartás nem osztott banki rendszer, és a Sheet beolvasása nem zárolja a távoli adatokat; valódi fizetés előkészítésére nem alkalmas.

A megoldás portfóliócélú pilot, nem éles pénzügyi rendszer. A bemutató repository csak a leírást és a szemléltető ábrákat tartalmazza.
