# The Next-Dollar Game — version 2

**Concepte independent de Joan Garrós Renart**, construït a partir de dades publicades per Laurence. No és una eina oficial ni està avalada per Laurence. La publicació als seus canals s'ha de consensuar amb l'equip.

## Què inclou

- `index.html`: joc complet (tres preguntes, revelació «CORRECT / INCORRECT», càlculs, fonts i resultat final).
- `assets/laurence-wordmark.png`: retall gràfic del logo visible a la captura de pantalla de Laurence aportada per Joan. És una **imatge de referència**, no el logo vectorial oficial. Si Laurence adopta el joc, substituir per l'SVG oficial facilitat pel seu equip.
- `assets/diamond-field.svg` i `diamond-field-still.svg`: franja animada de rombes, recreació a partir de la captura aportada per Joan, amb alternativa estàtica per a usuaris que prefereixen reduir el moviment.
- `assets/social-preview.png`: imatge 1200 × 630 px per compartir el joc a LinkedIn.
- `assets/favicon.png`: icona de la pestanya.
- `.nojekyll`: evita processament innecessari en GitHub Pages.

El joc no conté analítica, cookies pròpies, formularis, enviament de respostes a cap servidor ni captació de leads.

## OPCIÓ 1 — La més fàcil: Netlify Drop

1. Descomprimeix `Next_Dollar_Game_v2_GitHub_Ready.zip`.
2. Obre https://app.netlify.com/drop i inicia sessió.
3. Arrossega **la carpeta `next-dollar-game-v2` descomprimida**, no només l'arxiu `index.html`.
4. Netlify et retornarà un enllaç `https://...netlify.app`.
5. Obre'l amb Safari a l'iPhone per comprovar els tres resultats.

## OPCIÓ 2 — GitHub Pages (recomanada per mantenir i millorar el projecte)

1. Entra a https://github.com/new i crea un repositori públic anomenat `next-dollar-game`.
2. Selecciona **Add file → Upload files** i puja el **CONTINGUT** de la carpeta descomprimida (`index.html`, `assets/`, `.nojekyll`, `README.md`). No pugis el ZIP sense descomprimir.
3. Confirma la pujada fent un commit.
4. Obre **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
5. Selecciona **Branch: `main`; folder: `/(root)`** i fes Save.
6. L'adreça serà `https://EL-TEU-USUARI.github.io/next-dollar-game/` quan GitHub hagi desplegat la web.
7. Per actualitzar el joc, reemplaça els fitxers al mateix repositori. GitHub Pages els publicarà automàticament.

Documentació oficial de GitHub: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## ÚLTIM PAS ABANS D'ENVIAR-L'ENLLAÇ A LINKEDIN

Canvia a `index.html` la línia:

`<meta property="og:image" content="YOUR-PUBLISHED-URL-HERE/assets/social-preview.png">`

per l'URL públic REAL de la teva web, **sense la barra final** abans de `/assets`, per exemple:

`<meta property="og:image" content="https://EL-TEU-USUARI.github.io/next-dollar-game/assets/social-preview.png">`

Aquest valor ha de ser un URL absolut per assegurar la miniatura a LinkedIn. Pots comprovar que la imatge s'obre escrivint el mateix URL directament a Safari. Per actualitzar la miniatura a LinkedIn, torna a inspeccionar l'enllaç amb el Post Inspector de LinkedIn: https://www.linkedin.com/post-inspector/

> Una adreça pública que funcioni no garanteix que LinkedIn mostri immediatament la miniatura. No enviïs el missatge de grup fins a provar l'enllaç.

## Com editar-lo sense fer servir Canva Code

Té **HTML, CSS i JavaScript en un sol `index.html`**; no necessites instal·lar res per publicar-lo. Per personalitzar-lo amb GitHub:

1. Obre `index.html` al repositori i clica el llapis **Edit**.
2. Per canviar el **títol**, cerca: `Where would you put your`.
3. Per canviar el **subtítol**, cerca: `Three decisions Amazon advertisers face`.
4. Per canviar el **color accent**, cerca la secció `V2 brand refinements` i edita `--accent:#f06349;`.
5. Per canviar el **fons**, edita `--paper:#f6f3ea;` a la mateixa secció.
6. Per canviar les **preguntes i les explicacions**, cerca `const questions=[`. Les dades de fonts s'han de mantenir exactes o tornar-se a verificar.
7. Fes commit: GitHub Pages actualitza la web amb la nova versió.

**Important:** GitHub no és un editor visual com PowerPoint. Si vols moure elements arrossegant-los, convé fer un prototip visual separat, però per a aquest joc l'HTML és més segur perquè manté intactes els càlculs.

## Fonts i precisió

1. Ronda 1: https://www.laurence.com/docs/amazon/placements — CPC, CVR (US Sponsored Products, non-branded, 90 dies, setembre de 2026). Cost per compra atribuïda = CPC / CVR; el càlcul és derivat, no una mètrica de benefici.
2. Ronda 2: https://www.laurence.com/blog/branded-vs-non-branded-amazon-ads — exemple il·lustratiu de Lucas sobre ACOS combinat. La reassignació de pressupost **no és un experiment real observat** ni prova de vendes incrementals.
3. Ronda 3: https://www.laurence.com/docs/amazon/measuring-results — dades de dos comptes sobre el retard d'atribució; **no** s'han de generalitzar com a factor aplicable a qualsevol compte.

## Checklist de publicació

- [ ] Obrir en Chrome desktop i Safari iPhone.
- [ ] Encertar deliberadament la pregunta 1: ha de mostrar `CORRECT` verd.
- [ ] Fallar deliberadament la pregunta 1: ha de mostrar `INCORRECT` vermell i l'opció bona en verd.
- [ ] Verificar que les tres fonts s'obren.
- [ ] Fer el recorregut fins al resultat final i provar `Play again`.
- [ ] Provar la miniatura de LinkedIn amb l'URL absolut.
- [ ] Validar amb Lucas/Matthew abans d'identificar-lo com a producte oficial o captar contactes.


Version 4 — content update
