LightFight e' compatibile con [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) e fornisce all'utente una varieta' di placeholder da usare

| Placeholder |
| ------------ |
| [lightfight_timer](#lightfight_timer) |
| [lightfight_timer_raw](#lightfight_timer_raw) |
| [lightfight_timer_seconds](#lightfight_timer_seconds) |
| [lightfight_in_ct](#lightfight_in_ct) |
| [lightfight_hitters](#lightfight_hitters) |
| [lightfight_grace](#lightfight_grace) |
| [lightfight_grace_time](#lightfight_grace_time) |
| [lightfight_grace_time_raw](#lightfight_grace_time_raw) |
| [lightfight_grace_time_seconds](#lightfight_grace_time_seconds) |
| [lightfight_pvp_mode](#lightfight_pvp_mode) |
| [lightfight_pve_mode](#lightfight_pve_mode) |
| [lightfight_timer_mode](#lightfight_timer_mode) |
 
## lightfight_timer
Mostra il tempo attuale del tag di combattimetno del player. Se lei/lui non e' in combattimento, mostrera' un "0". L'output e' in un messaggio formattato (usando i colori specificati nel [messages.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Messaggi) alla sezione **timer**).

## lightfight_timer_raw
Ha lo stesso output di [lightfight_timer](#lightfight_timer), ma rimuove tutti i colori applicati dal [messages.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Messaggi).

## lightfight_timer_seconds
Mostra il tempo del ComabtTag di un utente in secondi.

## lightfight_in_ct
Ritorna il messaggio  ```yes-message```  del [messages.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Messaggi) se il giocatore e' in combattimento, altrimenti mostra  ```no-message```.

## lightfight_hitters
Mostra la quantita' di giocatori che hanno colpito un obiettivo.

## lightfight_grace
Ritorna il messaggio  ```yes-message```  ([messages.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Messaggi)) se il giocatore e' ancora nel tmepo di Grazia, altrimenti  ```no-message```.

## lightfight_grace_time
Mostra il tempo di Grazia rimasto del player. L'output e' in un messaggio formattato (usando i colori specificati nel [messages.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Messaggi) alla sezione **timer**).

## lightfight_grace_time_raw
Mostra lo stesso risultato di [lightfight_grace_time](#lightfight_grace_time) ma rimuovendo qualsiasi colore.

## lightfight_grace_time_seconds
Mostra la quantita' di secondi rimasti prima della fine del periodo di Grazia.

## lightfight_pvp_mode
Ritorna ```enabled```  o ```disabled```  dal file [messages.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Messaggi) se il giocatore ha la sua modalita' PvP attiva o disattiva (controllare il comando [toggle](https://github.com/Fulminazzo/LightFight-IT/wiki/Comandi#toggle)).

## lightfight_pve_mode
Funziona come [lightfight_pvp_mode](#lightfight_pvp_mode) ma per la modalita' PvE.

## lightfight_timer_mode
Funziona come [lightfight_pvp_mode](#lightfight_pvp_mode) e [lightfight_pve_mode](#lightfight_pve_mode) ma per la modalita' Timer.