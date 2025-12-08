# 🧊 Climate Dynamics PDF Parser

**Autor**: Patrik Mandić  
**Kolegij**: Uvod u teorijsko računarstvo  
**Ak. godina**: 2025./2026.  
**Nositelj predmeta**: Prof. dr. sc. Sanda Martinčić-Ipšić  
**Asistent**: Andrija Poleksić, mag. inf.

---

## 🌍 Opis projekta

Ovaj projekt implementira **automatizirano parsiranje znanstvenih radova** preuzetih s časopisa [*Climate Dynamics*](https://link.springer.com/journal/382/).  
Iz *open-access* članaka (svezak 64, godina 2024., ukupno 183 članaka) dohvaćaju se PDF datoteke, analiziraju i pretvaraju u strukturirane formate podataka (JSON, CSV, XML, YAML).

Cilj je demonstrirati **web scraping**, **rad s PDF dokumentima**, **obradu teksta**, **paralelno procesiranje** i **serijalizaciju podataka** u više formata.

---

## ⚙️ Korištene biblioteke

Projekt koristi sljedeće Python biblioteke:

| Biblioteka | Uloga |
|-------------|-------|
| `requests` | Preuzimanje HTML stranica i PDF datoteka |
| `BeautifulSoup` | Parsiranje HTML strukture i ekstrakcija linkova |
| `pdfminer` | Pretvaranje PDF-a u tekstualni/HTML oblik radi analize |
| `multiprocessing` | Paralelna obrada datoteka na svim jezgrama računala |
| `json`, `csv`, `yaml`, `dicttoxml` | Serijalizacija rezultata u više formata |
| `re` | Regularni izrazi za prepoznavanje uzoraka (datumi, reference...) |
| `datetime` | Formatiranje datuma |
| `os`, `io`, `builtins` | Rad s datotekama i tokovima podataka |
| `typing`, `TypedDict` | Jasnije definiranje struktura podataka |

---

## 🧩 Struktura projekta

### 1. **Web Scraping**
S pomoću `requests` i `BeautifulSoup` dohvaćaju se stranice s popisom članaka.  
Filtriraju se samo *open-access* članci, a zatim se generiraju direktni linkovi za preuzimanje PDF-ova.

### 2. **Preuzimanje PDF-ova**
Svaki članak preuzima se u direktorij `documents/`, koristeći naziv datoteke iz DOI identifikatora.

### 3. **Analiza PDF dokumenata**
Funkcija `analyze_pdf()`:
- Parsira PDF u HTML oblik pomoću `pdfminer`
- Ekstrahira ključne elemente:
  - ✅ **Naslov**
  - ✅ **Autore**
  - ✅ **Datume (primljen, prihvaćen, objavljen)**
  - ✅ **Sažetak (Abstract)**
  - ✅ **Sadržaj (naslovi, podnaslovi, tekst)**
  - ✅ **Reference**

Posebna klasa `AnalysisError` olakšava hvatanje i ispis grešaka po datotekama.

### 4. **Paralelizacija**
Cjelokupno parsiranje PDF-ova izvodi se pomoću `multiprocessing.Pool`, što znatno ubrzava obradu velikog broja dokumenata.

### 5. **Izvoz rezultata**
Svi prikupljeni podaci serijaliziraju se u četiri formata:

- **`result.json`**
- **`result.csv`**
- **`result.xml`**
- **`result.yaml`**

---

## ⚠️ Problemi sa rezultatima

| Problem                                             | Opis                                                                                                                                                                                 |
|----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2 PDF-a se ne parsiraju koretkno | Kao što je spomenuto u samome kodu postoje dvije iznimke PDF-a koji su se loše parsirali,sve riječi bi bile spojene u jednu. Pokušao sam koristiti posebne postavke za njih, ali čak i uz posebne postavke rezultat parsiranja ne bi bio kvalitetan, riječi bi se tada odvajale čak i kad nema razmaka.|
| Neke reference nisu parsirane                                   | Nekih 15-ak dokumenata ima praznu listu za reference. Razlog tome je što se na nekim dokumentima tekst referenci lošije parsira zbog sitnijih slova, zbog toga regularni izrazi ne prepoznaju definiranu strukturu referenca.|
| Redoslijed sdržaja | Zbog slika i grafova u tekstu, ponekad *pdfminer* krivo procijeni redoslijed paragrafa, pa sadržaj može imati krivi redoslijed na nekoliko mijesta. To je evidentno u dokumntima gdje je npr. podnaslov *3.4 ...* prvi pod naslovom *4 ...*. |
---

*~ ChatGPT (generirano iz bilježnice)*
