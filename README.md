[![MPICH PR 8037](https://img.shields.io/badge/MPICH-PR%208037-blue?logo=github)](https://github.com/pmodels/mpich/pull/8037)
[![SC25 Paper](https://img.shields.io/badge/SC25-ACM%20Paper-822433)](https://dl.acm.org/doi/10.1145/3712285.3759835)
# Implementation of the BINE Tree algorithms in MPICH  

BINE (Binomial Negabinary) è una famiglia di algoritmi presentata nell'articolo [BINE Trees: Enhancing Collective Operations by Optimizing Communication Locality](https://dl.acm.org/doi/10.1145/3712285.3759835), a cura di Daniele De Sensi, Saverio Pasqualoni, Lorenzo Piarulli, Seydou Ba, Matteo Turisini, Jens Domke e Torsten Hoefler, in occasione della conferenza SC25. Gli algoritmi BINE mirano a ottimizzare la località di rete, riducendo di circa il 33% la distanza teorica di comunicazione tra i rank. Ciò consente di ridurre notevolmente il traffico di rete globale, offrendo incrementi prestazionali significativi su topologie quali _Dragonfly_, _Dragonfly+_ (utilizzata nel supercomputer **Leonardo** del **CINECA**), _tapered fat tree_, e altre ancora.

La relazione di questo lavoro si concentra sull'implementazione, l'integrazione e iltesting degli algoritmi BINE, nella libreria [MPICH](https://github.com/pmodels/mpich.git).


I benchmark sono stati misurati utilizzando il framework [PICO](https://github.com/HLC-Lab/pico.git) sul supercomputer Leonardo del [CINECA](https://www.hpc.cineca.it/).

> 🔗 Le modifiche apportate in MPICH sono visualizzabili nella PR [8037](https://github.com/pmodels/mpich/pull/8037).
