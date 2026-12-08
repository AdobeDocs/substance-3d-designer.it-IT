---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

Questo file è la fonte condivisa di indicazioni sul repository per gli agenti di intelligenza artificiale e gli assistenti di codice.

## Documentazione di Substance 3D Designer

Questo repository contiene la documentazione per Substance 3D Designer, scritta in Markdown e pubblicata su [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en). Nessun passaggio di compilazione dell&#39;applicazione. Le piccole utility di authoring Python e i relativi unit test sono inclusi insieme al contenuto.

## Struttura del repository

* `help/`: pagine di documentazione, include riutilizzabili e supporti.
* `help/guide/TOC.md`: il sommario. Le voci di pagina utilizzano collegamenti relativi alla cartella principale del repository (`/help/...`); le voci di raggruppamento possono essere etichette semplici con ancoraggi di sezione. `TOC.md` contiene anche i metadati dell&#39;albero della pagina (`user-guide-title`, `breadcrumb-title`, `nudge`).
* `help/assets/`: risorse condivise, inclusi icone e modelli, e immagini legacy. Inserimento di nuovi file multimediali specifici della pagina nella cartella `.resources` della pagina utente, non qui. Conservazione delle risorse condivise e dei relativi riferimenti.
* `help/learning-tutorials/essentials/glossary/glossary.md`: il glossario è organizzato in ordine alfabetico con ancoraggi di intestazione delle lettere come `#a` e `#m`.
* `help/_includes/snippets.md`: snippet riutilizzabili, incluse le righe del catalogo di esempio a cui si fa riferimento con `{{sample-<slug>}}`.
* `metadata.md` - argomento principale a livello di repository (ID cloud/soluzione/prodotto, `git-repo` e così via) ereditato da ogni `TOC.md`. Modificate questa impostazione solo per le modifiche dei metadati a livello di repository; i metadati specifici della pagina appartengono all’ambito della pagina.
* `redirects.csv`, `linkcheckexclude.json`, `markdownlint_custom.json`, `pipeline.opts` — configurazione della pipeline di pubblicazione (reindirizzamenti, eccezioni di controllo dei collegamenti, sostituzioni delle regole lint, opzioni pipeline).
* `.agents/skills/`: abilità di authoring locale del repository per Experience League Markdown e pagine di riferimento ai nodi.
* `scripts/generate-sample.py` — L&#39;utilità Python che aggiunge o sostituisce uno snippet di esempio, inserisce il relativo riferimento al catalogo e copia il download e l&#39;illustrazione nella cartella delle risorse del catalogo.
* `tests/test_generate_sample.py` - unit test per il generatore di campioni.
* `fix-image-names.py`: utilità singola che rinomina `help/assets` immagini con suffissi tra parentesi (ad esempio `foo(1).png` → `foo_1.png`) e riscrive ogni riferimento di Markdown in modo che corrisponda. Non fa parte di alcun flusso di lavoro regolare; esegui manualmente solo quando tali nomi file vengono nuovamente visualizzati.

## Convenzione cartella/sommario

Seguire il layout di cartella della sezione esistente anziché derivare i percorsi dalle etichette del sommario. Alcune directory esistenti utilizzano nomi abbreviati o cronologici e alcune pagine si trovano direttamente all’interno di una cartella di sezione.

* Le nuove pagine autonome utilizzano normalmente `<page-name>/<page-name>.md`, con nomi contenenti maiuscole e minuscole.
* Per le pagine di riferimento ai nodi viene utilizzata la convenzione di cartelle per nodo più rigorosa descritta di seguito.
* I file multimediali specifici della pagina (immagini, GIF, video) si trovano accanto al file Markdown in `<md-file-name>.resources/`.

Quando si aggiunge o si sposta una pagina navigabile, aggiornare `help/guide/TOC.md` e i collegamenti interni interessati. Le include riutilizzabili non sono pagine di navigazione. Controllare `redirects.csv` quando si modifica il percorso di una pagina pubblicata esistente.

## Pagine di riferimento dei nodi

Gli alberi della libreria di nodi (ad esempio `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`) sono un tipo di pagina distinto con layout coerente: una tabella di HTML icon/description, seguita da `## Inputs` / `## Outputs` / `## Parameters` tabelle ancorate (`#inputs`/`#outputs`/`#parameters`) e una raccolta `## Examples`. Utilizzano il **minimo** argomento (solo `title` + `description`), non il normale blocco di pagina contenuto sottostante, modellato su `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`. I file multimediali incorporati (icona, immagini/GIF di esempio) si trovano in una cartella di pari livello `<node-name>.resources/` accanto alla pagina, a cui viene fatto riferimento in modo relativo. Utilizza l’abilità `generate-node-documentation` (se presente) per il modello di authoring completo.

