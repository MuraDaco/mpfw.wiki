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
    $ main/mpfw_code_main_tst_20230810main/wsp/cmake/build_as_lib/mac/rls/main/mpfw_code_main_tst_20230810main/wsp/cmake/project/subdir/v_01/tst_20230810main.out 3 Master r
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

#### nxp (om13092 board - rev. D) platform

##### hardware configuration
Di seguito vengono riportati i collegamenti tra la board e i moduli hardware esterni.
In questa applicazione è usato un solo modulo hardware quello relativo alla comunicazione rs485
- nxp board om13092 - board rev. D
	- J10
		- pin  8 - red   - 3,3 Volts
		- pin 12 - red   - 3,3 Volts
		- pin 16 - black - GND
		- pin 18 - black - GND
	- J9
		- pin  2 - white - i2c module pin SCL
		- pin  4 - brown - i2c module pin SDA
		- pin  6 - white - rs485 module pin DE -> tx enable
		- pin  8 - brown - rs485 module pin RE -> rx enable
	- J13
		- pin 13 - violet - usart TX -> rs485 module pin DI
		- pin 15 - yellow - usart RX -> rs485 module pin RO
	- i2c board
		- pin VCC - red
		- pin SDA - brown
		- pin SCL - white
		- pin GND - black
	- rs485 board
		- pin DI  - violet
		- pin DE  - brown
		- pin RE  - white
		- pin RO  - yellow
		- pin VCC - red
		- B-      - BLACK
		- A+      - RED
		- pin GND - black
> [!NOTE]
> i colori associati ai pin fanno riferimento alle immagini della board

![board front](images/board_nxp_om13092/front.jpeg)

![board back 01](images/board_nxp_om13092/back_01.jpeg)

![board back 02](images/board_nxp_om13092/back_02.jpg)

![board back 03](images/board_nxp_om13092/back_03.jpg)

![board back 04](images/board_nxp_om13092/back_04.jpg)

![rs485 board front](images/board_nxp_om13092/rs485_module_front.jpeg)


#### stm32f769_disco (stm32f769_disco board - rev. b02) platform

##### hardware configuration
Di seguito vengono riportati i collegamenti tra la board e i moduli hardware esterni.
In questa applicazione è presente un solo modulo hardware quello relativo alla comunicazione rs485
- stm32f769_disco
	- CN11
		- pin  4 - red    - 3,3 Volts
		- pin  6 - black  - GND
	- CN13
		- pin  5 - green  - rs485 module pin DE -> tx enable
		- pin  3 - yellow - rs485 module pin RE -> rx enable
		- pin  2 - blue   - usart6 TX -> rs485 module pin DI
		- pin  1 - gray   - usart6 RX -> rs485 module pin RO
	- rs485 board
		- pin DI  - blue
		- pin DE  - green
		- pin RE  - yellow
		- pin RO  - gray
		- pin VCC - red/white
		- B-      - BLACK
		- A+      - RED
		- pin GND - black/white
> [!NOTE]
> i colori associati ai pin fanno riferimento alle immagini della board

![board front 1](images/board_stm32f769_disco/front_01.jpeg)

![board front 2](images/board_stm32f769_disco/front_02.jpg)

![board back 1](images/board_stm32f769_disco/back.jpg)



<a name="How-to-interact-with-the-application"/>

### How to interact with the application

#### Mac/Linux platform (simulation)
L'applicazione simula un terminale come ad esempio può essere "minicom" (linux/mac) o "hyper terminal" (windows) che riceve e/o invia messaggi sulla seriale; in questo caso il canale di comunicazione seriale è simulato attraverso una memoria condivisa tra processi. Per avere più dispositivi sul canale bisogna avviare l'applicazione su più console di terminale (al momento il massimo numero di dispositivi "virtuali" sul canale di comunicazione ammessi è di 4)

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
    - screenshots
        - **[Screenshots](tst_20230810apps-screenshots)**



#### nxp platform
[to do]

#### stm32f769_disco platform
[to do]



## Source code description

### Elements list
In questa sezione viene riportata la lista degli elementi (funzioni, classi e loro istanze) usati nell'applicazione

### Elements management
In questa sezione si spiega come gli elementi di cui al punto precedente sono gestiti per ottenere le funzionalità dell'applicazione

