# HTML i CSS – vežbe: kontejner sa naslovom, tekstom, linkom i slikom

Dec 8, 2026 · @Vanja

## Uputstvo za rad

U sve četiri vežbe praviš isti raspored: jedan kontejner sa naslovom, podnaslovom, paragrafom, linkom i slikom. Tekst i slika u kontejneru su centrirani, kontejner ima svoju boju pozadine, a stranica (body) je svetlosiva. Svaka sledeća vežba dodaje nova CSS svojstva.

**Pre početka svake vežbe**

1. Napravi novi folder (npr. `vezba1`) i otvori ga u VS Code-u: File → Open Folder.
2. U folderu napravi fajl `index.html`. Ukucaj `!` i pritisni Tab – VS Code sam ispisuje osnovnu strukturu HTML stranice.
3. Preuzmi sliku sa interneta i sačuvaj je u isti folder. Ime slike piši malim slovima, bez razmaka i bez slova č, ć, š, ž, đ (npr. `macka.jpg`, a ne `Mačka 1.JPG`).
4. Otvori `index.html` u pregledaču. Posle svake izmene sačuvaj fajl (Ctrl + S) i osveži pregledač (F5).

**Elementi koje koristiš**

| Deo stranice | HTML |
| --- | --- |
| kontejner | `<div class="kontejner"> ... </div>` |
| naslov | `<h1>` |
| podnaslov | `<h2>` |
| paragraf | `<p>` |
| link | `<a href="adresa">tekst linka</a>` |
| slika | `<img src="ime-slike.jpg" alt="opis slike">` |

Link stavi u poseban paragraf: `<p><a href="...">...</a></p>`. Link i slika su linijski (inline) elementi, pa bi bez paragrafa stali jedan pored drugog u istom redu.

## Vežba 1 – Moj ljubimac (vođena vežba)

Prepiši kod, pokreni ga i proveri da razumeš svaki red. Novo u ovoj vežbi: CSS u tagu `<style>`, selektor po tagu i po klasi, svojstva `background-color`, `text-align` i `width`.

**Zadatak:** Napravi stranicu o svom ljubimcu ili omiljenoj životinji. Tekst, link i sliku možeš da promeniš, ali raspored ostaje isti.

**Korak 1 – HTML.** Ovaj kod upiši između `<body>` i `</body>`:

```html
<div class="kontejner">
    <h1>Moj ljubimac</h1>
    <h2>Mačka Mica</h2>
    <p>Mica ima tri godine i najviše voli da spava na prozoru. Svako jutro me budi tačno u sedam.</p>
    <p><a href="https://sr.wikipedia.org/wiki/Мачка">Pročitaj više o mačkama</a></p>
    <img src="macka.jpg" alt="Mačka Mica spava na prozoru">
</div>
```

Adresu za link najlakše je kopirati iz pregledača (otvori stranicu, klikni na adresnu traku, Ctrl + C).

**Korak 2 – CSS.** Ovaj kod upiši u `<head>`, pre `</head>`:

```html
<style>
    body {
        background-color: lightgray;
    }

    .kontejner {
        background-color: lightblue;
        text-align: center;
        width: 600px;
        margin: 0 auto;
    }

    img {
        width: 300px;
    }
</style>
```

**Šta znači koji red**

- `body { ... }` – pravilo važi za celu stranicu. `lightgray` je ime boje: svetlosiva.
- `.kontejner { ... }` – tačka označava klasu. Pravilo važi za element koji ima `class="kontejner"`.
- `text-align: center;` centrira tekst u kontejneru. Slika je linijski element, kao reč u rečenici, pa se i ona centrira.
- `width: 300px;` postavlja širinu slike na 300 piksela, a visina se menja srazmerno.

**Ovako treba da izgleda** (na mestu pravougaonika „slika“ biće tvoja slika):

&#91;image: Izgled rešene vežbe 1: svetloplav kontejner na svetlosivoj stranici, centriran tekst i slika\]

**Proveri pre predaje**

- [ ] Pozadina stranice je svetlosiva, a kontejner svetloplav.
- [ ] Naslov, podnaslov, paragraf, link i slika su na sredini.
- [ ] Klik na link otvara stranicu.
- [ ] Slika se vidi. Ako se ne vidi, uporedi ime fajla sa onim što piše u `src`.

**Dodatni zadatak:** Zameni `lightblue` drugom bojom po imenu (`lightgreen`, `wheat`, `lavender`) i naslovu dodaj boju teksta: `h1 { color: navy; }`.

## Vežba 2 – Moj grad

Kontejner sada dobija širinu, unutrašnji razmak i staje na sredinu stranice. Novo u ovoj vežbi: boje u hex zapisu, svojstva `width`, `padding`, `margin`, `font-family` i `color`.

