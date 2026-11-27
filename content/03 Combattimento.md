# Risolvere un'azione
*Quando si risolve un’azione, per “attaccante” si intende la persona o oggetto che compie l’azione, per “difensore” chi sta subendo l’azione.*  
*es: una palla di fuoco può avere nessuno o più difensori, se qualcuno beve una pozione verrà considerato “attaccante” anche se non ci sono difensori.*  
*Si può decidere di non opporsi e subire automaticamente l’azione.*
### 🎯 L’attaccante:
- Dichiara che [[04 Azioni e reazioni#Azioni|azione]] vuole compiere.
- Se quell'azione ha un numero limitato di usi ne scala uno. Se è un [[13 Incantesimi|incantesimo]] consuma il mana richiesto.
### 🗡️ Gli altri partecipanti:
- In ordine di [[02 Incontri e riposare|iniziativa]], possono eseguire una [[04 Azioni e reazioni#Reazioni|reazione]].
### 🎲 Risoluzione:
- L’attaccante tira 2d6 e aggiunge la sua [[Precisione]]. Questo è il tiro per colpire.
- I difensori tirano 2d6. Questo è il tiro per difendersi.
	- prima di tirare i dadi per difendersi, possono usare una [[04 Azioni e reazioni#Reazioni|reazione]] per aggiungere la [[06 Scheda personaggio#🛡️ Difese|difesa]] adatta, in questo caso si dice che provano a bloccare/parare/schivare/resistere l'attacco.
*Se una capacità aggiunge dei dadi al tiro, va usata prima di lanciare i dadi. Poi scegli due dadi tra tutti quelli lanciati.*

- **Attacco ≥ difesa**
    - Si calcolano il danno o gli effetti:
        - si tirano i dadi dell'arma, incantesimo o altri effetti che fanno danno 
        - si aggiunge [[Destrezza]], [[Magia]] o [[Vigore]] in base all'attacco
        - si aggiungono eventuali modifiche da capacità, oggetti, etc.
        - si riduce il totale per il valore di [[06 Scheda personaggio#🦺 Armatura|armatura]]
        - si dimezza il totale rimasto per eventuali resistenze
        - se i due dadi per colpire segnano due numeri uguali, o se altri effetti lo specificano, si applica una [[11 Condizioni e lesioni#Lesioni|lesione]] casuale in aggiunta al danno; se i dadi sono due 6 scegli la zona della lesione
        - le [[04 Azioni e reazioni#Reazioni|reazioni]] che hanno “che sta subendo danno” come requisito possono essere usate ora

- **Attacco < difesa**
    - Nessun danno o effetto.

⚔️ Quando si risolve l’azione attacco, l'attaccante può fare un [[04 Azioni e reazioni#⚔️ Attaccare|attacco rapido]] con le sue [[06 Scheda personaggio#🧰 Armi e Oggetti|armi secondarie]].
*Gli attacchi rapidi non aggiungono Vigore al danno e non causano reazioni.*

🏹 Se si attacca con un’arma dalla distanza un nemico [[#Distanze|adiacente]], non si aggiunge la [[Destrezza]] al danno.

🎯 Se con un'arma dalla distanza si tenta di colpire uno spazio, ogni metro di distanza aumenta di 1 il risultato necessario.
*es: lancio un oggetto in uno spazio a 4m -> devo fare 4 o più col tiro per colpire*
*lancio un oggetto a 14m -> devo fare 14 o più col tiro per colpire*

**Se danno e difesa non sono specificati, usa questa tabella:**

| Tipo di attacco               | Danno     | Difesa                       |
| ----------------------------- | --------- | ---------------------------- |
| Fisico a contatto             | Vigore    | Bloccare / Parare / Schivare |
| Fisico a distanza             | Destrezza | Bloccare / Schivare          |
| Magico senza tiro per colpire | Magia     | Volontà                      |
| Magico con tiro per colpire   | Magia     | Bloccare / Schivare          |
| Magico ad area (danno)        | Magia     | Bloccare / Schivare          |
| Magico ad area (mentale)      | Magia     | Volontà                      |
| Non magico ad area            | Destrezza | Bloccare / Schivare          |
# Distanze
- **Adiacente:** nei quadretti/esagoni intorno al tuo.
- **A contatto**: puoi raggiungere il bersaglio con un’arma da mischia o naturale.
- **Vicino**: fino a 10 metri.
- **Lontano**: dai 10 ai 50 metri.
- **Distante**: oltre i 50 metri.
# tipi di danno
- A = Affilato
- C = Contundente
- P = Perforante
- T = Tagliente
- M = Magico, ignora l’[[06 Scheda personaggio#🦺 Armatura|armatura]]
- N = Necrotico, ignora l’[[06 Scheda personaggio#🦺 Armatura|armatura]] e la [[06 Scheda personaggio#🧱 Barriera|barriera]]
- Elementale: acido, elettrico, freddo, ghiaccio, fuoco, terra, sonico

La resistenza ad un tipo di danno dimezza i danni di quel tipo.