---
description: Keyword research con Ubersuggest — volumi, keyword correlate, intento, CPC, concorrenza e keyword dei competitor. Fonte aggiuntiva a VOC e ad spy. Skill 64 (SA1 + SA2). Richiede il connettore Ubersuggest.
argument-hint: [mercato | competitor | incrocio | raccolta] [termini o domini] [paese] [lingua]
---

# /pm-keyword — Domanda di ricerca e keyword dei competitor

Esegui la skill nativa **`directives/skills/64_keyword_research.md`**.

Argomenti: $ARGUMENTS

## Cosa fare
1. Leggi e segui integralmente `directives/skills/64_keyword_research.md`.
2. Verifica connettore e limiti (`auth_status`, `user_limits`). Nei subagenti gli strumenti vanno prima caricati con `ToolSearch`. Se non è disponibile, dichiaralo come lacuna e non bloccare la ricerca.
3. Paese e lingua dal contesto, espliciti in ogni chiamata (Italia: `locId` 2380, `it`).
4. Scegli la modalità; se non è indicata, deducila dagli argomenti (termini → `mercato`, domini → `competitor`):
   - `mercato` (SA2) → `intermediate/keyword_demand.md`
   - `competitor` (SA1): competitor organici, keyword e traffico stimato → `intermediate/keyword_competitor.md`
   - `incrocio` (dopo SA1 e SA2, nessuna nuova raccolta) → `intermediate/keyword_gap.md`
   - `raccolta` (orchestratore, **solo** se un subagente non accede al connettore) → `intermediate/ubersuggest_demand.md` e `intermediate/ubersuggest_competitor.md`, da passare al subagente
5. Sola lettura sull'account Ubersuggest. Chiedi conferma prima di consumare crediti mensili.
6. Volumi, traffico e CPC sono stime: riportali con strumento, paese e data.
