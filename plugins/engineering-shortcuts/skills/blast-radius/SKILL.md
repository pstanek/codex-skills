---
name: blast-radius
description: "Analizuje wpływ planowanej lub gotowej zmiany na pośrednich odbiorców, dane i uprawnienia. Użyj do sprawdzenia ryzyka regresji poza samym diffem. Skrót tekstowy /blast-radius."
---

# Blast Radius

Ustal punkt odniesienia i granice zmiany. Przy lokalnej pracy sprawdź indeks Git, katalog roboczy i nowe pliki związane z zadaniem. Dla gałęzi sprawdź bazę porównania. Dla projektu bez kodu nazwij przyjęte założenia.

Prześledź, gdzie poza zmienionym kodem może być widoczny skutek. Uwzględnij pośrednich odbiorców, np. starszego klienta API, zadanie w tle, zapis w cache, uprawnienia innej roli lub dane sprzed migracji. Wybierz założenie o największych konsekwencjach. Sprawdź je najmniejszym bezpiecznym eksperymentem lub istniejącym testem, jeśli zakres na to pozwala.

Oddziel potwierdzone regresje, zagrożenia wykluczone w zbadanym zakresie i pozostałe niewiadome. Przy każdej istotnej pozycji podaj dotkniętą grupę, warunek wystąpienia, skutek i dowód albo sposób dalszego sprawdzenia.

Sam przegląd nie obejmuje poprawek. Przy prośbie o analizę statyczną ogranicz się do odczytu.
