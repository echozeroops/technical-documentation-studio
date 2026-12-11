# Tablica odbiorów — odbiór jednej usługi Docker Compose

**TDS-PILOT-002 · wewnętrzne symulowane zlecenie**

## Zadanie

Przygotować runbook, krótką kartę dyżurnego i protokół walidacji dla technika pierwszej linii, który ma rozpoznać właściwe wydanie usługi i podjąć decyzję o odbiorze. Kryteria i odbiór ustalono z symulowanym klientem.

## Co wykazano

W kontrolowanym środowisku wykonano cztery próby L3: start, restart, uruchomienie negatywnego wariantu i powrót do właściwego wydania. Po restarcie prawidłowy wynik otrzymano po 10,797 s przy limicie 60 s. W negatywie HTTP 200 z błędną treścią oznaczało STOP. Przed zamknięciem próby potwierdzono poprawne wydanie po powrocie do wariantu bazowego.

## Rezultat i zakres

Wersję Markdown odebrał operator oraz uczestnik pełniący rolę klienta w symulacji. Późniejsze cztery PDF zaakceptowano osobno pod względem wizualnym. **LAB VERIFIED** dotyczy wykonanych prób B. **L4 NOT EXECUTED. RELEASE READY NOT GRANTED.** Projekt nie stanowi referencji handlowej.

[Portfolio kompetencji PDF](../portfolio/TDS-CAPABILITY-PORTFOLIO-v1.0-PUBLIC.pdf).
