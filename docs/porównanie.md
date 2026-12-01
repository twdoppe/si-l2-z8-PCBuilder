# Szczegółowa analiza porównawcza: System Ekspertowy PC Builder vs Gotowe Zestawy Sklepowe (Punkt Odniesienia)

## 1. Metodologia i zakres porównania
Porównanie przeprowadzono na **8 przypadkach testowych** podzielonych na dwa główne segmenty zastosowań:
- **Segment Gaming (warianty 01–04, budżety 7 000–10 000 PLN):** pełne konfiguracje wygenerowane przez nasz system zestawione z gotowymi komputerami gamingowymi ze sklepów Komputronik, x-kom oraz OleOle!.
- **Segment Work / Office (warianty 05–08, budżety 5 000–6 500 PLN):** konfiguracje biurowe/stacje robocze oparte na zintegrowanym układzie graficznym (iGPU), zestawione z komputerami biznesowymi ze sklepów Komputronik, dell24.pl oraz x-kom.

---

## 2. Zestawienie szczegółowe: Dlaczego w każdym przypadku wyszedł taki wynik?

### Grupa A: Gaming (7 000 – 10 000 PLN)

#### **01 · Budżet 7 000 PLN (Gaming)**
- **Nasz system (`6 863 PLN`):** AMD Ryzen 7 7800X3D (8 rdzeni / 16 wątków, 3D V-Cache) + AMD Radeon RX 7800 XT 16 GB + 32 GB RAM DDR5 + SSD 1 TB + PSU 750 W.
- **Punkt odniesienia (Komputronik LEVEL GO F02):** Intel Core Ultra 5 225F (10 rdzeni) + NVIDIA GeForce RTX 5060 8 GB + 16 GB RAM + SSD 1 TB.
- **Werdykt i przyczyna wyniku: Wygrana naszego systemu.**
  - *Dlaczego tak wyszło:* W presecie Gaming nasz silnik przeznacza **45% budżetu na GPU** i **22% na CPU**, a dodatkowo aktywuje **regułę Anti-Bottleneck** oraz **Rollover** (przeniesienie zaoszczędzonych środków na 32 GB RAM i dysk PCIe 5.0). Sklep w tej samej cenie montuje budżetowy układ RTX 5060 z zaledwie **8 GB VRAM**, podczas gdy nasz system dobiera RX 7800 XT z **16 GB VRAM (2× więcej pamięci)** oraz wyspecjalizowany procesor z pamięcią 3D V-Cache. Jedynym minusem naszej konfiguracji jest starsza generacja GPU (RDNA 3) i wyższe TDP.

#### **02 · Budżet 8 000 PLN (Gaming)**
- **Nasz system (`7 863 PLN`):** AMD Ryzen 7 7800X3D + NVIDIA GeForce RTX 4070 Ti 12 GB + 32 GB RAM DDR5 + SSD 1 TB + PSU 750 W.
- **Punkt odniesienia (x-kom SMX SE Ukiyo):** Intel Core i5-14400F (10 rdzeni) + NVIDIA GeForce RTX 5060 Ti + 32 GB RAM + SSD 1 TB.
- **Werdykt i przyczyna wyniku: Wygrana naszego systemu.**
  - *Dlaczego tak wyszło:* Dzięki zwiększeniu budżetu o 1 000 PLN pula na GPU wzrosła na tyle, że reguły wybrały kartę wyższej klasy (RTX 4070 Ti) oraz procesor Ryzen 7 7800X3D, który w grach wyraźnie przewyższa biurowo-budżetowy model Core i5-14400F. Sklep oferuje nowszą architekturę Blackwell (RTX 5060 Ti), ale niższą półkę wydajnościową układu graficznego i słabszy procesor.

#### **03 · Budżet 9 000 PLN (Gaming)**
- **Nasz system (`8 893 PLN`):** AMD Ryzen 7 9850X3D + AMD Radeon RX 9070 XT 16 GB + 32 GB RAM DDR5 + SSD 2 TB + PSU 850 W.
- **Punkt odniesienia (OleOle! HP OMEN 35L):** AMD Ryzen 7 8700F (8 rdzeni, okrojony cache L3 16 MB) + AMD Radeon RX 9060 XT + 16 GB RAM + SSD 1 TB.
- **Werdykt i przyczyna wyniku: Zdecydowana wygrana naszego systemu.**
  - *Dlaczego tak wyszło:* W budżecie 9 000 PLN nasz system odblokowuje flagową generację gamingową (Ryzen 7 9850X3D + RX 9070 XT 16 GB), dodaje 2× więcej RAM (32 GB vs 16 GB) oraz 2× większy dysk (2 TB vs 1 TB). Gotowy zestaw HP OMEN zawiera natomiast budżetowy procesor Ryzen 7 8700F (z obciętą pamięcią podręczną L3) i kartę o segment niższą (RX 9060 XT), ponieważ dużą część ceny pochłania marża producenta OEM.

