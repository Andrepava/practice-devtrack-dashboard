# EX-01 — DevTrack Dashboard

> Independent Web Development Practice · HTML5 & CSS3

## 1. Obiettivo

Realizzare una dashboard personale statica per uno studente di sviluppo web, consolidando le competenze acquisite durante il corso Boolean AI Web Developer.

- **Repository:** `practice-devtrack-dashboard`
- **Livello:** intermedio rispetto al programma affrontato
- **Sviluppo:** manuale, senza generazione di codice tramite AI
- **Supporto AI:** tutoraggio, spiegazioni, debugging guidato e code review
- **Lingua dell'interfaccia, delle classi, dei commit e del README:** inglese

## 2. Contenuti obbligatori

- [ ] Header con logo testuale `DevTrack`, navigazione (`Overview`, `Progress`, `Resources`) e avatar con iniziali `AP`.
- [ ] Introduzione: `Welcome back, Developer.` e `Keep building your future.`
- [ ] Tre card riepilogative:
  - Completed — 12 Exercises
  - Study hours — 48 Hours
  - Current streak — 7 Days
- [ ] Pannello `Learning Progress` con quattro progress bar:
  - HTML — 100%
  - CSS — 75%
  - Flexbox — 85%
  - Grid — 50%
- [ ] Pannello `Next Lesson` con titolo `CSS Layout`, data `December 19`, orario `09:00 AM` e badge `UPCOMING`.
- [ ] Pannello `Recent Activity` con tre attività:
  - CSS Grid lesson completed — Dec 17
  - Responsive exercise completed — Dec 15
  - Flexbox exercise completed — Dec 12
- [ ] Footer con `© 2026 DevTrack` e `Built with HTML/CSS`.

Tutti i dati sono statici e dimostrativi, non devono essere aggiornabili dall'utente.

## 3. Design system

| Elemento | Valore |
| --- | --- |
| Background pagina | `#0F172A` |
| Background pannelli | `#1E293B` |
| Background secondario | `#334155` |
| Colore primario | `#38BDF8` |
| Colore successo | `#22C55E` |
| Colore attenzione | `#F59E0B` |
| Testo principale | `#F8FAFC` |
| Testo secondario | `#94A3B8` |
| Bordi | `#334155` |
| Font | Inter |
| Border radius pannelli | 12px |
| Spaziature di riferimento | 8px, 16px, 24px, 32px |
| Larghezza massima contenuti | 1200px |

Palette e font obbligatori. Le altre scelte estetiche possono essere adattate mantenendo coerenza visiva.

## 4. Layout responsive

I wireframe indicano la disposizione dei contenuti, non le proporzioni esatte o la struttura HTML/CSS da adottare.

### Desktop — da 1024px

```text
+--------------------------------------------------------+
| DevTrack     Overview     Progress     Resources    AP |
+--------------------------------------------------------+

  Welcome back, Developer.
  Keep building your future.

+-----------------+ +-----------------+ +----------------+
| Completed       | | Study hours     | | Current streak |
| 12 Exercises    | | 48 Hours        | | 7 Days         |
+-----------------+ +-----------------+ +----------------+

+-------------------------------------+ +----------------+
| Learning Progress                   | | Next Lesson    |
| HTML                      100%      | | CSS Layout     |
| CSS                        75%      | | December 19    |
| Flexbox                    85%      | | 09:00 AM       |
| Grid                       50%      | | UPCOMING       |
+-------------------------------------+ +----------------+

+--------------------------------------------------------+
| Recent Activity                                        |
| CSS Grid lesson completed                       Dec 17 |
| Responsive exercise completed                   Dec 15 |
| Flexbox exercise completed                      Dec 12 |
+--------------------------------------------------------+

+--------------------------------------------------------+
| © 2026 DevTrack                    Built with HTML/CSS |
+--------------------------------------------------------+
```

- [ ] Tre card riepilogative affiancate e di uguale larghezza.
- [ ] Learning Progress e Next Lesson affiancati; il primo occupa circa due terzi dello spazio disponibile.
- [ ] Recent Activity a larghezza piena.
- [ ] Navigazione completa visibile.
- [ ] Footer con i due testi su una riga.

### Tablet — da 768px a meno di 1024px

