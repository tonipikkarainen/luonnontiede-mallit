# Luonnontieteiden mallit

Interaktiivisia HTML-malleja fysiikan, kemian ja tietotekniikan opetukseen. Sivusto julkaistaan GitHub Pagesissa.

## Rakenne

```
index.html          etusivu, jossa on linkit kaikkiin malleihin
fysiikka/           fysiikan mallit
kemia/              kemian mallit (yksi itsenäinen HTML-tiedosto per malli)
  ioniyhdisteet.html
  alkuaineet.html
  hiilihydraatit.html
tietotekniikka/     tietotekniikan mallit
.nojekyll           kertoo GitHub Pagesille, että tiedostot julkaistaan sellaisenaan
```

## Uuden mallin lisääminen

1. Tallenna malli oikean aineen kansioon, esim. `fysiikka/heiluri.html`.
2. Lisää mallin alkuun paluulinkki: `<a href="../index.html">← Kaikki mallit</a>`.
3. Lisää `index.html`-tiedoston `MALLIT`-listaan uusi rivi:
   ```js
   {nimi:'Heiluri',aine:'Fysiikka',kurssi:'FY2',kuvaus:'...',url:'fysiikka/heiluri.html'},
   ```
4. Commitoi ja pushaa. Sivusto päivittyy noin minuutissa.

## GitHub Pagesin käyttöönotto (kerran)

1. Luo GitHubiin uusi **public**-repo, esim. `luonnontiede-mallit`, ja pushaa tämä kansio sinne.
2. Repon asetuksista: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main` ja kansio `/ (root)` → Save.
3. Sivusto löytyy osoitteesta `https://<käyttäjänimi>.github.io/luonnontiede-mallit/`.
