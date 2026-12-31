# Keyword Research — domanda di ricerca e keyword dei competitor (Ubersuggest)

**Agenti:** SA2 (modalità `mercato`) · SA1 (modalità `competitor`) · orchestratore (modalità `incrocio` e, solo come riserva, `raccolta`)
**Output:** `intermediate/keyword_demand.md` · `intermediate/keyword_competitor.md` · `intermediate/keyword_gap.md` (riserva: `intermediate/ubersuggest_demand.md`, `intermediate/ubersuggest_competitor.md`)
**Prerequisiti:** connettore ufficiale **Ubersuggest** collegato all'account Claude (`mcp__Ubersuggest__*`). Nessuna chiave nel repository.
**Fonte aggiuntiva, non sostitutiva:** non rimpiazza VOC (`18`), recensioni (`47`), Meta (`19`, `52`) né Google Transparency (`62`).

Il VOC dice **con quali parole** il cliente racconta il problema. `62` dice **cosa promettono** i competitor a chi cerca. Questa skill aggiunge **quanto** si cerca, **con quale intento**, **a che prezzo** e **chi intercetta già** quella domanda.

---

## Step 0 — Verifica del collegamento

1. Nei subagenti gli strumenti sono **differiti**: compaiono solo per nome e vanno caricati con `ToolSearch` prima dell'uso. Dichiarali assenti solo se la ricerca non li trova.
   - SA2: `select:mcp__Ubersuggest__auth_status,mcp__Ubersuggest__user_limits,mcp__Ubersuggest__location_suggest,mcp__Ubersuggest__keyword_overview,mcp__Ubersuggest__match_keywords,mcp__Ubersuggest__google_suggestions,mcp__Ubersuggest__keyword_metrics,mcp__Ubersuggest__serp_analysis`
   - SA1: `select:mcp__Ubersuggest__auth_status,mcp__Ubersuggest__user_limits,mcp__Ubersuggest__location_suggest,mcp__Ubersuggest__serp_analysis,mcp__Ubersuggest__domain_overview,mcp__Ubersuggest__domain_keywords,mcp__Ubersuggest__domain_top_pages,mcp__Ubersuggest__competitors`
2. `auth_status` → `authenticated: true`. `user_limits` → `usage.account.reports` (limite **giornaliero**) e `monthly_keyword_metrics_updates` (crediti **mensili**).
3. Se da subagente non hai accesso, cerca i file di riserva `intermediate/ubersuggest_*.md` (modalità `raccolta`) e lavora su quelli, citandoli come fonte.
4. Se mancano anche quelli, o il limite è esaurito: scrivi nel file di output `[EVIDENZA INSUFFICIENTE] Ubersuggest non disponibile`, segnalalo nel rapporto finale all'orchestratore e **prosegui**. La ricerca resta valida senza. Mai stimare un volume a memoria.

Non riportare nei deliverable l'email o i dati dell'account.

## Step 1 — Mercato e lingua (sempre espliciti)

Paese e lingua vengono da `context/brand/business_profile.md` e `context/campaign/brief.md`.

- `locId` si ricava da `location_suggest`, mai a memoria. **Italia = `2380`**, `language: "it"`.
- `locId` e `language` vanno passati **in ogni chiamata**: senza, gli strumenti usano l'inglese, i dati globali o gli Stati Uniti.
- Più paesi = una raccolta per paese. I volumi di paesi diversi non si sommano.

---

## Modalità `mercato` (SA2) → `intermediate/keyword_demand.md`

### M1 — Termini di partenza
5-10 termini, da: categoria come la chiamano i clienti (business profile), verbatim VOC, struggling moment e switch trigger. Per ognuno annota l'origine. Se il VOC non c'è ancora, parti dal business profile e marca i termini `ipotesi da validare`.

Usa **termini brevi** (1-3 parole). Un termine già lungo restituisce quasi solo varianti a volume zero: se succede, accorcialo e ripeti.

### M2 — Raccolta

| Dato | Strumento | Note |
|---|---|---|
| Volume, CPC, difficoltà, intento, serie mensile | `keyword_overview` | per i termini di partenza e le keyword scelte |
| Keyword correlate con metriche | `match_keywords` | `sortby: "-search_volume"`; `limit` è indicativo |
| Domande e coda lunga | `google_suggestions` | `country: "it"`; **senza metriche**, centinaia di righe: solo sui 2-3 termini migliori |
| Intento mancante | `keyword_metrics` con `metric: "search_intent"` | solo sulle keyword che entrano nel deliverable |
| Chi occupa i risultati | `serp_analysis` | riporta `updated_at`; annota AI Overview e "Le persone hanno chiesto anche" |

### M3 — Pulizia
Scarta e conta: varianti con lettere o cifre isolate (`… m`, `… 7`), omonimi, altri paesi, marchi non pertinenti, duplicati per ordine delle parole. Scrivi quante righe hai raccolto e quante tenuto.

