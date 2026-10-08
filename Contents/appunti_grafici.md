# Appunti per il Capitolo 4 (Test e Benchmark)

Questo documento raccoglie le linee guida scientifiche (basate sui paper di riferimento per i BINE tree e sulle best practices di Hoefler & Belli) per descrivere in modo rigoroso e inattaccabile i risultati sperimentali nella tesi.

## 1. Strutturazione dei Test di Scaling (Le Leggi)
Per dimostrare l'efficacia dell'algoritmo BINE, i test devono essere valutati secondo due lenti di ingrandimento fondamentali del calcolo parallelo:

### Strong Scaling (Legge di Amdahl)
*   **Come funziona:** Si mantiene fissa la dimensione del messaggio (es. 100MB) e si aumenta progressivamente il numero di nodi/processi (es. 2, 4, 8, 16...).
*   **Perché è importante:** La Legge di Amdahl dice che il miglioramento (*speedup*) ha un limite superiore imposto dalla frazione non parallelizzabile (in questo caso, la latenza di comunicazione inter-nodo).
*   **Cosa scrivere:** "L'algoritmo BINE spinge oltre il limite imposto da Amdahl: minimizzando la distanza topologica (modulo) tra i rank, riduce drasticamente l'overhead di comunicazione sui link globali. Nei grafici di strong scaling, la curva delle performance del BINE si appiattisce molto più tardi rispetto all'albero binomiale classico."

### Weak Scaling (Legge di Gustafson)
*   **Come funziona:** Si aumenta la dimensione del messaggio proporzionalmente all'aumento dei processi (es. 10MB per nodo). Il carico per singolo processo resta costante.
*   **Perché è importante:** È la giustificazione alla base dei moderni supercomputer (*scale-out*). Se il problema cresce assieme alle risorse, l'efficienza dovrebbe rimanere costante (linea piatta sul grafico).
*   **Cosa scrivere:** "La Legge di Gustafson dimostra la vera utilità del paradigma scale-out. All'aumentare dei nodi, l'algoritmo BINE mantiene un'efficienza (weak scaling) molto più vicina alla soglia ideale rispetto al binomiale standard. Questo conferma che il BINE è eccellente per scalare su problemi giganteschi (supercomputer Exascale)."

---

## 2. Rigore Metodologico e Setup Sperimentale
Per garantire la *reproducibility* o perlomeno l'*interpretability* (come richiesto in HPC):

*   **Setup:** Documentare sempre topologia (Dragonfly+), nodi, processi per nodo, compilatore, flag (`-O3`), versione MPI.
*   **Warmup:** Dichiarare che il primo 10-20% delle iterazioni è stato scartato (warmup) per evitare di misurare il rumore iniziale (cache miss, inizializzazione dei link di rete).
*   **Numero variabile di iterazioni:** 
    *   *Descrizione ideale:* "Per bilanciare l'accuratezza statistica con l'allocazione delle risorse sul supercomputer Leonardo, il numero di iterazioni è stato adattato dinamicamente in base alla dimensione del payload. Per messaggi piccoli (alta varianza della rete) sono state eseguite più iterazioni; per messaggi grandi (costo di trasmissione dominante e varianza relativa minore) il numero è stato ridotto, garantendo comunque campioni sufficienti per un'analisi statisticamente rilevante."

---

## 3. Visualizzazione dei Risultati (Statistica e Grafici)
Le performance in HPC sono **non-deterministiche**. Mostrare solo la media o solo lo speedup è considerato un errore.

### Barre di Errore (Intervalli di Confidenza / Dev. Standard)
*   *Descrizione ideale:* "Poiché i tempi di comunicazione su cluster condivisi sono intrinsecamente non-deterministici (a causa della congestione di rete e del routing), gli istogrammi non si limitano a riportare il tempo mediano/medio, ma includono le barre di errore. Queste rappresentano l'Intervallo di Confidenza / Deviazione Standard, dimostrando che i miglioramenti del BINE rispetto alle alternative sono statisticamente significativi e non frutto di fluttuazioni casuali."