**Zadatak:** Napravi stranicu o mestu u kome živiš. HTML piši sam, po rasporedu iz vežbe 1. U kontejneru `<div class="kontejner">` treba da budu:

- `<h1>` – ime mesta
- `<h2>` – kratak opis, npr. „Grad na Dunavu“
- `<p>` – 3–4 rečenice: gde se mesto nalazi, šta je u njemu zanimljivo, šta bi preporučio gostu
- link ka stranici o tvom mestu na Vikipediji ili ka sajtu opštine (u posebnom paragrafu)
- slika znamenitosti, trga ili panorame mesta

**CSS:** U `<style>` napiši pravila iz tabele. Vrednosti su date, a ti treba da ih pravilno složiš u selektore.

| Selektor | Svojstvo | Vrednost | Šta radi |
| --- | --- | --- | --- |
| `body` | `background-color` | `#eeeeee` | svetlosiva pozadina stranice |
| `body` | `font-family` | `Arial, sans-serif` | font za celu stranicu |
| `.kontejner` | `background-color` | `#fff4d6` | svetložuta pozadina kontejnera |
| `.kontejner` | `width` | `600px` | širina kontejnera |
| `.kontejner` | `margin` | `40px auto` | 40px gore i dole; levo i desno `auto` stavlja kontejner na sredinu stranice |
| `.kontejner` | `padding` | `20px` | razmak između ivice kontejnera i sadržaja |
| `.kontejner` | `text-align` | `center` | centriran tekst i slika |
| `h1` | `color` | `#8a4b08` | braon boja naslova |
| `img` | `width` | `400px` | širina slike |

**Podsetnik**

- Hex boja počinje znakom `#` i ima šest znakova: po dva za crvenu, zelenu i plavu (od `00` do `ff`). `#ffffff` je bela, `#000000` crna, a `#eeeeee` svetlosiva.
- `margin` je spoljašnji razmak, izvan kontejnera. `padding` je unutrašnji razmak, između ivice i sadržaja. U vežbi 1 naslov je bio zalepljen uz gornju ivicu kontejnera – `padding` to rešava.

**Ovako treba da izgleda** (na mestu pravougaonika „slika“ biće tvoja slika):

&#91;image: Izgled rešene vežbe 2: svetložut kontejner širine 600px na sredini svetlosive stranice\]

**Proveri pre predaje**

- [ ] Pozadina stranice je svetlosiva, a kontejner svetložut.
- [ ] Kontejner je širok 600px i stoji na sredini stranice.
- [ ] Tekst i slika u kontejneru su centrirani, a sadržaj ne dodiruje ivice kontejnera.
- [ ] Ceo tekst je fontom Arial, a naslov je braon.

**Dodatni zadatak:** Suzi prozor pregledača ispod 600px i pogledaj šta se dešava sa kontejnerom. Zatim zameni `width: 600px;` sa `max-width: 600px;` i ponovo suzi prozor. Napiši jednom rečenicom u čemu je razlika.

## Vežba 3 – Moj omiljeni sport

CSS se seli u poseban fajl, a kontejner i link dobijaju ivicu, zaobljene uglove i promenu pri prelasku mišem. Novo u ovoj vežbi: povezivanje CSS fajla, boje u `rgb()` zapisu, svojstva `border`, `border-radius`, `text-decoration`, `font-weight` i stanje `:hover`.

**Zadatak:** Napravi stranicu o svom omiljenom sportu. U folderu `vezba3` treba da budu tri fajla: `index.html`, `stil.css` i slika.

U kontejneru su:

- `<h1>` – naziv sporta
- `<h2>` – npr. „Zašto volim košarku“
- `<p>` – 3–4 rečenice: ko igra, koja su osnovna pravila, zašto ti se sviđa
- link ka stranici o tom sportu na Vikipediji ili ka sajtu saveza (u posebnom paragrafu)
- slika sa utakmice, terena ili opreme

**Povezivanje CSS fajla.** U `index.html`, u `<head>`, dodaj ovaj red:

```html
<link rel="stylesheet" href="stil.css">
```

U fajlu `stil.css` nema taga `<style>` – pišeš samo pravila.

**Zahtevi za `stil.css`**

1. `body`: svetlosiva pozadina `rgb(235, 235, 235)` i font po izboru.
2. `.kontejner`: pozadina `rgb(220, 240, 255)`, širina 600px, na sredini stranice, unutrašnji razmak 25px, centriran tekst.
3. `.kontejner`: ivica `border: 3px solid rgb(30, 90, 160);` i zaobljeni uglovi `border-radius: 15px;`.
4. `img`: širina 350px i zaobljeni uglovi od 10px.
5. `a`: boja `rgb(30, 90, 160)`, bez podvlačenja, podebljan tekst.
6. `a:hover`: kada se pređe mišem, link menja boju u `rgb(200, 60, 0)` i podvlači se.

