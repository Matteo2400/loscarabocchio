# Come togliere il "sito in costruzione"

Il sito vero non e' stato toccato: e' solo stato spostato di nome.

## Al lancio, tre passi

```bash
# 1. la pagina di cortesia va via, il sito vero torna a essere la home
rm index.html
git mv anteprima.html index.html

# 2. robots.txt torna a permettere l'indicizzazione
git checkout 4efbf30 -- robots.txt

# 3. questo promemoria non serve piu'
rm RIPRISTINO.md

git add -A && git commit -m "Sito online" && git push
```

## Nel frattempo

- `/` e' la pagina di cortesia
- `/anteprima` e' il sito vero, per le revisioni
- le pagine artista restano a `/artisti/francesca`, `/artisti/michela`, `/artisti/micky`
- dalle pagine artista il link "Tutti gli artisti" porta alla pagina di
  cortesia, perche' punta alla home: e' normale finche' siamo in costruzione

## Segnaposto ancora da sostituire prima del lancio

- numero WhatsApp `390000000000` (compare nella pagina di cortesia e in tutto il sito)
- email `info@loscarabocchio.it` — da confermare, il dominio registrato e'
  loscarabocchiotattoostudio.it
- P.IVA `00000000000` nel footer
- link Privacy, Cookie e TikTok puntano a `#`
- foto: gallery, opere e ritratti usano ancora placeholder picsum.photos
- recensioni: testi e il dato "4.9 su 127" sono di esempio
- font "The Coastal": manca il file in `fonts/`
