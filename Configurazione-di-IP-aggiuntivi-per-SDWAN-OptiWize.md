# Introduzione
Quando si attiva il servizio SDWAN OptiWize, viene assegnato un singolo IP pubblico con subnet /32. Tuttavia, è possibile configurare IP aggiuntivi in base alle esigenze del cliente, come descritto nei seguenti scenari.

# Richiesta di un blocco IP più ampio
Se è necessario un blocco IP più ampio:
- Prima di attivare SDWAN, è possibile richiedere un Elastic IP con subnet /30 o /29 nella sezione Elastic IP.
- L'Elastic IP richiesto deve poi essere associato al contratto SDWAN.

# Configurazione di IP SDWAN sul firewall del cliente
A seconda della configurazione desiderata e delle caratteristiche del firewall, ci sono due scenari principali.

## Scenario 1: Solo IP SDWAN sul firewall (pppoe-client sul firewall)
Se non è necessario che il MikroTik utilizzi l'IP SDWAN e il firewall supporta la creazione di interfacce pppoe-client:

1. Attivazione SDWAN: Assicurarsi che il servizio SDWAN sia attivato con l'IP singolo /32.
1. Configurazione MikroTik:
    - Accedere al MikroTik.
    - Aggiungere l'interfaccia che collega il MikroTik al firewall al bridge denominato sdwan-loopback.

1. Configurazione del firewall:
    - Configurare un'interfaccia pppoe-client sul firewall.
    - Inserire come username e password: `sdwan`.

1. Comportamento del sistema:
    - Quando l'interfaccia pppoe-client viene attivata sul firewall, l'IP pubblico SDWAN verrà disabilitato automaticamente sul MikroTik e assegnato direttamente all'interfaccia PPPoE del firewall.

## Scenario 2: IP SDWAN sia sul MikroTik sia sul firewall
Se è necessario che l'IP SDWAN sia presente su entrambi i dispositivi o il firewall non supporta la creazione di interfacce pppoe-client:

1. Richiesta di un Elastic IP:
    - Richiedere un blocco IP /30 nella sezione Elastic IP e associarlo al contratto SDWAN.
1. Attivazione SDWAN:
    - Configurare il servizio SDWAN utilizzando il blocco /30 assegnato.
1. Configurazione MikroTik:
    - Accedere al MikroTik.
    - Aggiungere l'interfaccia che collega il MikroTik al firewall al bridge denominato sdwan-loopback.
    - Il MikroTik utilizzerà il primo IP del blocco /30 (ad esempio, se il blocco è 192.168.1.0/30, il MikroTik utilizzerà 192.168.1.1).

1. Configurazione del firewall:
    - Configurare il secondo IP del blocco /30 (ad esempio, 192.168.1.2) sull'interfaccia del firewall collegata al MikroTik.
    - Impostare come gateway il primo IP del blocco /30 (ad esempio, 192.168.1.1).

# Note Importanti
- In entrambi gli scenari, è fondamentale configurare correttamente i bridge sul MikroTik e le interfacce sul firewall.
- Il tipo di configurazione da adottare dipende dalle esigenze del cliente e dalle caratteristiche del firewall.
- Se non si è certi della configurazione più adatta, contattare il supporto tecnico per una consulenza personalizzata.