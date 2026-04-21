<img width="959" height="440" alt="image" src="https://github.com/user-attachments/assets/50a2d719-0401-4ebe-bd0a-4ddb86ab5a5f" />
<img width="959" height="371" alt="image" src="https://github.com/user-attachments/assets/25a6a995-21e1-4f83-93d1-30ed560be35b" />
<img width="959" height="221" alt="image" src="https://github.com/user-attachments/assets/97ca47ae-830e-4d67-88da-0392423bceb6" />

**WebPageTest – User Experience Enhanced Website**

Voor deze opdracht heb ik een WebPageTest uitgevoerd op mijn website (https://user-experience-enhanced-website-1-upig.onrender.com/
) om te onderzoeken hoe de website technisch laadt en waar eventuele performanceproblemen zitten. WebPageTest laat zien hoe de pagina stap voor stap wordt opgebouwd en geeft daarbij Core Web Vitals en een waterfall chart met alle netwerkverzoeken.

Na het starten van de test heb ik de resultaten bekeken en vervolgens het tabblad Waterfall geopend om te analyseren hoe de website precies wordt geladen.

**Desktop resultaten**

De desktop test laat zien dat de website extreem snel presteert en bijna direct zichtbaar wordt voor de gebruiker. De First Contentful Paint gebeurt al binnen een halve seconde, wat betekent dat de eerste content vrijwel meteen op het scherm verschijnt.

Ook de Largest Contentful Paint is erg snel, waardoor de belangrijkste content al binnen ongeveer één seconde volledig geladen is. Daarnaast is de Total Blocking Time nul, wat betekent dat JavaScript de website niet vertraagt en de pagina direct interactief is. De layout blijft volledig stabiel zonder verschuivingen, wat zorgt voor een rustige en voorspelbare gebruikerservaring.

**Waterfall analyse**

In de waterfall chart is te zien dat de HTML, CSS, JavaScript en afbeeldingen allemaal direct worden geladen zonder grote wachttijden. De belangrijkste bestanden worden snel opgepakt door de browser en parallel geladen, wat zorgt voor een efficiënte laadtijd.

De website maakt gebruik van meerdere afbeeldingen en enkele externe bronnen van milledoni.nl. Deze externe afbeeldingen kunnen invloed hebben op de performance als ze trager laden of afhankelijk zijn van externe servers. De JavaScript-bestanden zijn relatief klein en veroorzaken geen merkbare vertraging in de rendering.

Wat ook opvalt is dat er geen lange wachttijden of blokkerende resources zijn, wat betekent dat de browser direct kan beginnen met het renderen van de pagina zonder dat belangrijke bestanden worden tegengehouden.

**Conclusie**

De WebPageTest laat zien dat de website zeer goed geoptimaliseerd is voor desktopgebruik. De pagina laadt snel, is direct interactief en heeft geen grote performanceproblemen zoals blocking scripts of layout shifts.

De belangrijkste verbeterpunten zitten vooral in het optimaliseren van externe afbeeldingen en het verminderen van afhankelijkheden van externe bronnen, maar verder is de performance uitstekend.