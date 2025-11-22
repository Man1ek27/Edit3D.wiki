Przegląd Projektu
Prosty edytor grafiki 3D wykorzystujący SFML do renderowania i ImGui do interfejsu użytkownika, z własnym renderingiem 3D (bez OpenGL/DirectX).

Architektura Rdzenia
Główne Komponenty:
Warstwa Aplikacji (Application.cpp/h)

Główna pętla aplikacji

Zarządzanie oknem przy użyciu SFML

Zarządzanie kontekstem ImGui

Zarządzanie systemem współrzędnych

System Renderowania (Renderer.cpp/h)

Własny silnik renderowania 3D

Zarządzanie wieloma viewportami (4 kwadraty)

Projekcja 3D na 2D dla widoków ortograficznych

Podstawowe rysowanie linii i wireframe

Zarządzanie Sceną (Scene.cpp/h, SceneObject.cpp/h)

Przechowywanie i zarządzanie obiektami

System identyfikatorów obiektów

Operacje transformacji (przesunięcie, obrót)

Relacje rodzic-dziecko dla złożonych obiektów

System Komend (CommandParser.cpp/h, CommandHistory.cpp/h)

Parsowanie i wykonywanie komend tekstowych

Walidacja komend

Funkcjonalność cofania/ponawiania

Operacje wejścia/wyjścia plików

System UI (UI.cpp/h)

Layout interfejsu ImGui

Panel listy obiektów

Wejście linii komend

Zarządzanie viewportami

Struktura Klas
Klasy Rdzeniowe:
Application - Główny kontroler

Renderer - Obsługuje wszystkie operacje rysowania

Scene - Zarządza wszystkimi obiektami 3D

SceneObject - Klasa bazowa dla wszystkich obiektów 3D

Camera - Zarządzanie kamerą viewportu

CommandParser - Interpretuje komendy użytkownika

UI - Zarządza interfejsem ImGui

Hierarchia Obiektów:
text
SceneObject (bazowa)
├── LineObject
├── BoxObject
├── SphereObject
├── ConeObject
└── CylinderObject
Struktura Plików
text
src/
├── main.cpp
├── Application/
│   ├── Application.cpp
│   └── Application.h
├── Rendering/
│   ├── Renderer.cpp
│   ├── Renderer.h
│   ├── Camera.cpp
│   └── Camera.h
├── Scene/
│   ├── Scene.cpp
│   ├── Scene.h
│   ├── SceneObject.cpp
│   └── SceneObject.h
├── Commands/
│   ├── CommandParser.cpp
│   ├── CommandParser.h
│   ├── CommandHistory.cpp
│   └── CommandHistory.h
├── UI/
│   ├── UI.cpp
│   └── UI.h
└── Math/
    ├── Vector3.cpp
    ├── Vector3.h
    ├── Matrix3.cpp
    └── Matrix3.h
Kluczowe Szczegóły Implementacji
Podejście do Renderowania 3D:
Własne software'owe renderowanie dla prymitywów 3D

Projekcje ortograficzne dla widoków przód/góra/prawo

Prosta projekcja perspektywiczna dla 4. widoku

Tylko renderowanie wireframe (bez cieniowania)

Systemy Współrzędnych:
Współrzędne świata do przechowywania obiektów

Współrzędne widoku dla każdej kamery

Współrzędne ekranu do finalnego renderowania

Zarządzanie Obiektami:
Każdy obiekt ma unikalny ID

Obiekty przechowują swoje parametry geometryczne

Macierze transformacji dla operacji przesunięcia/obrotu

Przetwarzanie Komend:
Parsowanie komend w czasie rzeczywistym

Natychmiastowe wykonanie z walidacją

Raportowanie błędów użytkownikowi

Fazy Implementacji
Faza 1: Fundamenty
Podstawowe ustawienia SFML+ImGui

Zarządzanie oknami

Layout UI (4 viewporty + panele)

Faza 2: Rdzeń Renderowania
Podstawowa matematyka projekcji 3D

Renderowanie linii i pudeł

Wiele widoków kamer

Faza 3: System Obiektów
Implementacja hierarchii obiektów

Podstawowe typy obiektów (linia, pudełko)

Wyświetlanie listy obiektów

Faza 4: Komendy i Operacje
Implementacja parsera komend

Podstawowe komendy (line, box, delete, clear)

Zapis/odczyt plików

Faza 5: Zaawansowane Funkcje
Złożone obiekty (sphere, cone, cylinder)

Transformacje (move, rotate)

Zaawansowane renderowanie

Rozważania Techniczne
Matematyka 3D:
Własne klasy wektorów i macierzy

Macierze transformacji

Matematyka projekcji

Wydajność:
Efektywne przechowywanie obiektów

Przycinanie frustum dla złożonych scen

Zoptymalizowane renderowanie dla wireframe

Format Plików:
Prosty format tekstowy do zapisywania scen

Czytelne dla człowieka definicje obiektów

Ta struktura zapewnia solidny fundament spełniający wszystkie wymagania, będąc jednocześnie rozszerzalną dla dodatkowych funkcji. Własne podejście do renderowania zapewnia zgodność z wymogiem "bez OpenGL/DirectX", podczas gdy SFML+ImGui dostarcza niezbędnych możliwości UI i zarządzania oknami.