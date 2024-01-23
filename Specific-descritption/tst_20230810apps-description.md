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
Per i dettagli della procedura di build dell'applicazione si veda la sezione **[Getting start / Application build](Getting-start/#application-build)**


<a name="How-to-run-the-application"/>

### How to run the application

#### Mac/Linux platform (simulation)
Per eseguire l'applicazione creata al punto precedente eseguire il seguente comando

- ```bash
    $ main/mpfw_code_main_tst_20230810main/wsp/cmake/build_as_lib/mac/rls/main/mpfw_code_main_tst_20230810main/wsp/cmake/project/subdir/v_01/		tst_20230810main.out 3 Master r
  ```
	- parameter description
		- "3"
			- address of device on comunication channel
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
        - Ctrl-C è un comando del sistema operativo che chiude immediatamente il processo; da usare solo nel caso che il comando Ctrl-A non funzioni 
    - comandi di debug
        - Ctrl-B
        - Ctrl-D
        - Ctrl-E
        - Ctrl-F
- messaggi da inviare nel canale di comunicazione (i messaggi che seguono sono validi per tutte le piattaforme)
    - descrizione del protocollo
        - ci sono due possibili preamboli nel messaggio
            - a lunghezza variabile
              ```
              # a lunghezza variabile
                  [01u|91324|] -> il carattere terminatore del messaggio è "|"
                   ^...^^^^^
                   PRE SDCLT
              ```
            - a lunghezza fissa
              ```
              # lunghezza fissa
                  [01012913245678901] -> packet of 12 byte 
                   ^....^^^^^
                   PRE  SDCLT
              ```
        - PRE: preambolo costituito dai primi 3 o 4 byte
        	- HEADER
        		- address: 0
        			- value: "0" in esadecimale 0x30
        	- CODING (these values are not handled)
        		- address: 1
        			- values:
        				- "1": binary coding
        				- "2": bcd coding
        	- LENGTH: length of the packet
        		- with TERMINATING character (length is variable with max of 100 byte)
        			- address: 2
        				- value: "u"
        			- address: 3
        				- value: any appropriate character
        		- fixed length 
        			- address: 2 to 4
        				- values: length of the packet in bcd coding 
        - S: source
        - D: destination
        - C: command
            - "1": set as Master
            - "2": set as Slave
            - "3": change address, the new address is in "T" postion
        - L: lenght of command data (not handled yet)
        - T: start of command data 
    - examples
        ```
            # send the command "SET MASTER" to device with addr "1"
            [01u|91100|]

            # send the command "SET SLAVE"  to device with addr "3"
            [01u|93200|]

            # send the command "SET ADDRESS" to device with addr "3" changing its address from "3" to "5"
            [01u|93305|]

            #send the packet to device with addr "5"
            [01u|95jshud...hghgsy|]
        
        ```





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
