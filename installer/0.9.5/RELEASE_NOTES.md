# 0.9.5 - SUOMI

(english below)

MANUgen-pilottiversio Windows 10- ja 11-käyttöjärjestelmille (x64).

**Lataa vain `MANUgen-setup.exe`.** GitHub lisää automaattisesti mukaan myös lähdekoodiarkistot, mutta niitä ei tarvita.

Asennusohje suomeksi: https://juhanikol.github.io/manugen/

> **Päivitätkö versiosta 0.9.0?** Lue ensin kohta [Päivittäminen versiosta 0.9.0](#upgrading-from-090). Ohjelman poistaminen poistaa nykyään koko asennuskansion, mukaan lukien asetukset, palvelupyynnöt ja tietopohjan.

## Ennen asennusta
- IT-opas: https://github.com/juhanikol/manugen/blob/0.9.5/IT-GUIDE.md
- Noin 6 Gt levytilaa. Mallin käyttöönotto lataa asennuksen jälkeen 1–5 Gt lisätietoja.
- Vaatii Microsoft Visual C++ -ajoympäristön (x64). Asennus edellyttää järjestelmänvalvojan oikeuksia.
- Asenna uuteen tai tyhjään kansioon (oletus: `C:\MANUgen`).

## Mitä uutta

### Tietopohja sovelluksessa (Asetukset ▸ Tietopohja)
- Rakenna ja päivitä tietopohjaa suoraan käyttöliittymässä. Komentoriviä ei tarvita.
- Lisää tiedostoja tai kokonaisia ​​kansioita alikansioineen; tuetut tiedostomuodot: md, txt, docx, pptx, xlsx, xls, pdf ja msg. Rajoitukset: 50 Mt per tiedosto, 1000 tiedostoa, yhteensä 1 Gt.
- Tiedosto, jota ei voida käsitellä, ei enää keskeytä valmisteluprosessia. Näkymä listaa pois jätetyt tiedostot, syyn niiden hylkäämiseen sekä tiedostokohtaiset varoitukset. Muut tiedostot käsitellään normaalisti.
- Voit ladata PDF- tai Office-tiedostosta muunnetun tekstin, korjata sitä ja käyttää sitä alkuperäisen tiedoston sijasta (**Korvaa markdownilla**).
- Uusi tietopohja otetaan käyttöön ilman ohjelman uudelleenkäynnistystä. **Palauta edellinen** -toiminnolla voit palauttaa aiemman version.
- Muokkaaminen on mahdollista vain samalla tietokoneella. Muilta tietokoneilta käsin näkymä näyttää ainoastaan ​​tietopohjan tilan. - Chat-vastauksissa näkyy, mitä tietopohjan lähteitä niissä on käytetty.

### Työnkulkueditori sovelluksessa (Asetukset ▸ Työnkulkujen muokkaus)
- Luo uusi työnkulku tai kopioi olemassa oleva: määritä vaiheet, kentät, vaihekohtaiset kehotteet (prompts) ja riippuvuudet. Valmiina toimitetut työnkulut ovat vain luku -tilassa.
- Suoritusjärjestyksen esikatselusta näkee, mitkä vaiheet suoritetaan rinnakkain.
- Tietopohja otetaan käyttöön vaihekohtaisesti (**Tietopohja (RAG)**). Se on oletuksena pois päältä.
- **Pyydä ehdotusta** ja **Neuvoja mallilta**: käytössä oleva tekoälymalli ehdottaa vaihekohtaista kehotetta, kenttäkuvauksia, valintavaihtoehtoja tai jopa kokonaisen työnkulun vaiheita ja kenttiä. Mitään ei muuteta ennen kuin hyväksyt ehdotuksen.
- **Aja testi** suorittaa luonnoksen tekoälymallin avulla. Toiminto ei tallenna luonnosta eikä palvelupyyntöä (ticket).
- Tallennetut muutokset tulevat voimaan, kun MANUgen käynnistetään uudelleen.
- Palvelupyyntönäkymän (ticket view) nimeksi on muutettu **Työnkulut**.

### Excel-rekisteri työnkulkueditorista käsin
- **Tallennus rekisteriin ▸ Excel-rekisteri** vie hyväksytyt lomakkeet Excel-tiedostoon. Sarakkeiden otsikot ja vietävät kentät määritellään kenttäkohtaisesti.
- Ensimmäinen tallennuskerta luo tyhjän rekisteritiedoston `rekisteri\`-kansioon. Olemassa olevaa tiedostoa ei koskaan korvata uudella.
- Jos vietävät sarakkeet muuttuvat, tallennuksen yhteydessä luodaan työnkulusta uusi versio (esim. "Reklamaatio v2"), jolla on oma rekisterinsä.

### Oletusasetukset
- Uusia oletusasetuksia ja valmiita työnkulkuja, mukaan lukien tekstipohjaiset työnkulut pienemmille tekoälymalleille.
- Uusissa vaiheissa käytetään lämpötila-asetusta (temperature) 1, mikä on suositus useimmille malleille.

### Asennus ja poisto
- Asennusohjelma sallii asennuksen vain uuteen tai tyhjään kansioon taikka aiempaan MANUgen-kansioon. Asennus ei koskaan onnistu aseman juureen.
- Vinkki: Ota ennen poistoa kopiot downloads, runtime ja models kansioista nopeuttaaksesi asennusta, jotta näitä suuria tiedostoja ei ladata uudestaan. Manugen asennuksen jälkeen siirrä kansiot manugen asennushakemistoon.
- Poistotoiminto pyytää vahvistuksen ja poistaa koko asennuskansion: asetukset, työnkulut, palvelupyynnöt, tietopohjan, lokitiedostot, ladatut tekoälymallit sekä mallipalvelimen.
- Poistotoiminto poistaa kansion vain, jos asennusohjelma on merkinnyt sen (`.manugen-install`). ### Muuta
- LUEMINUT.txt sisältää linkit verkko-oppaaseen, IT-oppaaseen sekä yhteystietoihin.
- Käyttöliittymäkirjastot on päivitetty; mukana ovat muun muassa DOMPurify 3.4.17 ja Mermaid 11.16.1. Suoritusympäristö: Node.js 24.23.0.
- Koneistustietokanta (knowledge base): saatavilla pilottiosallistujille erillisenä pakettina pyynnöstä. Se ei sisälly tähän julkaisuun (ehdot: `licenses\content\sandvik-coromant-NOTICE.txt`).

## Päivittäminen versiosta 0.9.0

Päivitysprosessi koostuu varmuuskopioinnista, poistamisesta, asentamisesta ja palauttamisesta. Tarkemmat ohjeet löytyvät tiedostosta LUEMINUT.txt, kohdasta *Päivitys ja poisto*.

1. Sulje MANUgen (sovellusikkuna sekä ticket-demo-konsoli).
2. Kopioi säilytettävät tiedostot ja kansiot asennuskansion ulkopuolelle: `tickets\`, `rag\initial_index\index.sqlite`, `rag\rag.config.json`, `settings.json`, `workflows.json`, `prompts\custom\` sekä tarvittaessa `logs\`. Kopioi myös `models\`, `downloads\` ja `runtime\llama\`, jotta mallia ei tarvitse ladata uudelleen.
3. Poista MANUgen 0.9.0 Windowsin *Asennetut sovellukset* -valikon kautta. **Versiossa 0.9.0 asennuksen poisto ei poista asetuksia tai dataa kansiosta.** Kun olet tehnyt varmuuskopion, poista kansio itse: versio 0.9.5 vaatii, että kohdekansio on joko uusi tai tyhjä.
4. Asenna versio 0.9.5.
5. Palauta kopioidut tiedostot MANUgenin ollessa suljettuna. Älä korvaa uusia `settings.json`- tai `rag.config.json`-tiedostoja vanhoilla versioilla, sillä uudet tiedostot sisältävät uusia asetuksia. Tee tarvittavat muutokset uudelleen uusiin tiedostoihin.
6. Käynnistä MANUgen ja tarkista tiketit, tietopohja (Asetukset ▸ Tietopohja) sekä työnkulut (workflows).

Version 0.9.5 asentaminen suoraan version 0.9.0 päälle ilman aiemman version poistamista on mahdollista, mutta sitä ei tueta: vanhoista asetuksista puuttuvat uudet asetuskentät. ## Tunnetut rajoitukset
- Kokeiluversio. Kielimalli voi olla väärässä; ihminen hyväksyy jokaisen

# 0.9.5 - ENGLISH

MANUgen pilot release for Windows 10 and 11 (x64).

**Download only `MANUgen-setup.exe`.** The "Source code" archives are added by GitHub automatically and are not needed.

Asennusohje suomeksi: https://juhanikol.github.io/manugen/

> **Upgrading from 0.9.0?** Read [Upgrading from 0.9.0](#upgrading-from-090) first. Uninstall now removes the whole installation folder, including your settings, tickets and knowledge base.

## Before you install
- IT guide: https://github.com/juhanikol/manugen/blob/0.9.5/IT-GUIDE.md
- About 6 GB of disk space. The model setup downloads 1–5 GB after installation.
- Microsoft Visual C++ runtime (x64) is needed. Installing it needs administrator rights.
- Install into a new or empty folder (default `C:\MANUgen`).

## What's new

### Knowledge base in the app (Asetukset ▸ Tietopohja)
- Build and update the knowledge base in the user interface. No command prompt is needed.
- Add files or a whole folder with subfolders: md, txt, docx, pptx, xlsx, xls, pdf and msg. Limits: 50 MB per file, 1000 files, 1 GB in total.
- A file that cannot be used no longer stops the preparation. The view lists the excluded files with the reason, and warnings per file. The other files are processed.
- Download the converted text of a PDF or Office file, correct it and use it in place of the original (**Korvaa markdownilla**).
- The new knowledge base is taken into use without a restart. **Palauta edellinen** restores the previous one.
- Editing works only on the same computer. From other computers the view shows the status only.
- Chat answers show the knowledge base sources they used.

### Workflow editor in the app (Asetukset ▸ Työnkulkujen muokkaus)
- Create a workflow or duplicate an existing one: steps, fields, step prompts and dependencies. Shipped workflows are read-only.
- The run order preview shows which steps run in parallel.
- The knowledge base is switched on per step (**Tietopohja (RAG)**). It is off by default.
- **Pyydä ehdotusta** and **Neuvoja mallilta**: the running model suggests a step prompt, field descriptions, choice options, or the steps and fields of a whole workflow. Nothing changes until you accept the suggestion.
- **Aja testi** runs the draft with the running model. It saves no draft and no ticket.
- Saved changes take effect when MANUgen is restarted.
- The ticket view is now called **Työnkulut**.

### Excel register from the workflow editor
- **Tallennus rekisteriin ▸ Excel-rekisteri** exports accepted forms to Excel. Column headers and exported fields are chosen per field.
- The first save creates an empty register in the folder `rekisteri\`. An existing file is never replaced.
- When the exported columns change, saving creates a new version of the workflow (for example "Reklamaatio v2") with its own register.

### Defaults
- New default settings and shipped workflows, including text-based workflows for small models.
- New steps use temperature 1, the recommendation for most models.

### Installer and uninstall
- Setup installs only into a new or empty folder, or into an earlier MANUgen folder. It never installs into a drive root.
- Uninstall asks for confirmation and removes the whole installation folder: settings, workflows, tickets, knowledge base, logs, downloaded models and the model server.
- Uninstall removes a folder only when Setup has marked it (`.manugen-install`).

### Other
- LUEMINUT.txt links to the online guide, the IT guide and contact details.
- Updated user interface libraries, including DOMPurify 3.4.17 and Mermaid 11.16.1. Runtime: Node.js 24.23.0.
- Machining knowledge base: available to pilot participants as a separate package on request. It is not part of this release (terms: `licenses\content\sandvik-coromant-NOTICE.txt`).

## Upgrading from 0.9.0

Updating is backup, uninstall, install and restore. The full guide is in LUEMINUT.txt, section *Päivitys ja poisto*.

1. Close MANUgen (application window and the ticket-demo console).
2. Copy what you want to keep outside the installation folder: `tickets\`, `rag\initial_index\index.sqlite`, `rag\rag.config.json`, `settings.json`, `workflows.json`, `prompts\custom\`, and `logs\` if needed. Copy `models\` and `runtime\llama\` to avoid downloading the model again.
3. Uninstall MANUgen 0.9.0 in Windows *Installed apps*. **The 0.9.0 uninstaller leaves settings and data in the folder.** After the backup, delete the folder yourself: 0.9.5 accepts only a new or empty folder.
4. Install 0.9.5.
5. Restore the copied files while MANUgen is closed. Do not copy the old `settings.json` or `rag.config.json` over the new ones: the new files contain new settings. Make your own changes again in the new files.
6. Start MANUgen and check the tickets, the knowledge base (Asetukset ▸ Tietopohja) and the workflows.

Installing 0.9.5 over 0.9.0 without uninstalling is possible but not supported: the old settings lack the new keys.

## Known limitations
- Pilot version. The language model can be wrong; a person approves every record.
- The files are not code-signed. Windows SmartScreen may show a warning.
- The delivered knowledge base is empty.
- Workflow editor changes take effect after a restart.
- Silent installation has not been tested.

## Files
| File | Purpose |
| --- | --- |
| MANUgen-setup.exe | Windows installer |
| SHA256SUMS.txt | SHA-256 checksum of the installer |
| MANIFEST.json | Every installed file with version and checksum |

SHA-256 of MANUgen-setup.exe: `d92e947d763c2a6e30b4161dabefd2afcb026eebce44cf19cd428cd5c1e807fb`

Contact: juhani.kolehmainen@gmail.com · https://jk-mainen.fi/