#### **04 · Budżet 10 000 PLN (Gaming)**
- **Nasz system (`9 864 PLN`):** AMD Ryzen 7 9850X3D + NVIDIA GeForce RTX 5070 Ti 16 GB + 64 GB RAM DDR5 + SSD 1 TB + PSU 850 W. 
- **Punkt odniesienia (Komputronik LEVEL GO F20):** Intel Core Ultra 5 225F + NVIDIA GeForce RTX 5060 + 32 GB RAM + SSD 2 TB.
- **Werdykt i przyczyna wyniku: Zdecydowana wygrana naszego systemu.**
  - *Dlaczego tak wyszło:* Jest to najbardziej jaskrawy przykład przewagi systemu regułowego nad gotowymi zestawami sklepowymi. Sklep w budżecie 10 000 PLN oferuje te same podstawowe podzespoły co w wariancie za 7 000 PLN (Ultra 5 225F + RTX 5060), podbijając jedynie pojemność RAM i dysku. Nasz silnik proporcjonalnie skaluje alokację (45% na GPU, 22% na CPU) i dzięki mechanizmowi Rollover dobiera RTX 5070 Ti 16 GB, flagowego Ryzena 9850X3D oraz aż **64 GB RAM DDR5**.

---

### Grupa B: Work / Office (5 000 – 6 500 PLN)

#### **05 · Budżet 5 000 PLN (Office)**
- **Nasz system:** Intel Core Ultra 7 270K Plus (24 rdzenie, 3.7–5.5 GHz, 125 W TDP) + iGPU.
- **Punkt odniesienia (Komputronik Lenovo IdeaCentre Tower):** Intel Core Ultra 7 265 (20 rdzeni, 65 W TDP) + iGPU.
- **Werdykt i przyczyna wyniku: Remis ze wskazaniem na nasz system.**
  - *Dlaczego tak wyszło:* W trybie Office silnik przypisuje **0% budżetu na dedykowane GPU** i aż **40% na procesor**, dzięki czemu sięga po odblokowany model z 24 rdzeniami (+20% więcej rdzeni niż w sklepie). Jednak gotowy Lenovo IdeaCentre oferuje w tej cenie fabrycznie wyciszoną, kompaktową obudowę, niższy pobór energii (65 W vs 125 W) i gotowość do pracy po wyjęciu z pudełka, co równoważy przewagę rdzeni.

#### **06 · Budżet 5 500 PLN (Office)**
- **Nasz system:** Intel Core i7-14700K (20 rdzeni, 3.4–5.6 GHz, 125 W TDP) + iGPU.
- **Punkt odniesienia (dell24.pl DELL Pro Slim SFF):** Intel Core i5-14500 (14 rdzeni, 65 W TDP) + iGPU.
- **Werdykt i przyczyna wyniku: Wygrana naszego systemu.**
  - *Dlaczego tak wyszło:* Sklep biznesowy wycenia kompaktową obudowę SFF oraz 3-letni serwis gwarancyjny Dell ProSupport, oszczędzając na procesorze (i5-14500 z 14 rdzeniami). Nasz silnik cały zaoszczędzony budżet (brak GPU) kieruje w moc obliczeniową CPU, zapewniając **o 43% więcej rdzeni** (20 vs 14) oraz znacznie wyższe taktowanie w trybie Turbo.

#### **07 · Budżet 6 000 PLN (Office)**
- **Nasz system:** Intel Core i7-14700 (20 rdzeni, 2.1–5.4 GHz, 65 W / 219 W MTP, chłodzenie box Intel Laminar RM1) + iGPU.
- **Punkt odniesienia (Komputronik Lenovo ThinkStation P3 Tower Gen 2):** Intel Core Ultra 7 265 (20 rdzeni, architektura Arrow Lake) + iGPU.
- **Werdykt i przyczyna wyniku: Lekka przewaga sklepu (nasz zestaw wypada nieco gorzej).**
  - *Dlaczego tak wyszło:* W tym konkretnym przypadku oba procesory mają identyczną liczbę rdzeni (20), więc nasz system nie uzyskuje przewagi wielowątkowej. Jednocześnie zestaw sklepowy to certyfikowana stacja robocza oparta na **nowszej o generację architekturze Arrow Lake** (Core Ultra 7 265), która jest chłodniejsza i bardziej energooszczędna niż starsza 14. generacja Intela dobrana z naszej bazy (dodatkowo z podstawowym chłodzeniem boxowym).

#### **08 · Budżet 6 500 PLN (Office)**
- **Nasz system:** Intel Core i9-14900KS (24 rdzenie, 3.2–6.2 GHz, 150 W / 253 W MTP) + iGPU.
- **Punkt odniesienia (x-kom Dell Pro Tower Essential):** Intel Core Ultra 7 265K (20 rdzeni, 3.9–5.5 GHz, 125 W TDP) + iGPU.
- **Werdykt i przyczyna wyniku: Remis.**
  - *Dlaczego tak wyszło:* Nasz system wybiera najmocniejszy procesor z bazy (24 rdzenie, taktowanie do 6.2 GHz, czyli **+20% więcej rdzeni** niż w Dellu), co daje wyższą surową moc obliczeniową. Z drugiej strony Core i9-14900KS generuje ogromne ilości ciepła (do 253 W) i wymaga drogiego chłodzenia, podczas gdy sklep oferuje nowszą generację Arrow Lake o znacznie lepszej kulturze pracy.

