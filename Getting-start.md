In questa sezione si descrivono i passi da compiere per 
- generare il codice oggetto (eseguire il build quindi compilazione e link) di una applicazione e 
- eseguire un applicazione il cui codice oggetto è stato generato al punto precedente

Build di un applicazione
- strumenti per il build di un applicazione
    - toolchain
        - la toolchain è l'insieme di comandi forniti dal produttore della piattaforma necessari per eseguire la compilazione dei file sorgenti ed il loro susseguente link in un unico file oggetto
    - make
        - le applicazioni make sono usate per gestire in modo efficente il build di un operazione, ad esempio perchè perdere tempo a compilare un file sorgente che, insieme ai file include da cui dipende, non è stato modificato? Usando il make questa operazione inutile non viene eseguita velocizzando così i tempi di compilazione; naturalmente il make svolge tante altre utili operazioni
    - cmake
        - il cmake viene usato per semplificare il lavoro di "programmazione" degli script di make; gli script di cmake sono molto più semplici ed intuitivi da programmare rispetto gli script di make
    - script di build (si veda la directory "mpfw_code/scrp" )
        - gli script di build hanno lo scopo di evitare di digitare una serie di comandi, insieme a tutte le loro opzioni, ogni volta che si vuole eseguire il build di un applicazione o di più applicazioni insieme

Applicazione di esempio
- si veda l'applicazione **[tst_20230810](wiki/apps-description/tst_20230810apps)**
- si veda l'applicazione **[tst_20230810](wiki/tst_20230810apps_2)**


- configurazione della toolchain
    - la toolchain 
- build
		- build_chk.sh
		- build_total.sh <main name> <app name> <platform name> <release or debug> <options: -r -rr -v >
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
