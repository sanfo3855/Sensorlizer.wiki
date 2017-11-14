# Relazione
Studente: Matteo Sanfelici
Matricola: 722729

## Scopo
Sensorlizer è un app che permette di visualizzare con grafici dati relativi ai sensori android.

## Funzionalità Previste
Sensorlizer offre 4 schermate principali gestite tramite un menù drawer laterale:
1. Visualizzazione dati in tempo reale dei principali sensori presenti sul telefono. (Sensors)
2. Attivazione di logging in background (con una frequenza settabile) dei dati relativi ai sensori. (Settings)  
3. Visualizzazione dei dati loggati in background e condivisione. (Logged Data)
4. Import di dati ricevuti tramite condivisione e visualizzazione degli stessi. (Imported Data)  
E' possibile muoversi liberamente tra le schermate e minimizzare/massimizzare un elemento con a fianco un freccia cliccandoci sopra.
Inoltre nella schermata prinicipale sono presenti delle checkbox per selezionare quale sensore loggare in background e quale no.

## Caratteristiche
All'avvio dell'app ci si troverà nella schermata Sensors

### Sensors
<img align="left" src="https://github.com/sanfo3855/Sensorlizer/blob/master/Wiki-Images/Screenshot_20171109-113149.png" width=25% height=25%/>
Schermata di visualizazzione in tempo reale dei dati relativi ai sensori, raggruppati in Motion, Enviromental e Position Sensors. 
Per ogni sensore saranno visualizzati tutti i valori (per alcuni relativi ai 3 assi per altri un valore unico) e verranno mostrati questi dati su di un grafico in tempo reale. Inoltre sarà posibile selezionare quale valori vogliamo salvare durante la fase di background logging.
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

### Menù (Drawer laterale)
<img align="left" src="https://github.com/sanfo3855/Sensorlizer/blob/master/Wiki-Images/Screenshot_20171109-150331.png" width=25% height=25%/>
Per accedere alle varie schermate è presente un menù (drawer laterale) con 4 voci:  
 -Sensors  
 -Logged Data  
 -Imported Data  
 -Settings  
Si può accedere a Setting anche dal 3-dot menù nell'angolo a sinistra
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>


### Logged Data
<img align="left" src="https://github.com/sanfo3855/Sensorlizer/blob/master/Wiki-Images/Screenshot_20171109-113157.png" width=25% height=25%/>
Schermata di visualizzazione dei dati registrati in background visualizzati tramite grafico per ogni sensore.  
In basso a destra è presente un tasto per condividere i dati loggati dall'app tramite le principali app di file sharing
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>


### Imported Data
<img align="left" src="https://github.com/sanfo3855/Sensorlizer/blob/master/Wiki-Images/Screenshot_20171109-113214.png" width=25% height=25%/>
Schermata per scegliere e visualizzare dati ricevuti tramite condivisione e importati nell'app, selezionabili dal menù a tendina in ordine di data di importazione.  
In basso a destra è presente un tasto per importare un nuovo file tramite le principali app di file browsing e cloud.
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

### Settings
<img align="left" src="https://github.com/sanfo3855/Sensorlizer/blob/master/Wiki-Images/Screenshot_20171109-113225.png" width=25% height=25%/>
Schermata per abilitare o disabilitare il log in background dei dati dei sensori, cambiare la frequenza di logging e resettare i dati salvati fino ad ora
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

## Scelte progettuali
E' stato applicato MVC sviluppando il controller in Java (nonostate il recente supportp per Kotlin) e la View in XML. Come Model sono state sfruttate le api di Android relativi a SensorManager e Sensori. Oltre alle activity visualizzabili dall'app è presente una foreground activity che si occupa di loggare i sensori (solo Java); per ottimizzare il consumo della batteria durante il logging si è pensato di utilizzare l'AlarmManager e settare un wakeup dell'activity alla frequenza desiderata.

## Considerazioni
Un'app che potrebbe rivelarsi utile nello sviluppo di altre app per tener sotto controllo i sensori del dispositivo, oppure per testare la corretta calibratura di ogni sensore. Molto utile share/import di file per eventuale assistenza a distanza su ogni smartphone che supporti l'app.

## Requisiti
Non sono necessari particolari requisiti per utilizzare le funzionalità base dell'app. Ovviamente per condividere i data loggati in background serve almeno un'app che riesca a inviare file e per importare un'app che riesca a gestire il salvataggio di file (sia in locale che in cloud, come google drive, dropobox e simili).  
Si offre supporto solo ai più recenti dispositivi aggiornati ad Android API25 (Nougat 7.0).

