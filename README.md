# Note personali di Gallagher Marlayne

Ogni sezione ha un proprio file HTML. Tutte condividono `css/stile.css`. Non servono JavaScript, programmi di compilazione o procedure di build.

## Dove modificare

| File | Contenuto |
| --- | --- |
| `index.html` | Scheda principale |
| `pagine/iter-vitae.html` | Iter Vitae |
| `pagine/mutaforma.html` | Mutaforma |
| `pagine/feriy.html` | FERĪY |
| `pagine/kimera.html` | Kimera Crimson |
| `pagine/vincula.html` | Vincula |
| `pagine/sapientiam-eluvialis.html` | Sapientiam Eluvialis |
| `pagine/inscriptae-carnis.html` | InscriptÆ Carnis |
| `pagine/obsequium.html` | Obsequium |
| `css/stile.css` | Colori, font, cornici, dimensioni e galleria di Kimera |

## Modificare testo, immagini e audio

1. Apri su GitHub il file della sezione e scegli **Edit**.
2. Cerca il commento `SEZIONE` oppure `BLOCCO MODIFICABILE` interessato.
3. Cambia il testo fra i tag. Per un'immagine modifica solo `src` del tag `img`; per l'audio modifica `src` nel tag `source`. Mantieni le virgolette.
4. Salva con **Commit changes**. GitHub Pages pubblicherà l'aggiornamento.

I dieci audio con link validi sono quelli originali di Cloudinary. Tre player nella galleria di Kimera non avevano ancora un link reale: i commenti `AUDIO DA INSERIRE` indicano dove aggiungere `<source src="LINK_AUDIO.mp3" type="audio/mpeg">`. Otto foto segnaposto nei ricordi sono indicate da `FOTO DA INSERIRE`: aggiungi `src="LINK_IMMAGINE"` al relativo tag `img` e togli `data-p`, che le mantiene nascoste finché non sono complete.

## Aspetto grafico

Le variabili con nomi come `--rosso`, `--argento` e `--font-titoli` si trovano nel CSS condiviso. I valori sono quelli della pagina pubblicata. La galleria di Kimera conserva i propri radio e label: non cambiare gli attributi `id` e `for` singolarmente, perché collegano i pulsanti ai pannelli.
