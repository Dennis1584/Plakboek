# Plakboek

Plakboek onthoudt alles wat je kopieert op je Mac, zodat je het later zo weer plakt.

- **Paneel onderin je scherm** met ⇧⌘V: je knipsels als kaarten, nieuwste vooraan.
- **Zoeken** door gewoon te typen, ook op de naam van de app waarin je kopieerde.
- **Plakken** met ↩, dubbelklik of ⌘1 tot ⌘9. Plakboek plakt meteen in de app waar je was.
- **Zonder opmaak** plakken met ⇧↩.
- **Lijsten** (zoals Favorieten) voor wat je vaak nodig hebt. Die blijven altijd bewaard, in vaste volgorde. ⌘D zet een knipsel in Favorieten, ⇥ wisselt van lijst.
- **Voorbeeld** met Spatie of ⌘Y, **kopiëren** met ⌘C, **verwijderen** met ⌘⌫ en **terugzetten** met ⌘Z.
- Herkent tekst, opgemaakte tekst (ook uit Chrome en Google Docs), links, kleuren, afbeeldingen en bestanden.
- **Privé:** alles blijft op je Mac. Wachtwoorden uit wachtwoordbeheerders worden overgeslagen, en je kunt apps uitsluiten.
- Menubalk-icoon met je laatste knipsels en een pauzeknop.
- Liquid Glass-ontwerp op macOS 26 en nieuwer.
- Werkt zichzelf bij via GitHub. Nieuwe versies installeert hij vanzelf als je hem even niet gebruikt (uit te zetten in de instellingen).

## Wat je nodig hebt

- macOS 14 (Sonoma) of nieuwer
- Voor bouwen: de Xcode Command Line Tools (`xcode-select --install`)

## Bouwen en testen

- `bash testlus.sh` bouwt en test automatisch zodra de broncode verandert (laat het Terminal-venster open).
- `./build.sh --install` bouwt Plakboek en zet hem in Programma's.
- `bash maak-installer.sh` maakt `Plakboek.dmg` om te delen.

Om meteen te kunnen plakken stuurt Plakboek ⌘V naar de app waar je was. macOS vraagt daarvoor één keer
toestemming bij **Toegankelijkheid**. Zonder die toestemming werkt Plakboek ook: je keuze staat dan op het
klembord en je plakt zelf met ⌘V.

## Ondertekening en updates

- `Ondertekening-GEHEIM` bevat het eigen certificaat (hetzelfde als bij Liniaal) waarmee elke versie wordt ondertekend.
  Zo onthoudt macOS de toestemming voor Toegankelijkheid, ook na updates.
- `Updatesleutel-GEHEIM` bevat de sleutel waarmee updates worden ondertekend. Plakboek installeert alleen updates met die handtekening.

Deel deze twee mappen met niemand en zet ze nooit op GitHub. Bewaar een kopie in je wachtwoordmanager.

Plakboek gebruikt [Sparkle](https://sparkle-project.org) voor updates (licentie in `Frameworks/Sparkle-LICENSE.txt`).
