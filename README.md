# LAIMAS ZIEDU PASAULE — bezmaksas interneta katalogs

Gatava statiska mājaslapa latviešu valodā. Nav veikala, groza, maksājumu vai pasūtījumu sistēmas. Apmeklētāji var meklēt augus, filtrēt pēc augu grupas, atvērt katra ieraksta aprakstu un sazināties ar Laimu.

## Saturs
- 66 ieraksti, kas pārnesti no 70 lappušu Word dokumenta (augi, šķirnes un audzēšanas/padomu sadaļas).
- Meklēšana pēc nosaukuma, apraksta un norādītajām īpašībām.
- Filtri pēc augu grupas, A–Z / Z–A kārtošana un detalizēts auga skats.
- Adaptīvs dizains telefoniem un datoriem.
- Tālruņa, WhatsApp, e-pasta un Facebook saites.

## Svarīga attēlu piezīme
Sākotnējā DOCX failā ir 67 iegultu attēlu lietojumi, bet tikai 26 atšķirīgi attēlu faili (viens ir vāka vizuālis). Tāpēc vairākām kataloga pozīcijām oriģinālajā dokumentā atkārtojas viens un tas pats attēls. Vietne šos attēlus saglabā un pārnes; tā neizliekas, ka katram attēlam ir pārbaudīta konkrētās šķirnes autentiskums. Pašā dokumentā attēli marķēti kā “Botānisks vizuāls piemērs”. Pirms publiskas palaišanas ieteicams papildināt trūkstošos/atkārtotos attēlus ar pārbaudītām šķirņu fotogrāfijām un pārliecināties par publicēšanas tiesībām.

## Faili
- `index.html` — sākumlapa un kataloga struktūra
- `style.css` — dizains
- `app.js` — meklēšana, filtri, kārtošana un augu detaļu logi
- `data.json` — augu dati no dokumenta
- `images/` — dokumentā iegultie attēli

## Pārbaude datorā
Atveriet `index.html`. Ja pārlūks neielādē `data.json` no lokālā faila, atveriet termināli šajā mapē un palaidiet `python -m http.server 8000`, pēc tam pārlūkā atveriet `http://localhost:8000`.

## Publicēšana bez maksas ar GitHub Pages
1. Izveidojiet bezmaksas kontu vietnē https://github.com/.
2. Izveidojiet publisku repository ar nosaukumu `laimas-ziedu-pasaule`.
3. Augšupielādējiet visu šīs mapes saturu (nevis ZIP failu): `index.html`, `style.css`, `app.js`, `data.json`, `images/` un `README.md`.
4. Repository atveriet Settings → Pages. Pie Build and deployment izvēlieties Deploy from a branch, branch `main`, folder `/ (root)`, tad Save.
5. GitHub publicēs lapu un parādīs adresi formā `https://JŪSU-LIETOTĀJVĀRDS.github.io/laimas-ziedu-pasaule/`.

Alternatīva ir Netlify bezmaksas plāns; statisku vietni var publicēt, augšupielādējot vietnes mapi Netlify panelī un izpildot platformas norādes. Bezmaksas plānu nosacījumi var mainīties.

## Pirms publicēšanas
- Saņemiet Laimas piekrišanu publicēt tālruni, e-pastu un Facebook profila saiti.
- Pārbaudiet, vai ir tiesības publiski izmantot visas fotogrāfijas.
- Pārskatiet augu nosaukumus, šķirņu krāsas un nepilnos laukus pret piegādātāju etiķetēm. Vietne nepievieno izdomātus datus.
