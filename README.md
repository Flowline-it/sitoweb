# flowline.it

Sito pubblico di Flowline: HTML statico generato con [Astro](https://astro.build), testi e struttura dal piano "Ristrutturazione flowline.it" (ottobre 2026).

## Dove sta cosa

| Cosa | File |
| --- | --- |
| Tutti i testi della home, FAQ, dati societari | `src/data/site.js` |
| Colori, font, stili comuni | `src/styles/global.css` |
| Home | `src/pages/index.astro` |
| Form contatti (scrive in Supabase "Lead Flowline", tabella `richieste_sito`) | `src/components/ContactForm.astro` |
| Disegno "da sparso a ordinato" del Metodo | `src/components/LineDiagram.astro` |
| Journal (letto da Supabase alla build) | `src/lib/journal.js`, `src/pages/journal/` |
| Area riservata del Journal (scrivere e pubblicare articoli) | `src/pages/journal/admin.astro` → indirizzo `/journal/admin` |
| Privacy, 404, assistente WhatsApp | `src/pages/` |
| Foto d'archivio e schermata di Outbound | `src/assets/img/` (crediti in `src/data/site.js` → `CREDITS`) |

## Lavorare in locale

```bash
npm install
npm run dev      # anteprima su http://localhost:4321
npm run build    # genera dist/
```

`JOURNAL_INCLUDE_DEMO=1 npm run build` include gli articoli "[DEMO]" per provare il modello di pagina; senza variabile non vengono mai pubblicati.

## Area riservata del Journal

Su `/journal/admin` si accede con email e password dell'account Supabase del Journal. Da lì si scrivono gli articoli a blocchi (paragrafi, titoletti, elenchi, citazioni, immagini, gallerie, tabelle, video, inviti all'azione), si caricano le immagini (bucket `journal-media`), si gestiscono categorie, tag e autori, si compilano i campi SEO, si salva in bozza, si pubblica subito o si programma una data.

La pagina usa la chiave pubblica `anon`: **cosa può fare un utente lo decidono le policy RLS del database**.

Database: progetto Supabase **Lead Flowline** (`adaaubcarnczlmenfwam`), tabelle `journal_*` (dal 17/12/2026; prima stavano nel progetto FLOWLINE JOURNAL). Scrivono nel Journal (articoli, categorie, tag, autori, immagini nel bucket `journal-media`) e leggevano le vecchie richieste del form (`consultations`) solo gli account il cui indirizzo è nella tabella `journal_editors`. Per aggiungere una persona alla redazione: crea l'utente in Supabase (Authentication → Users) e aggiungi la sua email a `journal_editors`. Le iscrizioni libere conviene comunque tenerle disattivate.

Pubblicazione da n8n: funzione `publish-article` dello stesso progetto, con l'intestazione `x-api-key` uguale al secret `JOURNAL_API_KEY`. Copia la copertina nello storage del Journal e crea categorie e tag mancanti.

## Pubblicazione

Ogni push su `main` fa due build (`.github/workflows/deploy.yml`):

- **prova** su GitHub Pages (flowline-it.github.io/sitoweb), sempre in noindex;
- **produzione** per flowline.it, salvata già pronta nel branch `produzione` insieme a `deploy/hostinger/.htaccess` (www verso flowline.it, pagina 404, cache, noindex sui domini di anteprima, redirect delle vecchie pagine; il passaggio a https lo fa Hostinger con "Forza HTTPS"). Il branch si aggiorna solo se la build cambia.

Su Hostinger il sito flowline.it è un sito PHP/HTML collegato al branch `produzione` (hPanel → Siti web → Dashboard → Avanzate → Git, cartella `public_html`, auto-deployment attivo). Non serve FTP né build sul server.

Gli indirizzi delle pagine hanno sempre la barra finale (`/metodo/`): canonical, sitemap e link usano `slash()` di `src/lib/paths.js`. Per aggiungere un redirect da una vecchia pagina: una riga `RewriteRule` nel blocco 2 di `deploy/hostinger/.htaccess`.

Le regole sotto valgono per entrambe le build. Il sito si ricostruisce anche:

- da solo quando cambia il Journal: ogni 15 minuti un controllo confronta gli articoli pubblicati nel database con l'impronta del sito online (`/journal/stato.json`) e ricostruisce solo se c'è una novità (articolo pubblicato, modificato, programmato arrivato alla sua data, archiviato o eliminato). Se il database non risponde, il sito online resta com'è;
- su richiesta, con un `repository_dispatch` di tipo `journal-update` (da un webhook Supabase o da n8n quando si pubblica un articolo):

```bash
curl -X POST https://api.github.com/repos/Flowline-it/sitoweb/dispatches \
  -H "Authorization: Bearer <token con permesso contents:write>" \
  -H "Accept: application/vnd.github+json" \
  -d '{"event_type":"journal-update"}'
```

## Form contatti

"Prenota la consulenza gratuita" chiama la funzione `richiesta_sito_invia` del progetto Supabase **Lead Flowline** (lo stesso di Outbound e Newsletter) con la chiave pubblicabile. La funzione controlla i campi, scarta i bot (campo nascosto `website`) e i doppi invii, e scrive in `richieste_sito`. La chiave pubblica non può leggere la tabella: le richieste si consultano nella FlowLine Suite, area **Richieste**, dopo il login della redazione (`newsletter_editors`).

Fino al 2 novembre 2026 il form scriveva nella tabella `consultations` del progetto FLOWLINE JOURNAL; quelle richieste si importano nella Suite con "Importa CSV".
