# Restic — kopia zapasowa i odtworzenie

**TDS-DEMO-001 · wewnętrzna demonstracja techniczna**

## Zadanie

Przygotować polską instrukcję, z której operator może wykonać kopię zapasową, odtworzyć odpowiedni stan i sprawdzić, czy odzyskał właściwe dane.

## Jak sprawdzono wynik

Procedurę wykonano za pomocą restic 0.18.0 na Debianie 13.8 amd64. W dwóch pierwotnych przebiegach uzyskano cztery zgodne porównania manifestów po odtworzeniu. Po recenzji wykonano jeden pełny przebieg R1, obejmujący dwa zgodne porównania ścieżek i SHA-256 plików. Pełny odczyt danych repozytorium w R1 zakończył się kodem 0.

## Rezultat i zakres

Powstały instrukcja oraz protokół walidacji. Instrukcja R1 ma status **LAB VERIFIED / TECHNICALLY REVIEWED** w opisanym zakresie. Niezależnego wykonania procedury nie przeprowadzono. Pakiet demonstracyjny ma status **RELEASE READY NOT GRANTED**.

[Portfolio kompetencji PDF](../portfolio/TDS-CAPABILITY-PORTFOLIO-v1.0-PUBLIC.pdf).
