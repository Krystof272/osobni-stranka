# Osobní stránka – Kryštof Malý

Jednoduchá osobní webová stránka vytvořená v HTML a CSS. Obsahuje představení autora,
projekty, seznam dovedností, kontaktní údaje a přístupnostní dokumentaci.

## Obsah

- `index.html` – hlavní HTML dokument stránky
- `css/style.css` – styly, barevné režimy a responzivní rozvržení
- `img/` – fotografie a obrázky projektů
- `ACCESSIBILITY.md` – dokumentace přístupnosti a kontrolní seznam WCAG

## Spuštění

Otevřete soubor `index.html` přímo ve webovém prohlížeči, nebo zadejte adresu:
[https://krystof272.github.io/osobni-stranka](https://krystof272.github.io/osobni-stranka)

## Popis media rules

Styl stránky reaguje na velikost obrazovky i nastavení přístupnosti prohlížeče:

- **Responzivní rozvržení** – od šířky 40 em se navigace zobrazí vodorovně a projektové karty se uspořádají do dvou sloupců; od 60 em do třech sloupců.
- `prefers-color-scheme: dark` – aktivuje tmavý vzhled stránky.
- `prefers-contrast: more` – zvýrazní kontrast, podtrhne odkazy a zesílí rámečky.
- Kombinace tmavého režimu a vyššího kontrastu – použije černé pozadí, bílý text a žluté odkazy.
- `prefers-reduced-motion: reduce` – vypne animace, přechody a plynulé posouvání.
- `prefers-reduced-transparency: reduce` – odstraní průhlednost a rozostření karet.
- `forced-colors: active` – přizpůsobí barvy, rámečky a fokus systémovým barvám zařízení.