## Frontespizio pagina

Mantiene invariata la parte anteriore delle pagine esistenti a meno che l&#39;attività non richieda una modifica dei metadati. Le pagine più recenti possono utilizzare solo `title` e `description`; molte pagine di contenuto normale conservano questo blocco legacy:

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

Mantieni `description` preciso e conciso: viene utilizzato per frammenti di ricerca SEO/Search.

## Regole di authoring del contenuto

* L&#39;inglese è la fonte della verità; tutte le altre lingue sono tradotte da esso.
* Tutti i collegamenti ad altre pagine della documentazione devono essere collegamenti **relativi**; tutti i collegamenti a risorse esterne devono essere collegamenti **assoluti**.
* Il contenuto è scritto in Markdown aromatizzato con GitHub con estensioni/gotcha personalizzate di Experience League, documentate [qui](https://experienceleague.adobe.com/en/docs/contributor/contributor-guide/writing-essentials/markdown). Leggere `.agents/skills/write-experience-league-markdown/SKILL.md` prima di modificare le pagine in `help/`; leggere anche `.agents/skills/generate-node-documentation/SKILL.md` per le modifiche relative ai riferimenti ai nodi.
* Ogni modifica inviata viene sottoposta a controlli lint automatici e convalida dei collegamenti in CI (vedere di seguito). Controllare `markdownlint_custom.json` e `linkcheckexclude.json` prima di presumere che si applichi una regola o che un collegamento debba essere corretto.

## Convalida/CI

* `.github/workflows/validate-articles.yml` viene eseguito sui PR che hanno come destinazione `main`, invia a `main`, invio manuale e commenti PR contenenti `retest`, chiamando il flusso di lavoro condiviso `Adobe-Enterprise-Docs/workflows` riutilizzabile per collegare Markdown e convalidare i collegamenti. Non esiste uno script locale equivalente per la convalida della pubblicazione in questo repository. IC è la fonte di verità per tali controlli.
* Per le modifiche al generatore di campioni, eseguire `python3 -m unittest discover -s tests -p 'test_generate_sample.py'` dalla radice del repository. Il generatore e i relativi test richiedono PyYAML (`import yaml`). Nessun manifesto di dipendenza. Questi test sono separati dal flusso di lavoro di convalida degli articoli.
* `.github/workflows/mirror.yml` esegue il mirroring di `main` nel repository pubblico al push. Si tratta di un&#39;infrastruttura, non di un elemento che deve essere modificato dal contenuto.
* `markdownlint_custom.json` estende il set di regole `markdownlint.json` condiviso e disabilita diverse regole (MD005, MD007, MD018, MD032, MD033, MD034, MD037, MD040) che sono in conflitto con le estensioni Markdown personalizzate di Experience League (ad esempio HTML in linea, enfasi non standard). Non &quot;correggere&quot; il contenuto in base a queste regole disabilitate.
* `linkcheckexclude.json` whitelist i pattern di collegamento (attualmente `example.com`/`example-end.com`) che il controllo collegamenti dovrebbe ignorare.

## Convenzioni di lavoro

* Documentazione pesante per le note sulla versione: le note sulla versione sono disponibili in `help/release-notes/`, una cartella per versione (ad esempio `version-16-0`), più `all-changes` e `old-versions` pagine di aggregazione. Quando aggiungi una nuova versione, segui la cartella delle versioni esistente come modello.
* Per aggiungere un esempio con l&#39;utilità, eseguire `python3 scripts/generate-sample.py <sample.yml>`. Lo YAML richiede campi stringa non vuoti `Title`, `File` (`.sbs` o `.zip`), `Description`, `Illustration` (`.png`, `.jpg` o `.jpeg`) e `Minimum version` (`<int>.<int>.<int>`). I percorsi delle risorse vengono risolti in relazione al file YAML. L’utility richiede conferma prima di sostituire gli esempi o le risorse esistenti.
* Mantieni sincronizzate le definizioni di esempio in `help/_includes/snippets.md`, i riferimenti in `help/learning-tutorials/all-samples/all-samples.md` e le risorse nella directory `all-samples.resources/`. Mantieni il marcatore di inserimento `<!-- sample-item -->`.
