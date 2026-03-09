# WordPress vs PrestaShop

Strona poradnikowa porównująca dwie popularne platformy e-commerce: WordPress (WooCommerce) i PrestaShop. Pomaga wybrać odpowiednie rozwiązanie do prowadzenia sklepu internetowego.

## Demo

[https://zielek888.github.io/](https://zielek888.github.io/)

## Podstrony

| Plik | Temat |
|------|-------|
| `index.html` | Strona główna z tabelą porównawczą i FAQ |
| `porownanie.html` | Szczegółowe porównanie funkcji obu platform |
| `woocommerce.html` | Zalety i wady WordPress + WooCommerce |
| `prestashop-zalety.html` | Zalety i wady PrestaShop |
| `koszty.html` | Porównanie kosztów prowadzenia sklepu |
| `migracja.html` | Migracja między platformami |
| `dla-kogo.html` | Która platforma dla jakiego biznesu |

## Technologie

- HTML5 semantyczny
- Tailwind CSS 3 (skompilowany do pliku statycznego)
- Vanilla JS (menu mobilne)

## Budowanie CSS

```bash
npx tailwindcss -i css/input.css -o css/style.css --minify
```
