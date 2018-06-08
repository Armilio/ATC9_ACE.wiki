# GetInvData

Questa funzione è necessaria per creare l'array di equipaggiamento permesso. Lo script ricava gli attributi delle varie classi dal config AllowedCachesGear. Il funzionamento è abbastanza semplice per cui mi limiterò a spiegare i comandi particolari utilizzati che sono:
* [ConfigProperties](https://community.bistudio.com/wiki/configProperties)
* [BIS_fnc_ConfigPath](https://community.bistudio.com/wiki/BIS_fnc_configPath)

L'input dell'inventario arriva dall'array salvato nella variabile "inventory2" nel giocatore.
Ipotizzando che il nostro giocatore sia il comandante blu l'array sarà di conseguenza:

> ["CommanderB3","CommonB","CommanderR3","CommonR"]

Analizzando la seguente stringa che utilizza **ConfigProperties**

`_subclassesPaths = configProperties [missionconfigfile >> "AllowedCachesGear" >> _x, "true", true];`

crea un array con la directory di ogni attributo della classe selezionata. Ipotizzando per l'appunto il comandante blu l'array creato sarà:

> [description.ext/AllowedCachesGear/CommanderB3/optics,description.ext/AllowedCachesGear/CommanderB3/allowedItems]

In questo caso il comandante blu ha solo due categorie di oggetti permessi in aggiunta alle altre 3 classi. Questo esempio si limiterà alla prima classe siccome il processo è identico per le altre.

> ATTENZIONE: dall'array risultante sopra ho cancellato parte del risultato per chiarezza. In realtà ciò che restituisce è la directory completa che parte dal disco fisso ed arriva fino a li. Per cui davanti c'era la classica: C:\Users etc etc. Sono dati che comunque non ci competono e che lascerei molto volentieri il pc a gestire.

Quell'array risultante che sarà dentro la variable **_subclassesPaths** poi verrà elaborato per ognuno dei suoi componenti dalla funzione ConfigPaths

`_subclasses = [_x,[],true] call BIS_fnc_configPath; `

L'array risultante da questa funzione sarà il seguente:

`_subclasses = ["missionConfigFile","AllowedCachesGear","CommanderB3","allowedItems"]`

che poi provvedo a ripulire dalle cose inutili:

`_subclasses = _subclasses - ["missionConfigFile","AllowedCachesGear",_configClass];`

Il resto si spiega da solo: per ogni attributo della classe viene richiamato l'array ed ogni oggetto dell'array viene spedito all' ATC_allowedGearsForTake.


