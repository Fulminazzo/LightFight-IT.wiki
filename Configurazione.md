Questa e' la Pagina di Configurazione di LightFight. Qui troverete tutte le informazioni relative alle voci del config.yml del plugin e alle sue feature. E' consigliato leggere con molta attenzione cosi' da capire come settare correttamente i valori per il plugin. In alternativa, ogni chiave e' disposta di commenti per ricordarvi il suo funzionamento e come eventualmente cambiarla.
Potete cambiare ogni opzione in questa pagina usando il comando in gioco [/lightfight set](https://github.com/Fulminazzo/LightFight-IT/wiki/Comandi#set)

| Opzioni |
| ------- |
| [auto-update](#auto-update) |
| [player-ct](#player-ct) |
| [entity-ct](#entity-ct) |
| [entity-whitelist](#entity-whitelist) |
| [pvp-backwards](#pvp-backwards) |
| [pve-backwards](#pve-backwards) |
| [untag-player-on-death](#untag-player-on-death) |
| [auto-respawn](#auto-respawn) |
| [timer](#timer) |
| [kill-on-quit](#kill-on-quit) |
| [kill-on-kick](#kill-on-kick) |
| [grace](#grace) |
| [grace-period](#grace-period) |
| [grace-pvp](#grace-pvp) |
| [grace-pve](#grace-pve) |
| [grace-prevent-pvp](#grace-prevent-pvp) |
| [grace-prevent-pve](#grace-prevent-pve) |
| [grace-deny-on-pvp](#grace-deny-on-pvp) |
| [grace-deny-on-pve](#grace-deny-on-pve) |
| [ignored-worlds](#ignored-worlds) |
| [ignore-fishing-rod](#ignore-fishing-rod) |
| [ignore-creative](#ignore-creative) |
| [block-fly](#block-fly) |
| [enable](#enable) |
| [enable-chat](#chat) |
| [enable-gamemode](#gamemode) |
| [enable-inventory](#inventory) |
| [enable-drop](#drop) |
| [enable-teleport](#teleport) |
| [enable-enderpearls](#enderpearls) |
| [barriers](#barriers) |
| [barrier-type](#barrier-type) |
| [barrier-block](#barrier-block) |
| [barrier-radius](#barrier-radius) |
| [timer-message](#timer-message) |
| [bossbar-color](#bossbar-color) |
| [broadcast-message](#broadcast-message) |
| [glow-enabled](#glow-enabled) |
| [glow-color](#glow-color) |
| [whitelisted-commands](#whitelisted-commands) |
| [potions](#potions) |
| [ignored-projectiles](#ignored-projectiles) |
 
## auto-update
Il plugin aggiornera' automaticamente tutti i suoi file di configurazione periodicamente. Se non gradisci questo comportamento, puoi disattivarlo impostando il valore su  ```false```. Il reload puo' anche essere effettuato manualmente usando il comando [/lightfight reload](https://github.com/Fulminazzo/LightFight-IT/wiki/Comandi#lightfight-reload).

## player-ct
Questo valore abilita o disabilita il combat tag per i giocatori. Se impostato su  ```false```, colpire un player **NON** mettera' gli attaccanti e la vittima in combattimento.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/player-ct.png" alt="Player CT Preview">
</p>

## entity-ct
Cosi' come [player-ct](#player-ct), impostare questo valore su  ```false``` dsabilitera' il combat tag per le entita' (che non sono giocatori).

## entity-whitelist
La [entity-whitelist](#entity-whitelist) e' una lista di entita' di Minecraft che saranno ignorate se il plugin [entity-ct](#entity-ct) e' abilitato. Puoi controllare una lista di tutte le possibili entita' [qui](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html).
Per esempio, se la parola "Skeleton" e' aggiunta, il giocatore colpito dallo scheletro non sara' messo in combattimento..

## pvp-backwards
Il plugin offre l'abilita' di abilitare o disabilitare la modalita' di PvP di un giocatore. Impostando questa opzione su  ```true```, l'utente che ha disabilitato la sua modalita' PvP non sara' in grado di colpire altri giocatori, a meno che non la attivi nuovamente.

## pve-backwards
Questa opzione ha la stessa funzionalita' di [pvp-backwards](#pvp-backwards), ma estesa solo alle entita' generali (non giocatori).

## untag-player-on-death
Impostare il valore di questa chiave su  ```true```  significa che quando tutti coloro che stavano colpendo un giocatore sono scappati o uccisi, il giocatore verra' messo fuori da combattimento e sara' libero di sloggare.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/untag-player-on-death.png" alt="Untag Player on Death Preview">
</p>

## auto-respawn
Autoesplicativo: quando un giocatore muore, sara' automaticamente respawnato.

## timer
Il tempo (in secondi) di quanto il combat tag dovrebbe durare prima che il giocatore sia di nuovo salvo. Colpire ancora un altro player resettera' il timer.

## kill-on-quit
Se un giocatore in combattimento prova a sloggare mentre questa opzione e' impostata su  ```true```, lei/lui sara' uccisa/o e la sua morte sara' contata come un'uccisione da parte di uno degli attaccanti.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/kill-on-quit.png" alt="Kill on Quit Preview">
</p>

## kill-on-kick
Cosi' come [kill-on-quit](#kill-on-quit), ma gestisce la parte dei "kick". Potete abilitare il quit e disabilitare il kick cosi' che l'utente sia killato solo quando lei/lui slogga di sua spontanea volonta'.

## grace
Le seguenti sono tutte le sezioni della grazia. La "Grazia" e' uno stato in cui il giocatore che entra per la prima volta nel server e' salvo da qualsiasi attivita' PvP e PvE (Di seguito maggiori informazioni).

### period
Il tempo (in minuti) della durata della grazia. Questo sara' calcolato a seconda del primo accesso del giocatore nel server e non dalla prima attivazione del plugin.

### pvp
Impostare questo valore su  ```true```  manterra' il giocatore salvo da altri utenti che provano ad attaccarlo.

### pve
Simile a [pvp](#pvp), ma per tutte le altre entita' di Minecraft.

### prevent-pvp
Se [prevent-pvp](#prevent-pvp) e' abilitato, l'utente **NON** sara' in grado di colpire altri utenti finche' non sara' uscito dallo stato di grazia.
**Entra in conflitto con [deny-on-pvp](#deny-on-pvp)**

### prevent-pve
Similmente a [prevent-pvp](#prevent-pvp), abilitare questa opzione impedira' all'utente di attaccare qualsiasi tipo di mob.
**Entra in conflitto con [deny-on-pve](#deny-on-pve)**

### deny-on-pvp
Se l'utente prova ad attaccare un giocatore mentre [deny-on-pvp](#deny-on-pvp) e' attiva, lei/lui perdera' il suo stato di grazia anticipatamente.
**Funziona solo se [prevent-pvp](#prevent-pvp) e' disabilitata!**

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/grace-deny-on-pvp.png" alt="Grace Deny on PvP Preview">
</p>

### deny-on-pve
Simile a [deny-on-pvp](#deny-on-pvp), ma esteso a tutte le entita' di Minecraft.
**Funziona solo se [prevent-pve](#prevent-pve) e' disabilitata!**

## ignored-worlds
Qui e' possibile specificare una lista di tutti i mondi ignorati. Se il giocatore e' colpito o colpisce e lei/lui e' in uno di questi mondi, non sara' messo in combattimento.

## ignore-fishing-rod
Se impostato su  ```false```, quando l'utente prova a tirare verso di lei/lui un'altra entita' (o giocatore), entrambi saranno messi in combattimento.

## ignore-creative
Se questa opzione e' disabilitata, anche i giocatori in Creativa saranno messi in combattimento dopo aver colpito qualcuno

## block-fly
Impostando questa ozpione su  ```true```, se il giocatore attacca o e' attaccato mentre sta volando, perdera' la sua abilita' di volo, e la riotterra' solo una volta uscito dal combattimento. Ovviamente, se il giocatore non aveva il permesso di volare prima, non lo riotterra' dopo.

## enable
La sezione [enable](#enable) contiene una lista di molte opzioni che abilitano o disabilitano alcune parti del gameplay durante lo stato di combattimento.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/enable.png" alt="Enable Preview">
</p>

### chat
Se e' disabilitato, il giocatore in combattimento non sara' in grado di scrivere in chat.

### gamemode
Se e' disabilitato, il giocatore in combattimento non sara' in grado di cambiare Gamemode.

### inventory
Se e' disabilitato, il giocatore in combattimento non sara' in grado di aprire il suo inventario.

### drop
Se e' disabilitato, il giocatore in combattimento non sara' in grado di gettare i suoi oggetti.

### teleport
Se e' disabilitato, il giocatore in combattimento non sara' in grado di teletrasportarsi o essere teletrasportato. Comandi come /spawn, /tp... **NON** funzioneranno.

### enderpearls
Se e' disabilitato, il giocatore in combattimento non sara' in grado di teletrasportarsi usando le EnderPearl.

## barriers
LightFight e' compatibile con WorldGuard e piu' specificatamente con la flag "pvp". Se il giocatore e' in combattimento e questa opzioen e' attiva, lei/lui non sara' in grado di entrare in una zona con pvp impostato su deny.

## barrier-type
Qui e' possibile specificare in che modo si vuole bloccare il giocatore che prova ad entrare in una zona "pvp deny". Ci sono tre opzioni disponibili:
- ```BLOCK```: piazza blocchi nelle mura della zona;
- ```KNOCKBACK```: spinge via il giocatore che prova ad entrare;
- ```NONE```: impedisce l'accesso al giocatore nell'area.

## barrier-block
Se [barrier-type](#barrier-type) e' impostata su  ```BLOCK```, qui e' possibile specificare quale blocco. Si tenga a mente che alcuni blocchi (come RED_STAINED_GLASS) non saranno disponibili in alcune versioni.

## barrier-radius
Se [barrier-type](#barrier-type) e' impostata su  ```BLOCK```, qui e' possibile specificare la dimensione del muro.

## timer-message
speficia come volete mostrare il messaggio del timer in gioco. Ci sono quattro opzioni disponibili:
- ```ACTIONBAR```: mostra una ActionBar sopra l'hotbar del giocatore;
- ```PROGRESS```: mostra il progresso sopra l'hotbar del player (controllare il [messages.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Messaggi) per modificare i caratteri del Progresso);
- ```BOSSBAR```: mostra una BossBar nella parte superiore dello schermo;
- ```NONE```: non mostra nulla.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/timer-message.png" alt="Timer Message Preview">
</p>

## bossbar-color
Seleziona il colore della BossBar [timer-message](#timer-message). E' possibile controllare una lista intera di colori della BossBar [qui](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html).
**Questa opione funzionera' solo se siete in 1.9 o superiori e l'opzione [timer-message](#timer-message) e' impostata su  ```BOSSBAR```.**

## broadcast-message
Similmente a [timer-message](#timer-message), qui e' possibile specificare come si vuole dire al server quando un giocatore entra in modalita' Combattimento. Ci sono quattro voci:
- ```ACTIONBAR```: mostra una ActionBar sopra l'hotbar del giocatore;
- ```BOSSBAR```: mostra una BossBar nella parte superiore dello schermo;
- ```MESSAGE```: mostra un messaggio in chat;
- ```NONE```: non mostra nulla.

## glow-enabled
Se questa opzione e' abilitata, quando il giocatore e' colpito da un altro utente, riceveranno entrambi un effetto luminoso. 
_Questa opzione e' solo supportata in 1.9 e successive._

## glow-color
Specifica il colore dell'effetto luminoso. E' possibile controllare una lista di colori disponibili [qui](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html).
**[glow-color](#glow-color) funzionera' solo se [glow-enabled](#glow-enabled) e' impostato su  ```true```.**

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/glow-color.png" alt="Glow Color Preview">
</p>

## whitelisted-commands
Di default il plugin blocca ogni comando eseguito dall'utente che e' in modalita' combattimento. Tuttavia, qui e' possibile specificare i comandi che dovrebbero essere eseguiti. Tenete a mente che funzionera' anche specificare un alias del comando, dato che il plugin cerca di prendere i comandi dal server con tutti i loro alias.

## potions
Qui e' possibile specificare una lista di tutte le pozioni che dovrebbero esser **disabilitate** quando il giocatore entra in modalita' combattimento. E' possibile visualizzare una lista intera di pozioni [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html).

## ignored-projectiles
Aggiungere un tipo di proiettile a questa lista fara' in modo che questo non potra' mettere un giocatore in combattimento. E' possibile controllare una lista di tutti i proiettili disponibili (e entita') [qui](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html).