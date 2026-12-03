# Santa's Little Helper – inštalácia na iPhone (bez Macu)

Aplikácia je webová (PWA). Aby fungoval mikrofón a fotoaparát, musí bežať na adrese **https://**.
Najjednoduchšie a zadarmo je to cez GitHub Pages:

1. Vytvorte si účet na https://github.com (ide to aj z iPhonu v Safari).
2. Vytvorte nový repozitár, napr. `little-helper`, nastavte ho ako **Public**.
3. Kliknite **Add file › Upload files** a nahrajte všetky súbory z tohto ZIP balíka:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
4. V repozitári: **Settings › Pages › Branch: main › / (root) › Save**.
5. Po 1 – 2 minútach bude aplikácia na adrese `https://VASE-MENO.github.io/little-helper/`.
6. Otvorte túto adresu v **Safari** na iPhone › tlačidlo **Zdieľať** › **Pridať na plochu**.

Na ploche sa objaví červená ikona s mikrofónom. Pri prvom nahrávaní povoľte mikrofón.

## Dôležité nastavenia iPhonu
- **Nastavenia › Siri › Diktovanie** musí byť zapnuté (živý prepis používa rozpoznávanie reči od Apple).
- Na klávesnici pridajte jazyky SK, CZ, DE, EN (Nastavenia › Všeobecné › Klávesnica), aby fungovalo diktovanie poznámok vo všetkých jazykoch.

## Ako sa používa
- **Nový meeting** › názov, účastníci, jazyk › Spustiť nahrávanie.
- Počas nahrávania: prepínanie jazyka (SK/CZ/DE/EN), **★ Dôležité** označí moment, **Fotiť** / **Galéria** pridá obrázok, poznámky sa dajú písať alebo diktovať.
- **Ukončiť** › aplikácia vytvorí zhrnutie a dôležité body (rozhodnutia, úlohy, označené momenty). Všetko sa dá upraviť.
- **PDF zápis** › vytvorí PDF a otvorí ponuku Zdieľať (Uložiť do Súborov, Mail, AirDrop…).

## Obmedzenia
- Obrazovka musí zostať zapnutá a aplikácia otvorená – iPhone webovým aplikáciám nedovolí nahrávať na pozadí.
- Živý prepis zabezpečuje Apple; kvalita v SK/CZ je slabšia ako v EN/DE. Zvukový záznam sa ukladá vždy, aj keď prepis nefunguje.
- Zhrnutie vytvára jednoduchý algoritmus v telefóne (bez AI v cloude), takže je to výber najdôležitejších viet, nie prepísaný text.
- Záznamy sú uložené len v tomto telefóne.
- PDF potrebuje pri prvom použití internet (stiahne si knižnicu), potom funguje aj offline.
