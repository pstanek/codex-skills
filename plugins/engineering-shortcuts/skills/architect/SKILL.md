---
name: architect
description: "Projektuje alternatywne rozwiązania dla nietrywialnej zmiany API, modułów lub zarządzania stanem. Użyj przy wyborze architektury przed implementacją. Skrót tekstowy /architect."
---

# Architect

Zacznij od istniejącego kontraktu, miejsc wywołania i najtrudniejszego przypadku, który rozwiązanie ma obsłużyć. Prześledź, co czyta i zapisuje stan, także podczas ponowienia operacji lub częściowej awarii.

Porównaj dwa realne warianty w tej samej sytuacji. Gdy obecny mechanizm można rozszerzyć, uwzględnij go. Dla każdego naszkicuj typy wejścia i wyniku, sygnatury oraz granice modułów. Pokaż na jednym wywołaniu, kto ma prawo zmienić stan, skąd inni znają wynik i jak obsługują błąd. Odrzuć wariant sprzeczny z ustaleniami projektu. Jeśli pozostaje tylko jedna opcja, wyjaśnij ograniczenie.

Wybierz rozwiązanie według ryzyka niespójności, liczby miejsc wymagających skoordynowanej zmiany, kosztu migracji i prostoty użycia. Nazwij najważniejszy koszt rekomendacji oraz test lub obserwację, która mogłaby zmienić wybór. Sam projekt zakończ przed implementacją.