Pravila za link izgledaju ovako:

```css
a {
    color: rgb(30, 90, 160);
    text-decoration: none;
    font-weight: bold;
}

a:hover {
    color: rgb(200, 60, 0);
    text-decoration: underline;
}
```

**Podsetnik**

- `rgb(crvena, zelena, plava)` – svaki broj ide od 0 do 255. `rgb(255, 255, 255)` je bela, `rgb(0, 0, 0)` crna.
- `border` se piše redom: debljina, vrsta linije (`solid`, `dashed`, `dotted`), boja.
- Ako stil ne radi, proveri da li se fajl zove tačno `stil.css` i da li je u istom folderu kao `index.html`.

**Ovako treba da izgleda** (na mestu pravougaonika „slika“ biće tvoja slika):

&#91;image: Izgled rešene vežbe 3: svetloplav kontejner sa plavom ivicom i zaobljenim uglovima\]

**Proveri pre predaje**

- [ ] CSS je u fajlu `stil.css`, a u `index.html` nema taga `<style>`.
- [ ] Kontejner ima plavu ivicu i zaobljene uglove i stoji na sredini stranice.
- [ ] Tekst i slika u kontejneru su centrirani, slika ima zaobljene uglove.
- [ ] Link nije podvučen, a kada se pređe mišem promeni boju i podvuče se.

**Dodatni zadatak:** Napravi da kontejner promeni boju ivice kada se mišem pređe preko njega. Pomoć: selektor je `.kontejner:hover`.

## Vežba 4 – Kartica „O meni“ (samostalni rad)

Ovu vežbu radiš samostalno, od praznog foldera do gotove kartice. Novo u ovoj vežbi: drugi način centriranja slike (`display: block` i `margin: 0 auto`), okrugla slika i senka kontejnera (`box-shadow`).

**Zadatak:** Napravi karticu koja te predstavlja. Slika ne mora biti tvoja fotografija – može biti avatar, crtež ili slika tvog hobija.

U kontejneru su, ovim redom:

1. slika, prikazana kao krug
2. `<h1>` – ime ili nadimak
3. `<h2>` – npr. „Učenik 2. razreda, smer IT“
4. `<p>` – 2–3 rečenice o tome šta voliš i čime se baviš u slobodno vreme
5. link ka sajtu koji često posećuješ ili na kome učiš (u posebnom paragrafu)

**Primer gotove kartice** – tvoja može imati druge boje i font:

&#91;image: Primer kartice O meni: okrugla slika, ime, podnaslov, paragraf i link u svetlozelenom kontejneru sa senkom\]

**Zahtevi**

- [ ] HTML je u `index.html`, a CSS u `stil.css`.
- [ ] Pozadina stranice (body) je svetlosiva – zapis biraš sam: ime boje, hex ili rgb.
- [ ] Kontejner ima boju pozadine po tvom izboru, širok je 350px i stoji na sredini stranice.
- [ ] Kontejner ima unutrašnji razmak, zaobljene uglove i senku.
- [ ] Sav tekst u kontejneru je centriran.
- [ ] Slika je 150px × 150px, okrugla i centrirana pomoću `display: block` i `margin: 0 auto`.
- [ ] Bar dva elementa imaju boju teksta po tvom izboru.
- [ ] Link menja boju kada se pređe mišem.

**Nova svojstva**

```css
img {
    display: block;
    margin: 0 auto;
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
}

.kontejner {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}
```

- `display: block;` pretvara sliku iz linijskog u blok element. Blok element se centrira sa `margin: 0 auto`, isto kao kontejner u vežbi 2.
- `border-radius: 50%;` na kvadratnoj slici pravi krug.
- `object-fit: cover;` sprečava da se slika razvuče ili spljošti ako nije kvadratna.
- `box-shadow` se piše redom: pomeraj levo-desno, pomeraj gore-dole, zamućenje, boja. U `rgba()` četvrti broj je providnost: 0 je potpuno providno, a 1 potpuno neprovidno.

**Dodatni zadatak:** U isti paragraf sa linkom dodaj još dva linka ka sajtovima koje voliš, odvojena znakom `|`.

## Rešenja za nastavnika

Ovaj odeljak obrišite pre nego što dokument podelite učenicima. Imena slika u rešenjima su primeri; učenici koriste svoje slike i svoj tekst.

### Vežba 1 – index.html

