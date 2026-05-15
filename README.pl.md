# zofiapilich.com

**Strona portfolio warszawskiej rzeźbiarki Zofii Pilich — pomniki publiczne, statuetki, medale i projekty konkursowe.**

![Angular](https://img.shields.io/badge/Angular-18-dd0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178c6?logo=typescript&logoColor=white)
![SSR](https://img.shields.io/badge/SSR-Angular%20Universal-dd0031?logo=angular&logoColor=white)

**Strona na żywo:** [zofiapilich.com](https://zofiapilich.com)

[🇬🇧 English](README.md) | 🇵🇱 Polski

> Kod źródłowy jest prywatny. To repozytorium służy jako dokumentacja projektu.

---

## Czym jest ten projekt

Produkcyjna strona portfolio **Zofii Pilich** — rzeźbiarki urodzonej w 1999 roku w Warszawie, dyplomantki Wydziału Rzeźby Akademii Sztuk Pięknych w Warszawie. Strona prezentuje jej dorobek artystyczny w jednostronicowym układzie — od wielkoformatowych pomników publicznych po brązowe statuetki i medale — z pełnoekranową przeglądarką lightbox dla każdego dzieła.

---

## Zrzuty ekranu

### Strona główna

![Strona główna](images/home.png)

### Przeglądarka lightbox

![Modal](images/modal.png)

---

## Sekcje

| Sekcja | Zawartość |
|---|---|
| Slider główny | Automatycznie zmieniająca się karuzela z wyróżnionymi pracami |
| Prace | Ukończone dzieła — pomniki, statuetki, medale |
| Projekty | Projekty konkursowe i realizacje koncepcyjne |
| Bio | Nota artystyczna, nagrody, wystawy i kontakt |

---

## Funkcjonalności

- **Slider główny** — nieskończona karuzela z wyróżnionymi zdjęciami prac
- **Galeria prac** — siatka w stylu masonry, kliknięcie otwiera lightbox
- **Przeglądarka lightbox** — pełnoekranowy modał z karuzelą zdjęć, tytułem, materiałami, wymiarami i datą
- **Animacja BlurFade** — rozmycie z zanikaniem wyzwalane przy wejściu każdej sekcji w pole widzenia
- **Leniwe wstrzykiwanie** — sekcje Prace i Projekty wstrzykiwane do DOM na żądanie dla szybszego ładowania
- **SSR z hydracją** — renderowanie po stronie serwera dla SEO i szybkiego pierwszego renderowania
- **Obrazy WebP** — wszystkie zdjęcia prac serwowane jako WebP

---

## Stack technologiczny

| Warstwa | Technologia |
|---|---|
| Framework | Angular 18.2 (SSR z `@angular/ssr`) |
| Język | TypeScript 5.5 |
| Stylowanie | SCSS |
| Warstwa reaktywna | RxJS 7 |
| Serwer | Express (host SSR) |
| Formaty obrazów | WebP |
| Build | Angular CLI / esbuild |
