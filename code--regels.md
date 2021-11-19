# code regels voor de oba campaign styletile
[code guide source](https://codeguide.co)

## HTML
• Gebruik geen hoofdletters voor tags.
• Gebruik zachte tabbladen met twee spaties.
• Geneste elementen twee spaties.
• dubbele aanhalingstekens op attributen.
• Voeg geen schuine streep toe aan zelfsluitende elementen.
• Optionele afsluitende tags (bijv. </li> of </body>).

### HTML5-documenttype
standaardmodus aan het begin van elke HTML-pagina.

### Taalkenmerk
Van de HTML5-specificatie:
het lang attribuut in de specificatie. 

### IE-compatibiliteitsmodus
Het is niet nodig om de <meta>-tag voor documentcompatibiliteit van Internet Explorer met IE11 op te nemen. Dit werd gebruikt door IE10 en lager om de hoogste compatibiliteitsmodus voor de verouderde browser aan te geven. Microsoft Edge ondersteunt geen documentmodi. 

### Tekencodering
expliciete tekencodering aan geven. Voor het vermijden van karakterentiteiten in uw HTML, op voorwaarde dat hun codering overeenkomt met die van het document (meestal UTF-8).

### CSS en JavaScript omvat
Volgens de HTML5-specificatie is het meestal niet nodig om een type op te geven wanneer CSS- en JavaScript-bestanden worden opgenomen als tekst/css en tekst/javascript hun respectievelijke standaardwaarden zijn.

### HTML5-specificatie-links
• Link gebruiken
• Stijl gebruiken
• Script gebruiken

### Praktisch boven zuiverheid
Gebruik waar mogelijk de minste hoeveelheid markeringen met zo min mogelijk ingewikkeldheden.

### Attribuutvolgorde
HTML-attributen moeten in deze specifieke volgorde komen om de code gemakkelijker te kunnen lezen.
•	klas
• id, naam
•	gegevens-*
• src, voor, type, href, waarde
• titel, alt
• rol, aria-*

Klassen zorgen voor geweldige herbruikbare componentenId's zijn specifieker en moeten spaarzaam worden gebruikt (bijvoorbeeld voor bladwijzers op de pagina), zodat ze op de tweede plaats komen.

### Booleaanse attributen
Een boolean attribuut is een attribuut dat geen gedeclareerde waarde nodig heeft. XHTML vereist dat u een waarde aangeeft, maar HTML5 heeft zo'n vereiste niet.

### Markup verminderen
Vermijd waar mogelijk overbodige bovenliggende elementen bij het schrijven van HTML. Vaak vereist dit iteratie en refactoring, maar levert het minder HTML op.

