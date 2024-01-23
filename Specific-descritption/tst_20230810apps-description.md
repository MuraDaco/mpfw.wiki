<a name="introduction"/>

## Introduction
La presente documentazione descrive l'applicazione **[tst_20230810](tst_20230810apps-description)** associata al modulo **[mpfw_code_apps_tst_20230810apps](https://github.com/MuraDaco/mpfw_code_apps_tst_20230810app)**



## Scopo e Funzionalità
Scopo della presente applicazione è quello di verificare il funzionamento
- dei moduli di protocollo
- simulazione del canale di comunicazione con più dispositivi presenti
- funzione thread



## How to


### How to build the application
Per i dettagli della procedura di build dell'applicazione si veda la sezione **[Getting start / build execution](Getting-start/#build-execution)**

#### Mac/Linux platform (simulation)
- ```bash
    $ build_total.sh tst_20230810main tst_20230810app mac rls
  ```

#### nxp
```bash
    $ build_total.sh tst_20230810main tst_20230810app nxp rls
```

#### stm32f769_disco
```bash
    $ build_total.sh tst_20230810main tst_20230810app stm32f769_disco rls
```


<a name="How-to-run-the-application"/>

### How to run the application

#### Mac/Linux platform (simulation)
Per eseguire l'applicazione creata al punto precedente eseguire il seguente comando

- ```bash
    $ main/mpfw_code_main_tst_20230810main/wsp/cmake/build_as_lib/mac/rls/main/mpfw_code_main_tst_20230810main/wsp/cmake/project/subdir/v_01/		tst_20230810main.out 3 Master r
  ```
	- parameter description
		- "3"
			- address of device
		- "Master"/"Slave"
			- "Master": set device as MASTER
			- "Slave":  set device as SLAVE
		- "r"
			- free/unlink the shared memory
				- è necessario quando non si esegue la procedura di uscita attraverso la combinazione di tasti "ctrl-A" ma premendo ad esempio "ctrl-C"


<a name="How-to-interact-with-the-application"/>

### How to interact with the application

#### Mac/Linux platform (simulation)
L'applicazione simula un terminale come ad esempio può essere "minicom" (linux/mac) o "hyper terminal" (windows) che riceve e/o invia messaggi sulla seriale; in questo caso il canale di comunicazione seriale è simulato attraverso una memoria condivisa tra processi. Per avere più dispositivi sul canale bisogna avviare l'applicazione su più console di terminale (al momento il massimo numero di dispositivi "virtuali" sul canale di comunicazione ammessi è di 4)
##### Inputs
Di seguito la lista di comandi / messaggi che l'applicazione avviata elabora
- commandi di controllo (validi solo per la piattaforma Mac/Linux)
    - exit
        - Ctrl-A premuto per tre volte di seguito
    - comandi di debug
        - Ctrl-B
        - Ctrl-D
        - Ctrl-E
        - Ctrl-F
- messaggi da inviare nel canale di comunicazione per simulare l'invio di un comando ad un dispositivo in ascolto (i messaggi che seguono sono validi per tutte le piattaforme)
    - 01u|this is a test|
##### Outputs




#### nxp platform
to do

#### stm32f769_disco platform
to do



## Source code description

### Elements list
In questa sezione viene riportata la lista degli elementi (funzioni, classi e loro istanze) usati nell'applicazione

### Elements management
In questa sezione si spiega come gli elementi di cui al punto precedente sono gestiti per ottenere le funzionalità dell'applicazione


- application execution
		- mac (simulation)
			- "firmware" binary file 
				- it is a mac/linux app file that can be lunch under shell console
		- nxp platform
			- hardware config
			- software config
				- application to use serial communication
					- for example
						- minicom (on mac/linux)
						- hyperterminal (on windows)
			- firmware binary file
				- how to upload
		- stm32f769_disco platform
			- hardware config
			- software config
				- minicom
			- firmware binary file
				- how to upload
	- step 0: configurazione toolchain directory
	- step 1: build
	- step 2: run the application
		- l'applicazione sarà costituita da codice dipendente e indipendente dalla piattaforma
			- se non si dispone della piattaforma hardware è possibile comunque eseguire il test del codice iondipendente dalla piattaforma eseguendo l'applicazione associata alla piattaforma [mac] (che potrebbe chiamarsi anche [linux]) che altro non è che una simulazione delle piattaforme hardware "reali" che nel caso specifico dell'applicazione tst_20230810, le uniche al momento disponibili, sono
				- stm32f769_disco
				- nxp
		- platform
			- mac (simulation)
				- serial comunication channel simulation
			- stm32f779_disco
				- minicom
					- config serial parameter
						- buad rate: 9600
				- switch on platform
				- plug rs485 cables
			- nxp
				- run serial terminal (i.e. minicom, hyperterminal or other)
					- config serial parameter
						- buad rate: 9600
				- switch on platform
				- plug rs485 cables
		- anche in assenza di hardware eseguendo l'applicazione per la piattaforma [mac] è possibile almeno testare i sorgenti associati ai moduli 
			[app] e [libs/mpfw_fw2] validi per qualunque piattaforma
	- step 3: how to use the application
		- comandi disponibili
			- exit:
			- message sending
