# Raport bezpieczeństwa obrazów kontenerowych

- **Data skanu:** 2026-12-03
- **Wersja Trivy:** 0.76.0

## Podsumowanie podatności (HIGH / CRITICAL)

| Obraz | Rozmiar | Wszystkie (HIGH / CRITICAL) | Z dostępną poprawką (`--ignore-unfixed`) |
| :--- | :---: | :---: | :---: |
| `breach-checker-backend:dev` | `<238MB>` | `<54> (HIGH: <54>, CRITICAL: <0>)` |
| `breach-checker-backend:dev - ignore` | `<238MB>` | `<1> (HIGH: <1>, CRITICAL: <0>)` |
| `breach-checker-backend:prod` | `<238MB>` | `<54> (HIGH: <54>, CRITICAL: <0>)` |
| `breach-checker-backend:prod - ignore` | `<238MB>` | `<1> (HIGH: <1>, CRITICAL: <0>)` |
| `breach-checker-frontend:przed` | `<102MB   >` | `<13> (HIGH: <13>, CRITICAL: <0>)` | 
| `breach-checker-frontend:przed - ignore` | `<102MB   >` | `<13> (HIGH: <13>, CRITICAL: <0>)` | 
| `breach-checker-frontend:prod` | `<102MB   >` | `<13> (HIGH: <13>, CRITICAL: <0>)` | 
| `breach-checker-frontend:prod - ignore` | `<102MB   >` | `<13> (HIGH: <13>, CRITICAL: <0>)` | 

## Decyzje projektowe

W obrazach produkcyjnych zastosowano budowanie wieloetapowe (`multi-stage build`) z minimalnymi obrazami bazowymi (`slim` dla backendu oraz `alpine` dla frontendu) i wymuszono pobranie ich najnowszych wersji flagą `--pull`. Pozostałe wykryte podatności bez dostępnej poprawki (*unfixed*) pochodzą z pakietów systemowych upstreamowych obrazów bazowych (m.in. bibliotek systemowych Debiana), dla których opiekunowie dystrybucji nie wydali jeszcze łatki bezpieczeństwa. Ponieważ dla tych luk nie istnieje obecnie bezpieczniejsza wersja pakietu, zostały one zaakceptowane jako ryzyko akceptowalne w środowisku uruchomieniowym. Skanowanie obrazów zostanie powtórzone przy kolejnej aktualizacji zależności lub obrazów bazowych (oraz cyklicznie co tydzień).