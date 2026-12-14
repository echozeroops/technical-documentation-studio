# Technical Documentation Studio

[English](README.en.md)

Technical Documentation Studio przygotowuje polskojęzyczną dokumentację techniczną dla osób, które wdrażają, utrzymują i przejmują systemy. Dokument opisuje warunki wejścia, sposób rozpoznania poprawnego wyniku i czynności po stwierdzeniu rozbieżności. Przy walidacji wynik wiążemy z konkretną wersją, środowiskiem i dowodem.

[Portfolio kompetencji PDF](portfolio/TDS-CAPABILITY-PORTFOLIO-v1.0-PUBLIC.pdf) · [Próbki dokumentacji](samples/README.md)

## Zakres usług

| Obszar | Rezultat |
| --- | --- |
| Technical Documentation | Runbook, quickstart, instrukcja wdrożeniowa, tutorial lub dokumentacja przekazania. Documentation Engineering obejmuje strukturę, wersje i powiązania między materiałami. |
| Documentation Validation | Wykonanie uzgodnionej procedury i protokół z wynikami. Zakres może objąć Technical Quality Assurance, Deployment Acceptance, Operational Readiness albo przygotowanie materiałów do Technical Handover. |
| Documentation Maintenance | Aktualizacja instrukcji po zmianie wersji, środowiska lub interfejsu oraz ocena wpływu na wcześniejsze dowody. |
| Technical Localization | Polska adaptacja tekstu technicznego zachowująca znaczenie, składnię i przebieg czynności. |

## Kompetencje technologiczne

Próby opisane w portfolio wykonano na Debianie amd64. Obejmowały pracę w CLI, odtworzenie danych z restic oraz odbiór pojedynczej usługi Docker Compose. Warsztat dokumentacyjny obejmuje macOS Intel i środowiska wirtualne, a Ubuntu jest udokumentowanym środowiskiem zaplecza. Środowisko wirtualne Windows można przygotować na życzenie po kwalifikacji wymagań technicznych i licencyjnych. Portfolio nie obejmuje prób wykonanych na Windows.

API, integracje, automatyzacja, AI, LLM, MCP i systemy agentowe to obszary domenowe. ARTEX pokazuje opracowanie dokumentacji w tych obszarach. Zakres ewentualnego wykonania ustala się dla konkretnego interfejsu, wersji i dostępnego środowiska.

## Metodyka

1. Ustalamy odbiorcę, wersje, dostęp, prawa do materiałów i warunki poufności.
2. Uzgadniamy dokumenty, przypadki do wykonania, wyłączenia i kryteria odbioru.
3. Opracowujemy dokumentację i zapisujemy wyniki w uzgodnionym zakresie. Rozróżniamy redakcję, statyczny przegląd techniczny i wykonanie laboratoryjne.
4. Przekazujemy dokumenty z dowodami, ograniczeniami i warunkami aktualizacji. Uzgodnione zmiany zakresu podlegają osobnej ocenie.

### Metodyka i normy

Przy projektowaniu, przeglądzie i testowaniu dokumentacji oprogramowania traktujemy normy [ISO/IEC/IEEE 26514:2022](https://www.iso.org/standard/77451.html) i [ISO/IEC/IEEE 26513:2026](https://www.iso.org/standard/89070.html) jako punkty odniesienia. Zakres weryfikacji i dowody uzgadniamy dla każdego projektu.

## Projekty referencyjne

| Projekt | Co pokazuje |
| --- | --- |
| [Restic](case-studies/restic.md) | Demonstrację kopii zapasowej i odtworzenia danych z porównaniem plików przez SHA-256. |
| [Tablica odbiorów](case-studies/tablica-odbiorow.md) | Wewnętrzne symulowane zlecenie. Runbook, skróconą kartę dyżurnego i walidację startu, restartu, negatywu oraz powrotu usługi. |
| [ARTEX Tutorial PL](case-studies/artex-tutorial-pl.md) | Wcześniejszy publiczny podręcznik operatora i kurs z 24 lekcjami, ćwiczeniami oraz materiałami referencyjnymi. [Publiczne repozytorium ARTEX](https://github.com/echozeroops/artex-tutorial-pl). |

Przykłady opisują zakres dokumentacji i wykonanych prac. Materiały, do których prowadzą odsyłacze zewnętrzne, zachowują warunki swoich wydań.

## Pochodzenie materiałów i prawa

Materiały Technical Documentation Studio powstają z wykorzystaniem narzędzi AI wspierających analizę, produkcję dokumentacji i kontrolę jakości, pod nadzorem operatora projektu.

Wyniki walidacji technicznej odnoszą się do rzeczywiście wykonanych i udokumentowanych prób w określonym środowisku.

Publiczna dostępność repozytorium nie oznacza nadania jego zawartości zbiorczej licencji open source. Prawa i licencje materiałów zewnętrznych pozostają bez zmian.