```html
<!DOCTYPE html>
<html lang="sr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moj ljubimac</title>
    <style>
        body {
            background-color: lightgray;
        }

        .kontejner {
            background-color: lightblue;
            text-align: center;
        }

        img {
            width: 300px;
        }
    </style>
</head>
<body>
    <div class="kontejner">
        <h1>Moj ljubimac</h1>
        <h2>Mačka Mica</h2>
        <p>Mica ima tri godine i najviše voli da spava na prozoru. Svako jutro me budi tačno u sedam.</p>
        <p><a href="https://sr.wikipedia.org/wiki/Мачка">Pročitaj više o mačkama</a></p>
        <img src="macka.jpg" alt="Mačka Mica spava na prozoru">
    </div>
</body>
</html>
```

### Vežba 2 – index.html

```html
<!DOCTYPE html>
<html lang="sr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moj grad</title>
    <style>
        body {
            background-color: #eeeeee;
            font-family: Arial, sans-serif;
        }

        .kontejner {
            background-color: #fff4d6;
            width: 600px;
            margin: 40px auto;
            padding: 20px;
            text-align: center;
        }

        h1 {
            color: #8a4b08;
        }

        img {
            width: 400px;
        }
    </style>
</head>
<body>
    <div class="kontejner">
        <h1>Novi Sad</h1>
        <h2>Grad na Dunavu</h2>
        <p>Novi Sad je drugi po veličini grad u Srbiji i nalazi se na obali Dunava. Najpoznatija znamenitost je Petrovaradinska tvrđava. Gostu bih preporučio šetnju kejom i Zmaj Jovinom ulicom.</p>
        <p><a href="https://sr.wikipedia.org/wiki/Нови_Сад">Novi Sad na Vikipediji</a></p>
        <img src="novi-sad.jpg" alt="Petrovaradinska tvrđava i Dunav">
    </div>
</body>
</html>
```

Odgovor na dodatni zadatak: sa `width` kontejner ostaje širok 600px i pojavljuje se horizontalni skrol; sa `max-width` kontejner se sužava zajedno sa prozorom.

### Vežba 3 – index.html

```html
<!DOCTYPE html>
<html lang="sr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moj omiljeni sport</title>
    <link rel="stylesheet" href="stil.css">
</head>
<body>
    <div class="kontejner">
        <h1>Košarka</h1>
        <h2>Zašto volim košarku</h2>
        <p>Košarku igraju dve ekipe sa po pet igrača na terenu. Cilj je ubaciti loptu u koš protivnika, a utakmica traje četiri četvrtine po deset minuta. Volim je jer traži brzinu, preciznost i timski rad.</p>
        <p><a href="https://sr.wikipedia.org/wiki/Кошарка">Pravila košarke</a></p>
        <img src="kosarka.jpg" alt="Košarkaška lopta na terenu">
    </div>
</body>
</html>
```

### Vežba 3 – stil.css

```css
body {
    background-color: rgb(235, 235, 235);
    font-family: Tahoma, sans-serif;
}

.kontejner {
    background-color: rgb(220, 240, 255);
    width: 600px;
    margin: 40px auto;
    padding: 25px;
    text-align: center;
    border: 3px solid rgb(30, 90, 160);
    border-radius: 15px;
}

img {
    width: 350px;
    border-radius: 10px;
}

a {
    color: rgb(30, 90, 160);
    text-decoration: none;
    font-weight: bold;
}

a:hover {
    color: rgb(200, 60, 0);
    text-decoration: underline;
}
```

Dodatni zadatak: `.kontejner:hover { border-color: rgb(200, 60, 0); }`

### Vežba 4 – index.html

```html
<!DOCTYPE html>
<html lang="sr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>O meni</title>
    <link rel="stylesheet" href="stil.css">
</head>
<body>
    <div class="kontejner">
        <img src="avatar.jpg" alt="Avatar">
        <h1>Ana</h1>
        <h2>Učenica 2. razreda, smer IT</h2>
        <p>Volim da crtam i da pravim jednostavne igrice. Slobodno vreme provodim uz odbojku i muziku.</p>
        <p><a href="https://www.w3schools.com/css/">Sajt na kome učim CSS</a></p>
    </div>
</body>
</html>
```

### Vežba 4 – stil.css

```css
body {
    background-color: #ececec;
    font-family: Verdana, sans-serif;
}

.kontejner {
    background-color: #e8f5e9;
    width: 350px;
    margin: 50px auto;
    padding: 30px;
    text-align: center;
    border-radius: 20px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

img {
    display: block;
    margin: 0 auto;
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
}

h1 {
    color: #2e7d32;
}

h2 {
    color: #555555;
    font-size: 18px;
}

a {
    color: #2e7d32;
    font-weight: bold;
}

a:hover {
    color: #e65100;
}
```
