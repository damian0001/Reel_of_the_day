# Reel of the Day

Aplikacja wybierająca codziennie jeden reel z Instagrama na podstawie hashtagu. Backend w C++23
(serwer HTTP), interfejs w przeglądarce (HTML/JS). Wersja prototypowa: reele pochodzą z lokalnego
pliku JSON, a wideo wyświetla oficjalny embed Instagrama.

## Zależności
- Kompilator z C++23 (MSVC 19.38+ / GCC 13+), CMake >= 3.24
- Boost (`program_options`) - np. `vcpkg install boost-program-options`
- Pobierane automatycznie przez CMake: nlohmann/json, cpp-httplib, GoogleTest

## Budowanie (Windows, vcpkg)
```
cmake -B build -DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake
cmake --build build --config Release
ctest --test-dir build -C Release
```

## Uruchomienie
```
build\Release\rotd.exe --port 8080
```
Następnie otwórz http://localhost:8080. Opcje: `rotd --help`.

## Własne reele
`data/reels.json` to tylko przykłady a nie api Instagrama.

## Jak działa wybór
Reele z danym hashtagiem są sortowane po liczbie komentarzy, a z 5 najlepszych wybierany jest jeden
na podstawie daty (ten sam wynik przez cały dzień). Historia zapisuje się w `data/history.json`.

## AI Policy
Szkielet projektu wygenerowano z pomocą AI (Claude). Kod został przejrzany i zmodyfikowany przez autora.