```text
+--------------------------------------+
| DevTrack   Overview   Progress    AP |
+--------------------------------------+
  Welcome back, Developer.
  Keep building your future.
+------------------+ +-----------------+
| Completed        | | Study hours     |
+------------------+ +-----------------+
+--------------------------------------+
| Current streak                       |
+--------------------------------------+
+--------------------------------------+
| Learning Progress                    |
+--------------------------------------+
+--------------------------------------+
| Next Lesson                          |
+--------------------------------------+
+--------------------------------------+
| Recent Activity                      |
+--------------------------------------+
| Footer                               |
+--------------------------------------+
```

- [ ] Prime due card affiancate; terza card a larghezza piena.
- [ ] Learning Progress, Next Lesson e Recent Activity incolonnati.
- [ ] Voce `Resources` nascosta.
- [ ] Tutti i contenuti originali conservati, salvo la voce di navigazione indicata.

### Mobile — meno di 768px

```text
+------------------------+
| DevTrack            AP |
+------------------------+
  Welcome back, Developer.
  Keep building your future.
+------------------------+
| Completed              |
+------------------------+
| Study hours            |
+------------------------+
| Current streak         |
+------------------------+
| Learning Progress      |
+------------------------+
| Next Lesson            |
+------------------------+
| Recent Activity        |
+------------------------+
| © 2026 DevTrack        |
| Built with HTML/CSS    |
+------------------------+
```

- [ ] Tutti i pannelli disposti in una sola colonna.
- [ ] Header con logo e avatar, senza voci di navigazione.
- [ ] Progress bar leggibili, con nome e percentuale visibili.
- [ ] Footer con testi incolonnati e centrati.
- [ ] Tutti i contenuti originali conservati, salvo le voci di navigazione.

## 5. Requisiti tecnici obbligatori

- [ ] HTML semantico e struttura coerente.
- [ ] Foglio di stile CSS esterno.
- [ ] Utilizzo appropriato di CSS Grid.
- [ ] Almeno un layout Grid con elementi che occupano più celle.
- [ ] Utilizzo appropriato di Flexbox.
- [ ] Utilizzo del normale flusso del documento quando sufficiente.
- [ ] Dimensionamento responsive e Media Query.
- [ ] Progress bar realizzate esclusivamente mediante HTML e CSS, coerenti con le percentuali indicate.
- [ ] Effetti hover sugli elementi di navigazione visibili.
- [ ] Nessun overflow orizzontale indesiderato.
- [ ] Classi con nomi significativi in inglese.
- [ ] Codice leggibile, organizzato e manutenibile, senza complessità non necessaria.
- [ ] Conventional Commits in inglese, coerenti con le modifiche apportate.
- [ ] README finale in inglese con obiettivo, tecnologie, competenze consolidate e screenshot.

La scelta di quali sezioni gestire con Grid, Flexbox o normale flusso del documento è parte integrante dell'esercizio. Non è richiesta una particolare implementazione del layout.

## 6. Bonus facoltativi

- [ ] Grid Naming: utilizzo di linee o aree nominate dove migliorano la leggibilità.
- [ ] Positioning: indicatore di stato sovrapposto all'avatar.
- [ ] Iconografia: Bootstrap Icons o Font Awesome.
- [ ] Accessibilità: gestione degli stati di focus.
- [ ] Deployment tramite GitHub Pages.

## 7. Scope lock

Non introdurre:

- JavaScript, framework CSS o framework JavaScript.
- Backend, database, API o autenticazione.
- Salvataggio dei progressi o funzionalità dinamiche.
- Grafici dinamici o navigazione effettiva tra più pagine.
- Generazione di codice tramite AI.

La dashboard è un esercizio statico: nessuna funzionalità aggiuntiva è richiesta.

## 8. Verifica finale

- [ ] Verificare le tre visualizzazioni tramite DevTools.
- [ ] Verificare il comportamento anche a larghezze intermedie e in prossimità dei breakpoint.
- [ ] Controllare testi, spaziature, allineamenti, progress bar e assenza di overflow.
- [ ] Verificare che ogni strumento CSS utilizzato sia giustificato dalle esigenze del layout.
- [ ] Completare README e versionamento.
- [ ] Sottoporre il codice a code review.


