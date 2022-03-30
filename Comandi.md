Benvenuti nella pagina dei Comandi della Wiki. Questa e' una sezione dedicata a tutti i comandi del plugin. Qui troverete ogni informazione relativa al loro funzionamento e agli argomenti richiesti. Tenete a mente che esiste anche un comando [help](#help) in gioco. Sotto ogni comando troverete il suo permesso associato.

| Comandi |
| -------- |
| [ctag](#ctag) |
| [cuntag](#cuntag) |
| [lightfight](#lightfight) |
| [help](#help) |
| [reload](#reload) |
| [set](#set) |
| [toggle](#toggle) |
 
## ctag
#### Permesso: **lightfight.tag**
#### Alternativi: **[ctag, ltag, lftag, ftag, ct]**
#### Sintassi: **/ctag <player>**

Il ```/ctag``` mostra quanto tempo e' rimasto prima di uscire dalla Combat Mode. E' possibile controllare il tempo di un player usando ```/ctag <player-name>``` o ottenere il proprio senza specificare argomenti Tuttavia, tenete a mente che bisogna inserire il comando nella lista dei [comandi in whitelist](https://github.com/Fulminazzo/LightFight-IT/wiki/Configurazione#whitelisted-commands) per poterlo utilizzare.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/ctag.png" alt="CTag Preview">
</p>

## cuntag
#### Permesso: **lightfight.untag**
#### Alternativi: **[cuntag, luntag, lfuntag, funtag, cu]**
#### Sintassi: **/cuntag <player>**

Permette di rimuovere manualmente un giocatore dal combat tag.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/cuntag.png" alt="CUntag Preview">
</p>

## lightfight
#### Permesso: **lightfight.lightfight**
#### Alternativi: **[lightfight, lf, lfight, lightf]**
#### Sintassi: **/lightfight <subcommand> <arguments>**

Il comando lightfight e' il comando principale del plugin. Esso ammette altri sottocomandi che sono descritti qui sotto. Ricordatevi che per ognuno di questi e' necessario un permesso per poterlo eseguire.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/lightfight.png" alt="LightFight Preview">
</p>
 
### help
#### Permesso: **lightfight.help**
#### Alternativi: **[help, ?]**
#### Sintassi: **/lightfight help <subcommand>**

Mostra una lista di tutti i comandi disponibili con le loro descrizioni associate. Se un argomento e' specificato, otterrete aiuto per quel comando specificato.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/help.png" alt="Help Preview">
</p>

### reload
#### Permesso: **lightfight.reload**
#### Alternativi: **[reload, rl]**
#### Sintassi: **/lightfight reload**

Ricarica manualmente i file di configurazione del plugin. Ricordatevi che il reload del plugin e' automatico di default e puo' essere disabilitato usando l'opzione [auto-update](https://github.com/Fulminazzo/LightFight-IT/wiki/Configurazione#auto-update) del config.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/reload.png" alt="Reload Preview">
</p>

### set
#### Permesso: **lightfight.set**
#### Alternativi: **[set]**
#### Sintassi: **/lightfight set <entry> <value>**

```set``` e' un comando speciale che permette di aggiornare automaticamente e modificare le voci nel file [config.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Configurazione) file. Il plugin vi aiutera' suggerendo tutti i valori possibili per la chiave specificata. Se la voce e' in una lista, per esempio [ignored-worlds](https://github.com/Fulminazzo/LightFight-IT/wiki/Configurazione#ignored-worlds), e' possibile aggiungere e valori usando il comando ```/lightfight set ignored.worlds **<world-name>**```. Esso aggiungera' o rimuovera' automaticamente a seconda se sono gia' rimossi o aggiunti.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/set.png" alt="Set Preview">
</p>


### toggle
#### Permesso: **lightfight.toggle**
#### Alternativi: **[toggle]**
#### Sintassi: **/lightfight toggle <mode> <player>**

Il sottocomando ```toggle```permette di abilitare o disabilitare una modalita' per un obiettivo specifico. Le modalita' disponibili sono "pvp", "pve" and "timer" che rispettivamente abilitano/disabilitano il PvP, il PvE e il messaggio del Timer. Controllate il [config.yml](https://github.com/Fulminazzo/LightFight-IT/wiki/Configurazione) per cambiare le preferenze riguardo alle modalita' PvP e PvE.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight-IT/blob/main/images/toggle.png" alt="Toggle Preview">
</p>