---

## 3. Sposób przeliczenia wyników na wartości procentowe (metodyka obliczeń)

Aby przedstawić przewagę systemu w jednej, obiektywnej mierze względem punktu odniesienia (zestawów sklepowych), surową specyfikację techniczną przeliczono na wartości procentowe według trzech poniższych wzorów:

1. **Udział procentowy wygranych, remisów i słabszych wyników (próba $N = 8$ przypadków):**
   - Wzór ogólny: $\text{Udział (\%)} = \left(\frac{\text{Liczba przypadków danej kategorii}}{8}\right) \times 100\%$
   - **Wygrane naszego systemu (5 przypadków: 01, 02, 03, 04, 06):** $\frac{5}{8} \times 100\% = \mathbf{62,5\%}$
   - **Remisy (2 przypadki: 05, 08):** $\frac{2}{8} \times 100\% = \mathbf{25,0\%}$
   - **Przewaga zestawu sklepowego (1 przypadek: 07):** $\frac{1}{8} \times 100\% = \mathbf{12,5\%}$

2. **Względny przyrost pojemności pamięci VRAM w segmencie Gaming (warianty 01–04):**
   - Suma i średnia dla zestawów sklepowych (punkt odniesienia): $8 + 8 + 16 + 8 = 40\text{ GB} \implies \text{średnio } \mathbf{10,0\text{ GB}}$ na zestaw.
   - Suma i średnia dla naszego systemu: $16 + 12 + 16 + 16 = 60\text{ GB} \implies \text{średnio } \mathbf{15,0\text{ GB}}$ na zestaw.
   - Wzór na przyrost procentowy względem punktu odniesienia:
     $$\Delta\text{VRAM (\%)} = \left(\frac{15,0 - 10,0}{10,0}\right) \times 100\% = \frac{5,0}{10,0} \times 100\% = \mathbf{+50,0\%}$$
   - W pojedynczych wariantach 01 i 04 przyrost wynosi: $\frac{16 - 8}{8} \times 100\% = \mathbf{+100\%}$ (czyli **2× więcej** pamięci VRAM).

3. **Względny przyrost liczby rdzeni CPU w segmencie Office (warianty 05–08):**
   - Suma i średnia dla zestawów sklepowych (punkt odniesienia): $20 + 14 + 20 + 20 = 74\text{ rdzenie} \implies \text{średnio } \mathbf{18,5\text{ rdzenia}}$ na zestaw.
   - Suma i średnia dla naszego systemu: $24 + 20 + 20 + 24 = 88\text{ rdzeni} \implies \text{średnio } \mathbf{22,0\text{ rdzenia}}$ na zestaw.
   - Wzór na przyrost procentowy względem punktu odniesienia:
     $$\Delta\text{CPU Cores (\%)} = \left(\frac{22,0 - 18,5}{18,5}\right) \times 100\% = \frac{3,5}{18,5} \times 100\% \approx \mathbf{+18,92\% \approx +19\%}$$
   - W pojedynczych wariantach: w wariancie 06 przyrost wynosi $\frac{20 - 14}{14} \times 100\% \approx \mathbf{+42,9\% \approx +43\%}$, w wariantach 05 i 08 wynosi $\frac{24 - 20}{20} \times 100\% = \mathbf{+20\%}$, a w wariancie 07 wynosi $\frac{20 - 20}{20} \times 100\% = \mathbf{0\%}$.

---

## 4. Syntetyczne podsumowanie liczbowe

| Metryka porównawcza | Nasz system (PC Builder) | Punkt odniesienia (Sklepy) | Różnica i wniosek |
|---|---|---|---|
| **Bilans ogólny (8 przypadków)** | **5 wygranych / 2 remisy / 1 słabszy** | 1 wygrana / 2 remisy / 5 słabszych | **62,5% wygranych** po stronie naszego systemu |
| **Średni VRAM w Gaming (01–04)** | **15,0 GB** (16 / 12 / 16 / 16 GB) | **10,0 GB** (8 / 8 / 16 / 8 GB) | **+50% więcej VRAM** (w wariantach 01 i 04 aż **2× więcej**) |
| **Średnia liczba rdzeni w Office (05–08)** | **22,0 rdzenia** (24 / 20 / 20 / 24) | **18,5 rdzenia** (20 / 14 / 20 / 20) | **+19% więcej rdzeni CPU** (w wariancie 06 aż **+43%**) |
| **Główny atut** | Brak marży sklepowej, wysoka moc CPU/GPU, 32–64 GB RAM | Nowsza generacja układów w części ofert, niższe TDP, cicha obudowa | System wygrywa stosunkiem wydajności do ceny; sklepy nadrabiają energooszczędnością |