### M4 — Domanda manifesta e intento
La **domanda manifesta** è ciò che le persone già digitano. Per ogni intento riporta numero di keyword, volume sommato (dopo aver tolto i duplicati) e CPC mediano:

| Intento | N. keyword | Volume stimato | CPC mediano (USD) | Cosa sta cercando di fare chi scrive |
|---|---|---|---|---|

Le keyword senza intento restano in una riga `non classificato`. La domanda **latente** non si vede qui: emerge dal VOC.

### M5 — Raggruppa per problema, non per parola
Ogni gruppo si collega a un job, un dolore o un trigger di SA2. Un gruppo senza riscontro nel VOC si tiene, ma marcato `ipotesi da validare`.

---

## Modalità `competitor` (SA1) → `intermediate/keyword_competitor.md`

### C1 — Competitor organici (chi intercetta già la domanda)

1. Prendi 5-10 keyword commerciali o transazionali: dalla categoria del business profile e dal brief. **Non aspettare SA2**: i due agenti sono indipendenti.
2. `serp_analysis` su ognuna (senza `refresh`). Tieni solo i risultati `type: "organic"`.
3. Conta in quante keyword compare ogni dominio:

| Dominio | Keyword in cui compare | Posizione migliore | Autorevolezza | Tipo | Già nel tiering? |
|---|---|---|---|---|---|

4. Classifica il **tipo** dopo aver aperto il sito: concorrente · comparatore/portale · media/blog · fornitore di altro. Solo i concorrenti entrano nel tiering, proposti come `da confermare`.
5. Un dominio che compare una volta sola è un indizio, non un competitor.

`competitors` serve da controllo incrociato, mai come fonte unica.

### C2 — Keyword e traffico stimato

Parti dai **domini** dei competitor già identificati nel tiering (Fase 1) più quelli confermati in C1, massimo 5-8.

| Dato | Strumento | Note |
|---|---|---|
| Quadro del dominio | `domain_overview` | traffico e autorevolezza sono **stime** |
| Keyword organiche | `domain_keywords` con `searchType: "organic"` | |
| Keyword a pagamento | `domain_keywords` con `searchType: "paid"` | da incrociare con `62` |
| Pagine che portano traffico | `domain_top_pages` | solo per i competitor a minaccia alta |

Riporta il traffico così:

| Dominio | Traffico organico stimato/mese | Keyword organiche | % non-brand (sul campione) | Traffico paid stimato | Autorevolezza | Tendenza 12 mesi |
|---|---|---|---|---|---|---|

**Regole:**
- **Separa brand e non-brand.** Le keyword con il nome del competitor misurano la sua notorietà, non la domanda di mercato.
- **Attenzione agli omonimi.** Un marchio con un nome comune eredita keyword estranee, e `competitors` propone domini che non c'entrano. Un candidato entra nel tiering solo dopo averne verificato il sito.
- **Nessun dato a pagamento ≠ nessun annuncio.** Significa "non rilevato da Ubersuggest". La verifica è `62`: se il Transparency Center mostra annunci Search, vale quello, e la discrepanza si dichiara.
- **I dati a pagamento possono contraddirsi.** Nei test `domain_overview` indicava 1 keyword a pagamento e `domain_keywords` ne elencava 3 per lo stesso dominio. Riporta entrambi, non scegliere in silenzio e non dedurne la spesa.
- Il traffico stimato **non** è un dato di analytics: serve a confrontare i competitor fra loro, non a calcolarne i ricavi.
- Le keyword a pagamento di Ubersuggest sono rilevazioni sulla pagina dei risultati, non l'elenco d'asta del competitor.

---

## Modalità `incrocio` (orchestratore, dopo SA1 ∥ SA2) → `intermediate/keyword_gap.md`

Nessuna nuova raccolta: incrocia i due file. SA1 e SA2 restano indipendenti.

| Gruppo | Volume | Intento | CPC (USD) | Competitor in organico | Competitor a pagamento (`62` + `64`) | Dolore VOC | Verdetto |
|---|---|---|---|---|---|---|---|

- **Libero:** domanda rilevata, dolore presente nel VOC, competitor assenti o deboli.
- **Conteso:** domanda rilevata e più competitor presenti.
- **Latente:** dolore forte nel VOC ma volume minimo → non è un dolore inesistente: si aggredisce in interruzione (Meta), non in Search.
- **Senza riscontro:** volume presente, nessun dolore nel VOC → `ipotesi da validare`.

"Libero" è un'ipotesi finché `62` non conferma l'assenza di annunci. Se `62` non è girata, dichiaralo.

---

## Modalità `raccolta` (orchestratore, solo riserva)

