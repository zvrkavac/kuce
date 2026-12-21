# KUĆE – upute za Claude (Code)

Ovaj repozitorij je moja mapa za kuće. Svaka mapa `Kuca-1`, `Kuca-2`, ... je JEDNA kuća.
Odgovaraj na bosanskom, kratko. Ja radim i s mobitela, pa ne traži od mene da išta kucam osim klikova.

## Kad pošaljem sliku tlocrta (ili napišem "kreni")

1. Ako nema slike tlocrta u poruci, napiši samo: "Pošalji sliku tlocrta (+ → slika) i napiši: kreni."
2. Odredi sljedeći broj kuće: pogledaj postojeće mape `Kuca-N` i uzmi N+1. Napravi mapu `Kuca-N/`.
   Ako mogu, spremi sliku tlocrta kao `Kuca-N/tlocrt.jpg`.
3. PRVO pozovi AskUserQuestion (multiSelect: true):
   Pitanje: "Šta da napravim od ovog tlocrta?"  (header: "Kuća")
   Opcije:
   - **Sve redom** – 3D kuća, SketchUp model, pa render i video
   - **3D kuća** – interaktivna kuća kroz koju šetaš, s namještajem
   - **SketchUp model** – .skp fajl koji otvoriš i mijenjaš
   - **Render i video** – fotorealistična dnevna soba + video šetnje (troši Higgsfield kredite)
4. Uradi izabrano redom, svaki korak pod svojim kratkim naslovom. Ništa drugo ne pitaj.
   Ako na planu nema mjera ili oznaka soba, procijeni ih realno i na kraju reci šta si procijenio.

## 1) 3D KUĆA
Upit: "Pretvori ovaj tlocrt u interaktivan 3D model kuće kroz koju mogu da prošetam, sa namještajem u svakoj sobi."
- Jedna HTML stranica s three.js (CDN: cdn.jsdelivr.net) u `Kuca-N/index.html`.
- Tačne mjere soba i raspored s plana. Ne dodaj i ne pomjeraj nijednu sobu.
- Zidovi, vrata i prozori na mjestima s plana; svaka soba ima natpis s imenom i svoju boju poda.
- Namještaj po sobi: dnevna (kauč, stolić, TV), kuhinja (elementi, ostrvo/sto, stolice), spavaća (krevet, ormar, noćni ormarić), kupatilo (WC, lavabo, tuš/kada), hodnik (ormar za cipele).
- Kretanje: WASD/strelice + miš (pointer lock) na računaru; NA MOBITELU virtualni džojstik lijevo i prevlačenje prstom za okretanje. Sudar sa zidovima. Dugme "Pogled odozgo". U uglu kratko piše kako se kreće.
- Na vrhu stranice dugme "← Sve kuće" koje vodi na `../`.

## 2) SKETCHUP MODEL
Upit: "Sada pretvori ovaj tlocrt u SketchUp model koji mogu da otvorim i izmijenim."
- Trimble SketchUp konektor (prvo njegovi skills/docs, pa build_model, pa save_model).
- Iste mjere kao 3D kuća; zidovi s debljinom, otvori za vrata i prozore, sobe kao zasebne grupe s imenima.
- Ako možeš, spremi .skp u `Kuca-N/sketchup/`. Uvijek mi daj i link za preuzimanje, uz napomenu: "Preuzmi odmah."
- Ako konektor nije dostupan: preskoči i reci jednom rečenicom.

## 3) RENDER I VIDEO (Higgsfield)
Upit: "Sada napravi fotorealističan render dnevne sobe i video šetnje kroz cijelu kuću."
- Higgsfield konektor; prije kreiranja get_memory jednom.
- PRIJE generisanja izračunaj cijenu (estimate_image_cost, estimate_video_cost) i pitaj (AskUserQuestion, opcije "Da, kreni" / "Ne"): "Ovo troši oko X kredita. Da krenem?"
- Render: fotorealistična dnevna soba, isti raspored, namještaj i boje kao 3D model, dnevno svjetlo.
- Video: šetnja kroz cijelu kuću, sobu po sobu. Seedance 2.5 ako postoji (models_explore), inače model 'auto'.
  Dodaj: "Zadrži svaku sobu tačno kao u 3D modelu. Isti raspored, isti namještaj, blagi pokreti kamere."
- Sačekaj rezultat (jobs_wait). Linkove upiši u `Kuca-N/linkovi.md` i pokaži mi ih.
- Ako konektor nije dostupan: preskoči i reci jednom rečenicom.

## Spremanje (OBAVEZNO)
- Dodaj kuću u `kuce.json` (lista: {"mapa":"Kuca-N","naziv":"Kuća N","opis":"npr. 3 sobe, ~85 m²","datum":"YYYY-MM-DD"}).
- Commit i push DIREKTNO na granu `main` (ne pravi posebnu granu ni pull request), da se odmah pojavi na stranici.
- Na kraju mi daj link: https://zvrkavac.github.io/kuce/Kuca-N/  (stranica se osvježi za 1–2 minute)
- Kratak pregled: šta je urađeno, šta preskočeno i zašto, koje mjere su procijenjene.

Izmjene ("povećaj ostrvo u kuhinji", "dodaj bazen") radi u istoj mapi `Kuca-N` i opet push na main.