### Heatmap
*   *Descrizione ideale:* "Le Heatmap forniscono una visione globale per identificare quale algoritmo ottiene le performance migliori al variare contemporaneo di due fattori critici: il numero di nodi e la dimensione del payload."

### Istogrammi e No Cherry-picking
*   *Descrizione ideale:* "Negli istogrammi sono stati inclusi tutti gli algoritmi disponibili per la singola collettiva, comprese le varianti BINE non importate. Questo approccio garantisce trasparenza (evitando il *cherry-picking* dei soli risultati migliori) e permette di valutare non solo il picco prestazionale, ma anche la stabilità e la prevedibilità delle performance."

### Speedup vs Dati Assoluti
*   Se mostri un grafico di Speedup (ratio), **devi specificare il caso base** (es. "rispetto al binomiale di default su OpenMPI"). Non pubblicare mai solo lo speedup: affianca sempre i dati assoluti (es. latenza in $ms$ o banda in $GB/s$) per far capire l'ordine di grandezza.
*   **Limiti teorici (Upper Bounds):** Dove possibile, inserisci nei grafici una linea tratteggiata per l'upper bound teorico (es. la massima larghezza di banda raggiungibile), per far vedere quanto gli algoritmi ci si avvicinino.

---

## 4. Architettura Interna MPICH (Mappatura Funzioni)
Per comprendere le modifiche a livello di codice, è utile inserire uno schema (ad esempio nel Capitolo 1 o 3) che spieghi l'architettura a livelli di MPICH e la nomenclatura interna.

Le chiamate API standard vengono tradotte in funzioni interne per gestire errori, datatype e memoria in modo robusto. Ecco i prefissi principali da inserire nella tesi:

*   **`MPI_Send` / `MPI_Recv` $\rightarrow$ `MPIC_Send` / `MPIC_Recv`:** Le funzioni con prefisso `MPIC_` (MPI Collective) sono usate internamente agli algoritmi collettivi. Aggiungono parametri extra come `errflag` per tracciare guasti ai nodi durante l'albero di comunicazione e propagarli in sicurezza.
*   **`memcpy` $\rightarrow$ `MPIR_Localcopy`:** Sostituisce la copia standard di memoria. È "consapevole" dei Datatype MPI, fondamentale per copiare dati in modo trasparente anche quando i buffer in memoria non sono contigui (es. datatype derivati).
*   **`malloc` / `free` $\rightarrow$ `MPL_malloc` / `MPL_free`:** MPICH Portability Layer. È il wrapper di astrazione per allocare memoria su qualsiasi piattaforma e per permettere il tracing dei memory leak in fase di debug.
*   **`MPI_Bcast` $\rightarrow$ `MPIR_Bcast` $\rightarrow$ `..._impl`:** Le funzioni `MPIR_` sono il livello "Routine". Un'API come il Broadcast entra in un dispatcher (`MPIR_Bcast`) che profila la richiesta e instrada l'esecuzione verso l'algoritmo specifico (es. Binomiale, BINE) chiamando la relativa funzione `_impl`.


2. Architettura Interna di MPICH (Layer software)
L'architettura di MPICH è strutturata a strati (MPI layer -> CH4/CH3 -> UCX/Netmod).

Livello di Integrazione: Se bine_mpich è integrato a basso livello all'interno delle primitive di MPICH, può usare direttamente chiamate non-bloccanti o hook a livello di device di rete, riducendo le istruzioni CPU.
Astrazione (Over/Overlay/Remap): Se la versione alternativa (bine_over) lavora a un livello di astrazione superiore (ad esempio facendo mapping logico o costruendosi sopra primitive point-to-point "standard" di MPI per la redistribuzione, piuttosto che scendere al layer del device hardware), pagherà inevitabilmente l'overhead dello stack software di MPICH a ogni chiamata interna.