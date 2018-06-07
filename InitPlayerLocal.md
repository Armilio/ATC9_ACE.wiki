# InitPlayerLocal
Il primo passo che è stato fatto per la modifica del sistema è stato l'inserimento dell' initPlayerLocal. La necessità derivava dal fatto che bisognava assolutamente definire la classe del giocatore prima dell'inserimento dello stesso nel database dei ticket. Precedentemente le classi venivano definite nell'init_client.sqf uno script lanciato dall'init.sqf che viene lanciato decisamente più tardi dello script dei Ticket. Al contrario l'initPlayerLocal secondo la [wiki della bis](https://community.bistudio.com/wiki/Initialization_Order) viene lanciato prima per cui utile ai nostri scopi. 

Per definire queste classi ho deciso di utilizzare uno script che avevo messo a punto quando lavoravo su delle funzioni per equipaggiare IA. Questo script discerne le classi in base al personaggio posizionato via editor ma non in base al classname ma al nome mostrato nella lista degli assets. Questo mi permette di prevaricare il side o varianti risparmiandomi di dover raccogliere il triplo o più di dati.

**Lo script**

Si parte con una semplice raccolta di dati:

`_nomeclasse = typeOf player;`
questo comando raccoglie il classname dell'omino posizionato dall'editor.

 `_class = [configfile >> "CfgVehicles" >> _nomeclasse >> "displayName"] call BIS_fnc_getCfgData;`

questa stringa richiama una funzione che recupera il nome mostrato nell'editor dal config dell'omino.

Se per esempio abbiamo un omino che ha come classname "B_Soldier_F", applicando questo processo ci restituirà "Fuciliere".
>  **ATTENZIONE:** i nomi nell'editor sono localizzati cioè tradotti nella lingua del giocatore, quindi questo processo singolo non servirà a nulla su giocatori che giocano Arma non in italiano. Quelli con la lingua inglese avranno "Rifleman" e così via.


Per ovviare a questo problema sono ricorso alle stringtables all'interno ai PBO di Arma 3 e dei vari DLC ed alla funzione BIS_fnc_localize che serve appositamente a pescare le stringhe tradotte nella lingua impostata nel gioco.
Esaminando un solo case dello switch ed in questo caso specifico quello del fuciliere si avrà questo:

`switch (_class) do
	{
		case ("str_a3_cfgvehicles_b_soldier_f0" call BIS_fnc_localize):
		{
			//Fuciliere (NATO(uomini))
			_class = "Rifleman";
		};
};`

esaminando solo la particolarità di questo processo, cioè:

`"str_a3_cfgvehicles_b_soldier_f0" call BIS_fnc_localize`

si ha che il case assegna la classe Rifleman solo se il displayName del config nella lingua del giocatore combacia con la stringa localizzata alla lingua del giocatore dalle stringtables tramite la funzione BIS_fnc_localize.

> Se volessimo spiegare il processo più rapidamente:
> classname "B_Soldier_F" >> prendo il displayName "Fuciliere" >> confronto con la stessa stringa localizzata e se tutto va a buon fine viene assegnata la classe fuciliere.

Infine si ha il settaggio delle variabili con la distinzione di side:

`_inventory = [[_class,"B"] joinString "",["Common","B"] joinString "",[_class,"R"] joinString "",["Common","R"] joinString ""];`

questo array che conterrà tutti i dati dell'inventario dopo questo processo di preparazione sarà così per il Rifleman blufor:

> ["RiflemanB","CommonB","RiflemanR","CommonR"]

Questi dati sono rispettivamente: la classe, l'inventario comune di fazione, la classe del side opposto e l'inventario comune della fazione opposta.

> La classe del side opposto e l'inventario comune del side opposto sono stati aggiunti per una richiesta che era ancora in dubbio: permettere per esempio ad un giocatore BLU di raccogliere armi ROSSE purchè la classe ed il livello siano equivalenti o inferiori. Da solamente questo script non si evince però attualmente il sistema lo prevede.


***

**Le maggiori difficoltà**

Io ritengo questo sistema molto semplice e snello, l'unica pecca è la difficoltà di reperibilità delle stringhe dalle stringtables. Che tutto sommato non è tanto la difficoltà nel recuperarle ma il tempo richiesto per trovare l'.xml corretto e cercare la corretta stringa tra migliaia e migliaia di altre. E' più un fastidio che altro.
Fortunatamente avete me che ha scoperto un trucchett0 per evitare di aprire le tavole.

Quelli più scaltri e che sono arrivati a leggere fino a qui forse hanno notato la somiglianza tra questi:
* "str_a3_cfgvehicles_b_soldier_f0"
* "B_Soldier_F"

Il classname fa sempre parte della stringa di traduzione. L'unica cosa che potrebbe variare è la parte davanti che ho notato può essere o quella scritta sopra (**str_a3_cfgvehicles_**) oppure una semplice " **str_** ". Tutte hanno uno " **0** " alla fine.

> Un'altro esempio:
> "str_B_spotter_f0" >> "B_Spotter_F0" >> Spotter

Per testare semplicemente si crea la stringa che volete provare e nella console nell'editor, anche senza entrare in partita, basterà richiamare la funzione BIS_fnc_Localize.

Esempio:
`"str_b_helipilot_f0" call BIS_fnc_localize`

Semmai dovrete recarvi nelle stringtables, vi auguro di no, è giusto informarvi che c'è almeno una stringtable per DLC rilasciato più 3 o 4 arrivate con i grossi update tipo bootcamp o robe del genere. Che sono lunghissime e ci mettono una vita a caricare completamente per via che contengono tutte le traduzioni in 8/9 lingue della porzione di gioco a loro dedicata.

E' consigliato investigare un po' la provenienza del config dell'omino interessato all'implementazione: per esempio quando ho aggiunto il "Tiratore scelto" o "Sharpshooter", è stato aggiunto con il DLC marksman per cui sarà presente solo ed esclusivamente nella stringtable di quel DLC.

Questo è tutto.
Dismissed.