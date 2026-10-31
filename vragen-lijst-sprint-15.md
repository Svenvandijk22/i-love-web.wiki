
# Vragenlijst Sprint 15

Deze vragenlijst gebruik ik om inzicht te krijgen in mijn eigen vaardigheden en ontwikkelpunten. Door mijn scores te vergelijken met Sprint 14 kan ik zien waarin ik ben gegroeid en waar ik nog aan wil werken.

## JavaScript & SvelteKit

### 1. Ik begrijp JavaScript-fundamenten (variabelen, functies, arrays, objecten, loops).

**Score: 2 punten**

**Bewijs:** [Issue #256 – Filter- en sorteersysteem](https://github.com/fdnd-agency/herstelkompas/issues/256)

Ik heb JavaScript gebruikt bij het bouwen van mijn filter- en sorteersysteem. Ik begrijp de basis steeds beter, maar moet soms nog dingen opzoeken.

### 2. Ik begrijp gevorderde JavaScript-concepten (destructuring, promises, callbacks, closures).

**Score: 2 punten**

**Bewijs:** [RadioInput.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/atoms/RadioInput.svelte)

Ik heb destructuring gebruikt om props uit te lezen in mijn componenten. Andere gevorderde JavaScript-concepten moet ik nog verder oefenen.

### 3. Ik weet wat TypeScript toevoegt aan JavaScript en kan basale type-annotaties lezen.

**Score: 0 punten**

Ik heb deze sprint nog niet met TypeScript gewerkt.

### 4. Ik kan mijn eigen code debuggen in de context van SvelteKit.

**Score: 2 punten**

**Bewijs:** [Pull Request #266](https://github.com/fdnd-agency/herstelkompas/pull/266)

Tijdens het bouwen van mijn componenten ben ik tegen verschillende problemen aangelopen. Ik heb onder andere gewerkt aan de positionering van mijn popover en het oplossen van fouten in mijn componenten.

### 5. Ik kan data ophalen van een REST API (zoals Directus) en verwerken in mijn project.

**Score: 2 punten**

**Bewijs:** [+page.server.js – Behandelingen](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/routes/behandelingen/%2Bpage.server.js)

Ik heb gewerkt met de server-side code van de behandelingenpagina, waar data wordt opgehaald en verwerkt.

### 6. Ik kan data opslaan in een database (zoals Directus) via het SvelteKit framework.

**Score: 2 punten**

Ik heb deze sprint niet specifiek gewerkt aan het opslaan van data in een database. Dit is iets waar ik nog verder mee wil oefenen.

### 7. Ik begrijp hoe file-based routing werkt binnen SvelteKit.

**Score: 2 punten**

**Bewijs:** [+page.server.js – Behandelingen](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/routes/behandelingen/%2Bpage.server.js)

Ik begrijp hoe de mappenstructuur en routes binnen SvelteKit werken en heb hiermee gewerkt in Herstelkompas.

### 8. Ik kan URL driven development toepassen op mijn project.

**Score: 2 punten**

**Bewijs:**
- [Issue #256 – Filter- en sorteersysteem](https://github.com/fdnd-agency/herstelkompas/issues/256)
- [+page.server.js – Behandelingen](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/routes/behandelingen/%2Bpage.server.js)

Bij mijn filter- en sorteersysteem heb ik gewerkt met URL-parameters om de geselecteerde filters en sorteervolgorde te verwerken.

### 9. Ik kan unieke layouts bouwen, die DRY zijn.

**Score: 2 punten**

**Bewijs:** [FilterSorteerBalk.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/organisms/FilterSorteerBalk.svelte)

Ik heb mijn filter- en sorteersysteem opgedeeld in kleinere componenten om herhaling te voorkomen.

### 10. Ik kan herbruikbare componenten bouwen en die met props configureren.

**Score: 3 punten**

**Bewijs:**
- [RadioInput.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/atoms/RadioInput.svelte)
- [FilterMenu.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/molecules/FilterMenu.svelte)

Ik heb herbruikbare componenten gebouwd en gebruik props om dezelfde component verschillende waardes en teksten te geven.

### 11. Ik kan nadenken over de opbouw van een component library / design system (herbruikbaarheid, consistentie).

**Score: 3 punten**

**Bewijs:**
- [Issue #256 – Breakdown-schets](https://github.com/fdnd-agency/herstelkompas/issues/256)
- [FilterSorteerBalk.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/organisms/FilterSorteerBalk.svelte)

Ik heb Atomic Design gebruikt om mijn componenten in te delen in atoms, molecules en organisms. Ook heb ik vooraf een breakdown-schets gemaakt om de structuur te bepalen.

### 12. Ik kan beargumenteren waarom een bepaalde techstack (bijv. SvelteKit vs. React) past bij een project.

**Score: 1 punt**

Ik heb meer ervaring opgedaan met SvelteKit, maar heb nog geen uitgebreide vergelijking gemaakt met andere frameworks.

## Design & Responsive Development

### 13. Ik kan een informatiearchitectuur opzetten en overbrengen aan anderen.

**Score: 2 punten**

**Bewijs:** [Figma – Herstelkompas](https://www.figma.com/design/GAUiQufTO9wFS52DAJHOIw/Herstelkompas?node-id=26-2)

Samen met mijn team heb ik gewerkt aan de opbouw van het platform en de indeling van verschillende pagina's.

### 14. Ik weet wat build tools en linters zijn en ik kan ze gericht inzetten.

**Score: 2 punten**

**Bewijs:** [Pull Request #266](https://github.com/fdnd-agency/herstelkompas/pull/266)

Tijdens het ontwikkelen heb ik gewerkt met SvelteKit en Vite en ben ik waarschuwingen tegengekomen die ik heb onderzocht.

### 15. Ik kan responsive afbeeldingen toepassen (bijv. srcset/sizes of art direction).

**Score: 2 punten**

Ik heb deze sprint niet specifiek gewerkt met responsive afbeeldingen. Dit is iets waar ik nog verder mee wil oefenen.

### 16. Ik kan "the new responsive" toepassen: componentgebaseerd responsive ontwerpen met container queries.

**Score: 1 punt**

**Bewijs:** [Onderzoek Container Queries](https://github.com/Svenvandijk22/i-love-web/issues/2)

Ik heb onderzocht hoe container queries werken en wat het verschil is met media queries. Ik begrijp het principe beter, maar heb ze nog niet toegepast in mijn project.

### 17. Ik kan typografie doordacht toepassen in een webdesign.

**Score: 3 punten**

**Bewijs:** [Figma – Herstelkompas](https://www.figma.com/design/GAUiQufTO9wFS52DAJHOIw/Herstelkompas?node-id=26-2)

Bij het ontwerpen van Herstelkompas heb ik rekening gehouden met leesbaarheid, tekstgroottes en een duidelijke hiërarchie.

### 18. Ik kan compositieprincipes (hiërarchie, ruimte, kleur) toepassen in mijn ontwerp.

**Score: 3 punten**

**Bewijs:** [Figma – Herstelkompas](https://www.figma.com/design/GAUiQufTO9wFS52DAJHOIw/Herstelkompas?node-id=26-2)

We hebben gewerkt aan een rustiger en moderner ontwerp, waarbij we rekening hebben gehouden met gebruikers die gevoelig kunnen zijn voor te veel prikkels.

### 19. Ik kan progressive enhancement toepassen (RAPPE).

**Score: 2 punten**

**Bewijs:** [FilterMenu.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/molecules/FilterMenu.svelte)

Ik heb gebruikgemaakt van native HTML-elementen, zoals formulieren en de Popover API. Hiermee maak ik gebruik van functionaliteit die de browser zelf aanbiedt.

### 20. Ik kan animaties toevoegen met CSS en/of een animatiebibliotheek.

**Score: 2 punten**

**Bewijs:** [FilterButton.svelte – CSS-animatie](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/atoms/FilterButton.svelte#L45-L59)

Ik heb een CSS-animatie toegevoegd waarbij het pijltje van de filterknop draait wanneer het filtermenu geopend wordt.

## Accessibility, Performance & UX

### 21. Ik kan formulieren bouwen met goede validatie, client-side en server-side.

**Score: 2 punten**

**Bewijs:**
- [FilterMenu.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/molecules/FilterMenu.svelte)
- [RadioInput.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/atoms/RadioInput.svelte)

Ik heb een formulier gebouwd met radio-inputs, een fieldset, een legend en een submitknop. Ik begrijp de opbouw beter, maar moet nog verder oefenen met client-side en server-side validatie.

### 22. Ik weet wanneer wel én wanneer niet ARIA toe te passen.

**Score: 2 punten**

**Bewijs:** [RadioInput.svelte](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/atoms/RadioInput.svelte)

Ik heb geleerd dat je met semantische HTML vaak al goede toegankelijkheid kunt bereiken, zonder overal extra ARIA-attributen toe te voegen.

### 23. Ik ken de Core Web Vitals en kan ze meten (bijv. met Lighthouse).

**Score: 2 punten**

**Bewijs:** [Pull Request #266 – Lighthouse-audit](https://github.com/fdnd-agency/herstelkompas/pull/266)

Ik heb een Lighthouse-audit uitgevoerd op de behandelingenpagina. Hierbij heb ik gekeken naar onder andere LCP, render-blocking requests en mogelijke performanceverbeteringen.

### 24. Ik begrijp het verschil tussen server side rendering en client side rendering.

**Score: 2 punten**

**Bewijs:** [+page.server.js – Behandelingen](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/routes/behandelingen/%2Bpage.server.js)

Bij het filter- en sorteersysteem heb ik gewerkt met een server-first aanpak. Hierdoor begrijp ik beter hoe data op de server verwerkt kan worden in plaats van alleen in de browser.

### 25. Ik ontwerp bewust met UI states (loading, error, empty, success) in gedachten.

**Score: 2 punten**

**Bewijs:** [Figma – Herstelkompas](https://www.figma.com/design/GAUiQufTO9wFS52DAJHOIw/Herstelkompas?node-id=26-2)

Bij het ontwerpen heb ik rekening gehouden met verschillende situaties waarin gebruikers terecht kunnen komen. Het ontwerpen van alle UI states is nog een verbeterpunt.

### 26. Ik voeg bewust "UI delight" toe.

**Score: 2 punten**

**Bewijs:**
- [Figma – Herstelkompas](https://www.figma.com/design/GAUiQufTO9wFS52DAJHOIw/Herstelkompas?node-id=26-2)
- [FilterButton.svelte – Animatie](https://github.com/fdnd-agency/herstelkompas/blob/feature/filter-sorteren/src/lib/components/atoms/FilterButton.svelte#L45-L59)

Ik heb gekeken naar kleine details die de gebruikerservaring verbeteren, zoals de animatie van mijn filterknop en het ontwerp van een voortgangsmeter voor de bingokaart.

## Git, Scrum & Projectmanagement

### 27. Ik kan mijn code laten voldoen aan vastgestelde codeconventies en git flow.

**Score: 2 punten**

**Bewijs:** [Pull Request #266](https://github.com/fdnd-agency/herstelkompas/pull/266)

Ik heb gewerkt met een feature branch en mijn code via een pull request laten reviewen. Daarbij heb ik feedback gekregen van teamgenoten.

### 28. Ik kan git op de terminal gebruiken.

**Score: 0 punten**

Ik gebruik voornamelijk GitHub Desktop en heb deze sprint nog niet zelfstandig met Git via de terminal gewerkt.

### 29. Ik kan issues en pull requests gebruiken volgens een vastgestelde workflow.

**Score: 3 punten**

**Bewijs:**
- [Issue #256](https://github.com/fdnd-agency/herstelkompas/issues/256)
- [Pull Request #266](https://github.com/fdnd-agency/herstelkompas/pull/266)

Ik heb mijn werk uitgewerkt in een issue en mijn code ingediend via een pull request. Hier heb ik feedback op gekregen van mijn teamgenoten.

### 30. Ik kan meewerken in een Scrum/Agile werkwijze.

**Score: 2 punten**

**Bewijs:** [GitHub Projectboard](https://github.com/orgs/fdnd-agency/projects/85/views/12)

Tijdens het project werken we in sprints en verdelen we taken via het projectboard. Ook bespreken we de voortgang met het team.

### 31. Ik kan de voortgang van een project inzichtelijk maken.

**Score: 2 punten**

**Bewijs:** [GitHub Projectboard](https://github.com/orgs/fdnd-agency/projects/85/views/12)

Ik gebruik het projectboard om bij te houden welke taken nog gedaan moeten worden, waar ik mee bezig ben en welke taken afgerond zijn.

### 32. Ik kan een project professioneel opleveren, inclusief documentatie voor overdracht.

**Score: 2 punten**

**Bewijs:**
- [Issue #256 – Documentatie](https://github.com/fdnd-agency/herstelkompas/issues/256)
- [Pull Request #266 – Documentatie en feedback](https://github.com/fdnd-agency/herstelkompas/pull/266)

Ik heb mijn werk gedocumenteerd in mijn issue en pull request. Hierin staat hoe ik mijn componenten heb opgebouwd, welke keuzes ik heb gemaakt en welke feedback ik heb gekregen.

### 33. Ik kan een project live zetten via een hostingdienst (zoals Netlify) en begrijp de basis van DNS.

**Score: 1 punt**

**Bewijs:** [Netlify – Deploy preview](https://deploy-preview-266--herstelkompas-dev-master.netlify.app/)

Mijn filter- en sorteersysteem is te bekijken via een Netlify deploy preview. Ik heb hiermee ervaring opgedaan met het bekijken en testen van een deployment, maar heb nog niet zelfstandig een website live gezet of met DNS gewerkt.

