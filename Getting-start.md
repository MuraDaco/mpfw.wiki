<a name="introduction"/>

## Introduction
In questa sezione si descrive
- la procedura per generare il codice oggetto (eseguire il build quindi compilazione e link) di una applicazione
- la modalità di esecuzione e di interazione di un applicazione il cui codice oggetto è stato generato al punto precedente


<a name="application-build"/>

## Application Build

### preliminary remark
Di seguito una breve ed elementare descrizione degli strumenti software usati per generare il codice oggetto (chiamato anche **"firmware"**) di un'applicazione embedded partendo dal codice sorgente scritto in C/C++
- toolchain
    - la toolchain è l'insieme di comandi forniti dal progettista della microprocessore usato all'interno della piattaforma necessari per eseguire la compilazione dei file sorgenti ed il loro susseguente link in un unico file oggetto
	- > [!WARNING]
	  > il produttore/progettista del microprocessore ed il produttore della piattaforma non sempre coincidono
- make
    - l'applicazione make è usata per gestire in modo efficente l'operazione di build, ad esempio perchè perdere tempo a compilare un file sorgente che, insieme ai file include da cui dipende, non è stato modificato? Usando il make questa operazione inutile non viene eseguita velocizzando così i tempi di build; naturalmente il comando make svolge tante altre utili operazioni ed ha numerose funzionalità
- **[cmake](https://cmake.org/)**
    - il cmake viene usato per semplificare il lavoro di "programmazione" degli script di make; gli script di cmake sono molto più semplici ed intuitivi da programmare rispetto gli script di make
	- cmake naturalmente usa il comando **make** o equivalenti
- **[script di build](https://github.com/MuraDaco/mpfw_code/tree/main/scrp)**
	- > [!WARNING]
	  > questi script si possono eseguire solo in ambiente unix-like quindi su sistemi operativi linux e OSx; in ambiente windows, attraverso la piattaforma **[msys2](https://www.msys2.org/)**, non funzionano correttamente;
    - gli script di build hanno lo scopo di evitare di digitare una serie di comandi, insieme a tutte le loro opzioni, ogni volta che si vuole eseguire il build di un applicazione o di più applicazioni insieme

### configuration
Gli **[script di build](https://github.com/MuraDaco/mpfw_code/tree/main/scrp)** devono essere configurati; il loro **[file di configurazione](https://github.com/MuraDaco/mpfw_code/blob/main/scrp/build_script_config.txt)** ha la sezione **Platform** in cui per ogni piattaforma viene impostato il path della toolchain; per la piattaforma mac/linux non è necessario impostare il path della toolchain perchè è già di sistema ed il make lo riconosce in automatico
	- configurazione della toolchain directory
    	- la toolchain 

### build-execution
- esecuzione del build
	- **[build_chk.sh](https://github.com/MuraDaco/mpfw_code/blob/main/scrp/build_chk.sh)**
		- questo script 
			- esegue il build di tutte le applicazioni e per tutte le piattaforme ad esse associate
			- non ha bisogno di nessuna opzione, ma deve essere configurato; il **[file di configurazione](https://github.com/MuraDaco/mpfw_code/blob/main/scrp/build_script_config.txt)** contiene la lista delle applicazioni da buildare con tutte le relative opzioni; 
			- chiama lo script **[build_total.sh](https://github.com/MuraDaco/mpfw_code/blob/main/scrp/build_total.sh)** (vedere di seguito)
	- **[build_total.sh](https://github.com/MuraDaco/mpfw_code/blob/main/scrp/build_total.sh)**
		- questo script ha i seguenti
			- parametri
				- **main name**: nome del modulo "main": main_prefix+nome (main_prefix = mpfw_code_main_; nome = tst_20230810main)
				- **app name**: nome del modulo "app": apps_prefix+nome (apps_prefix = mpfw_code_apps_; nome = tst_20230810app)
				- **platform name**: nome della piattaforma per cui eseguire il build
					- piattaforme disponibili
						- mac (adatta anche per sistemi linux)
						- nxp
						- stm
						- stm32f769_disco
				- **release or debug**: rls per release, dbg per debug
			- opzioni
			    - -c: elimina tutti i file oggetto dei file sorgenti in modo da forzare la compilazione di tutti i file (opzione --clean-first del comando make)
				- -r: prima di eseguire il build cancella la directory di build 
				- -rr: non esegue il build ma semplicemente cancella un eventuale directory di build creata precedentemente
				- -v: mostra i comandi di compilazione e di link interamente 
		- esempio
			- build dell'applicazione **[tst_20230810app](https://github.com/MuraDaco/mpfw_code_apps_tst_20230810app)** 
				- con modulo "main" associato: **[tst_20230810main](https://github.com/MuraDaco/mpfw_code_main_tst_20230810main)**
				- con piattaforma **[stm32f769_disco](https://github.com/MuraDaco/mpfw_code_main_tst_20230810main)**
				- con versione release
				- opzione -r 
			- il comando sarà 
			```shell
			$ build_total.sh tst_20230810main tst_20230810app stm32f769_disco rls stm32f769_disco 
			```




<a name="application-execution"/>

## application-execution	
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