Si usa **solo** se un subagente segnala di non accedere a Ubersuggest mentre l'orchestratore ci riesce. In condizioni normali SA1 e SA2 interrogano il connettore da soli.

1. L'orchestratore esegue M1-M3 e scrive `intermediate/ubersuggest_demand.md`; esegue C1-C2 e scrive `intermediate/ubersuggest_competitor.md`. Serve solo la parte che manca.
2. Ogni file contiene i dati raccolti senza interpretazione: strumento, parametri, data, righe tenute e scartate.
3. L'orchestratore richiama il subagente interessato (o lo rilancia) indicando il percorso del file. L'analisi resta del subagente, che scrive il suo `keyword_*.md`.
4. Se nemmeno l'orchestratore ha accesso, la lacuna si dichiara e la ricerca prosegue.

---

## Come si leggono i numeri

| Campo | Significato | Errore da evitare |
|---|---|---|
| `search_volume` / `volume` | Stima mensile | `0` = sotto la soglia di rilevazione, **non** "nessuno lo cerca" |
| `monthly_searches` | Serie storica | Riporta minimo, massimo e picchi: con volumi bassi un solo mese sposta la media |
| `search_intent` | Informational / Navigational / Commercial / Transactional | Le etichette sono automatiche e a volte dubbie: controlla quelle che guidano una decisione. `null` = non classificato: non dedurlo in silenzio; se lo assegni tu, marcalo `classificazione del modello` |
| `cpc` | Costo per clic stimato, **USD** in `keyword_overview`, `match_keywords` e `domain_keywords` | In `keyword_suggestions` il campo in USD è `cpcDollars`, mentre `cpc` ha un valore diverso: non mescolarli. `0` = dato assente, non clic gratuito |
| `competition` / `pd` | Concorrenza a pagamento, 0-1 e 0-100 | Non è la concorrenza organica |
| `sd` / `seo_difficulty` | Difficoltà organica, 0-100 | Non riguarda gli annunci |

**Intento → fase.** Serve ad allineare le keyword alla messaging matrix; è una classificazione, non un dato: Informational → Problem/Solution-aware · Commercial → Solution/Product-aware · Transactional → Most-aware · Navigational → domanda di marca.

## Costi e limiti

- Prima di una raccolta ampia controlla `user_limits` e stima il numero di chiamate. Priorità: termini di partenza → competitor a minaccia alta → coda lunga.
- **Chiedi conferma prima** di consumare crediti mensili: `serp_analysis` con `refresh: true` (2 crediti), `keyword_metrics` con `search_difficulty`.
- **Le risposte sono lunghe.** `limit` è approssimativo (con `limit: 5` arrivano decine di righe) e `domain_overview` porta sempre storico e keyword: usalo una volta per dominio, scrivi subito i dati utili nel file e taglia a valle.
- **Sola lettura.** Non usare gli strumenti che creano, modificano o cancellano dati nell'account (progetti, liste, brand, articoli, scansioni) senza richiesta esplicita.

---

## Formato dei file

Ogni file si apre con: data, paese, lingua, `locId`, numero di chiamate, righe raccolte/tenute, limiti incontrati. Poi:

```markdown
| Keyword | Volume/mese | Intento | CPC (USD) | Concorrenza paid | Difficoltà SEO | Gruppo | Origine del termine | Strumento |
```

Chiudi con `## Lacune` e con `## Cosa cambia per la strategia`: 3-5 righe, ognuna con la sua prova.

## Regole ferree
- Ogni numero viene da una chiamata eseguita: strumento, paese e data. Mai volumi a memoria.
- Volume alto ≠ dolore forte. Il volume **non modifica** i punteggi frequenza × frustrazione di `48`, che restano ancorati ai verbatim.
- Una keyword non è un verbatim: non si cita fra le voci dei clienti.
- Volumi e traffico si presentano sempre come **stime**.

## Definition of done
- [ ] `locId` e lingua dichiarati e passati in ogni chiamata
- [ ] Volume, intento, CPC, concorrenza e difficoltà per ogni keyword tenuta, o lacuna dichiarata
- [ ] Rumore scartato e conteggiato
- [ ] Keyword dei competitor separate fra brand e non-brand, omonimi esclusi
- [ ] Dati a pagamento confrontati con `62`
- [ ] Domanda manifesta riassunta per intento, con i non classificati a parte
- [ ] Competitor organici ricavati dai risultati di ricerca, con sito verificato
- [ ] Traffico dei competitor in tabella, etichettato come stima
- [ ] Ogni gruppo collegato al VOC o marcato `ipotesi da validare`

## Handoff
→ **SA2** Fase 3 (dimensione della domanda, stagionalità, benchmark CPC) · **SA1** Fasi 2-3 (schede e blocco Google)
→ **`48`**: facilità di accesso e crescita/TAM · **`33`**: Alternative, Categoria, Key Segment, Trigger point (canale di intercettazione)
