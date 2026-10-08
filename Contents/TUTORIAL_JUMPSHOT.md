# Tutorial: Generare Grafici delle Prestazioni MPI con MPE e Jumpshot

Questo tutorial ti guiderà passo passo nella generazione dei grafici a blocchi e frecce (timeline) per la tua tesi, partendo da un semplice codice MPI.

> [!NOTE]
> L'intero processo si basa sull'uso di **MPE (MPI Parallel Environment)** per tracciare gli eventi (profiling) e **Jumpshot** per visualizzarli.

## 1. Il Codice Sorgente (Esempio)
Non è necessario modificare il tuo codice MPI! MPE intercetta automaticamente le chiamate di base (come `MPI_Send`, `MPI_Recv`, `MPI_Bcast`, ecc.). 
Per questo tutorial, supponiamo tu abbia un file chiamato `test_mpi.c`:

```c
#include <mpi.h>
#include <stdio.h>

int main(int argc, char** argv) {
    MPI_Init(&argc, &argv);
    
    int rank;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    
    if (rank == 0) {
        int data = 100;
        MPI_Send(&data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
        printf("Processo 0: Inviato %d\n", data);
    } else if (rank == 1) {
        int data;
        MPI_Recv(&data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        printf("Processo 1: Ricevuto %d\n", data);
    }
    
    MPI_Finalize();
    return 0;
}
```

## 2. Compilazione Strumentata
Invece del normale `mpicc`, utilizzeremo il comando fornito da MPE per la compilazione in C (`mpecc`), aggiungendo il flag `-mpilog`. 
Apri il terminale nella cartella in cui si trova il tuo file sorgente e digita:

```bash
mpecc -mpilog -o test_mpi test_mpi.c
```

> [!TIP]
> Se stai usando C++, il comando è `mpeCC` o `mpecxx`. Per Fortran è `mpefc`. Il flag `-mpilog` dice al compilatore di registrare automaticamente tutte le comunicazioni MPI in un file di log.

## 3. Esecuzione e Generazione del Log
Esegui il programma compilato usando il solito `mpirun` (o `mpiexec`). Ti consiglio di usare almeno 2 processi (`-n 2`) per generare uno scambio di messaggi visibile.

```bash
mpirun -n 2 ./test_mpi
```

Se l'esecuzione va a buon fine, noterai che nella stessa cartella è stato creato automaticamente un nuovo file chiamato **`test_mpi.clog2`**. Questo è il file di log grezzo che contiene la storia dell'esecuzione.

## 4. Conversione del Formato
Il formato `.clog2` contiene tutti i dati, ma non è ottimizzato per la lettura grafica. Devi convertirlo nel formato finale `.slog2`:

```bash
clog2TOslog2 test_mpi.clog2
```

A questo punto il terminale lavorerà per qualche istante e otterrai il file **`test_mpi.slog2`**. Questo è il file che andrai effettivamente ad aprire.

## 5. Visualizzazione con Jumpshot
Ora sei pronto per vedere il grafico!

```bash
jumpshot test_mpi.slog2
```

Si aprirà la finestra principale di Jumpshot. 

> [!WARNING]
> Se lanci questi comandi da un server remoto (es. tramite SSH) o da una vecchia versione di WSL senza supporto per la grafica, Jumpshot potrebbe non riuscire ad aprire la sua finestra. 
> In quel caso, scarica semplicemente il file `test_mpi.slog2` (es. tramite rsync/scp) e aprilo usando Jumpshot in locale sul tuo PC.
> *(Nota: sulle versioni recenti di WSL2 in Windows 10/11 con WSLg, l'interfaccia grafica di Jumpshot si aprirà nativamente e in modo fluido direttamente dal terminale, senza bisogno di trasferire file).*

## 6. Consigli per la Tesi (LaTeX)
Una volta aperto Jumpshot, ti apparirà la finestra "TimeLine":
1. Usa gli strumenti in alto per fare **Zoom in** (icona della lente d'ingrandimento) sulle zone in cui vedi uno scambio fitto di messaggi, in modo da rendere chiare le frecce.
2. Controlla la finestra aggiuntiva "Legend" per capire a cosa corrispondono i vari colori (es. rosso e blu indicano spesso operazioni di Send e Recv, verde indica calcolo o tempo utile).
3. Per inserire l'immagine nella tesi, puoi usare l'opzione **File -> Print/Export** di Jumpshot (che permette di salvare in formati vettoriali o PDF eccellenti per LaTeX), oppure puoi fare un semplice e pulito **Screenshot** della finestra sul tuo monitor.

Nel tuo file `.tex`, potrai includerlo semplicemente così:

```latex
\begin{figure}[htbp]
    \centering
    \includegraphics[width=\textwidth]{img/timeline_jumpshot.png}
    \caption{Tracciato dell'esecuzione parallela del processo generato tramite Jumpshot.}
    \label{fig:jumpshot}
\end{figure}
```
