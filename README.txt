# Höjd över havet – webbapp

## Innehåll
- `index.html` – appen
- `manifest.webmanifest` – installationsinställningar (PWA)
- `sw.js` – enkel cache för appens egna filer
- `icons/` – ikoner

## Publicera gratis med GitHub Pages
1. Logga in på GitHub och skapa ett nytt, offentligt repository, till exempel `hojd-over-havet`.
2. Ladda upp alla filer och mappar i den här zip-filen (inte själva zip-filen).
3. Öppna repositoryts **Settings → Pages**.
4. Under **Build and deployment**, välj **Deploy from a branch**, välj `main` och `/ (root)`, och spara.
5. Vänta tills GitHub visar webbplatsens adress. Den brukar vara `https://DITT-ANVÄNDARNAMN.github.io/hojd-over-havet/`.

## Lägg till på iPad
1. Öppna webbplatsens HTTPS-adress i Safari (inte i en inbyggd webbläsare).
2. Tryck på Dela-knappen.
3. Välj **Lägg till på hemskärmen**.
4. Ändra namnet om du vill och tryck **Lägg till**.

## Funktion
Skriv en ort per rad, gärna med land. Appen hämtar koordinater via Open-Meteo Geocoding och höjd via Open-Meteo Elevation. Favoriter sparas lokalt i webbläsaren på enheten.

## Viktigt
- Den här zip-filen är appens färdiga webbplatsfiler, men den är inte publicerad på internet ännu.
- PWA-installation på iPad kräver att webbplatsen ligger på en HTTPS-adress.
- Sökning kräver internetanslutning. Appens skal kan cachelagras, men höjddata hämtas online.
- Höjden gäller en koordinat som ortsökningen väljer, inte nödvändigtvis ortens centrum eller högsta punkt.
