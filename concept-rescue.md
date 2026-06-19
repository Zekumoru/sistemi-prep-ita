# Concetti — Spiegazioni dalla sessione di studio

## 802.1Q / Trunk / Router-on-a-stick

### 1. Spiegazione
Lo standard IEEE 802.1Q consente il trasporto di traffico appartenente a più VLAN su un unico collegamento fisico (trunk). Ogni frame Ethernet viene contrassegnato con un tag di 4 byte che identifica la VLAN di appartenenza, permettendo ai dispositivi di rete di instradare correttamente il traffico. Le porte access (verso i dispositivi finali) appartengono a una sola VLAN e non aggiungono tag. La configurazione router-on-a-stick utilizza 802.1Q su un'unica interfaccia del router suddivisa in sotto-interfacce, una per ogni VLAN, ciascuna con la propria sottorete.

### 2. Quando citarlo nella prova
Quando si descrive la comunicazione inter-VLAN, i collegamenti tra switch, o le configurazioni router-on-a-stick.

### 3. Frase/paragrafo pronto per la prova
Le porte trunk tra gli switch utilizzano lo standard IEEE 802.1Q per il trasporto del traffico di più VLAN su un unico collegamento fisico. Ogni frame viene contrassegnato con un tag identificativo della VLAN, consentendo agli switch e ai router di gestire correttamente la separazione del traffico.

### 4. Errori da evitare
- Non dire che 802.1Q è solo per router-on-a-stick — si usa per qualsiasi collegamento trunk
- Non confondere la porta access (una sola VLAN, senza tag) con la porta trunk (più VLAN, con tag)
- Ricordare che la native VLAN è la VLAN non taggata sul trunk (di default VLAN 1)

---

## VLAN ↔ Subnet relationship

### 1. Spiegazione
Ogni VLAN viene associata a una propria sottorete IP. La VLAN opera a livello 2 (separazione logica del traffico sullo switch), mentre la sottorete opera a livello 3 (indirizzamento IP). Per consentire la comunicazione tra VLAN diverse è necessario un dispositivo di livello 3 (switch L3 o router). Le ACL vengono applicate sul dispositivo di routing per controllare quale traffico può passare tra le VLAN.

### 2. Quando citarlo nella prova
In qualsiasi scenario con reparti, separazione del traffico o piano di indirizzamento IP.

### 3. Frase/paragrafo pronto per la prova
La rete locale viene segmentata in VLAN distinte per ciascun reparto o servizio. Ad ogni VLAN viene assegnata una sottorete IP dedicata (ad esempio, VLAN 10 — Amministrazione — 192.168.10.0/24, VLAN 20 — Produzione — 192.168.20.0/24). La comunicazione tra le VLAN è gestita da uno switch di livello 3, sul quale vengono configurate ACL per consentire o bloccare il traffico in base alle esigenze di sicurezza.

### 4. Errori da evitare
- Non menzionare mai le VLAN senza specificare anche le sottoreti associate
- Non dire che le VLAN servono solo per l'efficienza — servono anche per la sicurezza (segmentazione)
- Non dimenticare che il routing inter-VLAN richiede un dispositivo di livello 3

---

## Active Directory

### 1. Spiegazione
Active Directory (AD) è un servizio di directory di Microsoft installato su Windows Server. Consente la gestione centralizzata di utenti, gruppi, computer e risorse di rete all'interno di un dominio, tramite un Domain Controller. Fornisce il Single Sign-On (SSO) e le Group Policy (GPO) per applicare regole uniformi su tutti i dispositivi del dominio. Protocolli utilizzati: LDAP per le interrogazioni e la gestione della directory, Kerberos per l'autenticazione sicura e il SSO, DNS per la localizzazione dei Domain Controller (senza DNS, AD non funziona).

### 2. Quando citarlo nella prova
In qualsiasi scenario aziendale con più utenti/reparti o necessità di gestione centralizzata e autenticazione. Presente in quasi tutti gli scenari d'esame.

### 3. Frase/paragrafo pronto per la prova
Per la gestione centralizzata degli utenti e delle risorse di rete si adotta Windows Server con il servizio Active Directory. Tramite il protocollo LDAP si gestiscono utenti, gruppi e unità organizzative, mentre il protocollo Kerberos garantisce l'autenticazione sicura e il Single Sign-On. Le Group Policy (GPO) consentono di applicare criteri di sicurezza uniformi su tutti i dispositivi del dominio.

### 4. Errori da evitare
- Non dire solo "Active Directory per l'autenticazione" — menzionare anche LDAP, Kerberos e DNS
- Non dimenticare le GPO (Group Policy) — sono un vantaggio chiave di AD
- Non confondere LDAP (interrogazioni alla directory) con Kerberos (autenticazione)

---

## SSO / Kerberos (approfondimento)

### 1. Spiegazione
Il Single Sign-On (SSO) consente all'utente di autenticarsi una sola volta per accedere a tutte le risorse autorizzate del dominio senza dover reinserire le credenziali. Kerberos è il protocollo che implementa il SSO all'interno di Active Directory. Funziona rilasciando ticket temporanei — le password non vengono mai trasmesse sulla rete. L'utente si autentica una volta, riceve un ticket e lo presenta a ogni servizio a cui accede.

La catena: l'utente effettua il login → il PC chiede al **DNS** l'indirizzo IP del **Domain Controller** → il DC esegue **Kerberos** per l'autenticazione → l'utente riceve un ticket → il SSO funziona per tutte le risorse del dominio.

### 2. Quando citarlo nella prova
Ogni volta che si menziona Active Directory o l'autenticazione in un'azienda con più servizi/risorse.

### 3. Frase/paragrafo pronto per la prova
L'autenticazione degli utenti avviene tramite il protocollo Kerberos, integrato in Active Directory, che consente il Single Sign-On: l'utente si autentica una sola volta presso il Domain Controller e riceve un ticket temporaneo, utilizzabile per accedere a tutte le risorse del dominio senza dover reinserire le credenziali. Questo approccio migliora sia la sicurezza, poiché le password non vengono trasmesse in rete, sia l'usabilità per gli utenti.

### 4. Errori da evitare
- Non descrivere nel dettaglio lo scambio completo TGT/KDC — basta dire "basato su ticket, le password non viaggiano sulla rete"
- Non dimenticare che Kerberos dipende dal DNS per trovare il Domain Controller
- Non confondere il SSO con il "salvataggio delle password nel browser" — il SSO è lato server, a livello di protocollo

---

## DNS (chiarimento: protocollo vs servizio)

### 1. Spiegazione
Il DNS (Domain Name System) è sia un protocollo che un servizio di rete. Come protocollo, definisce il meccanismo di risoluzione dei nomi di dominio in indirizzi IP. Come servizio, viene eseguito su un server dedicato che risponde alle richieste di risoluzione. Nel contesto di Active Directory, il DNS è fondamentale perché i computer del dominio lo utilizzano per localizzare il Domain Controller. Senza DNS, il login ad AD non funziona.

### 2. Quando citarlo nella prova
Sempre. Ogni rete aziendale ha bisogno del DNS. Va menzionato nella sezione software/servizi e quando si parla di Active Directory.

### 3. Frase/paragrafo pronto per la prova
Il servizio DNS viene configurato per la risoluzione dei nomi di dominio interni ed esterni. In un ambiente Active Directory, il DNS è indispensabile in quanto consente ai client di localizzare i Domain Controller per l'autenticazione. Si prevede un server DNS primario e uno secondario per garantire la continuità del servizio.

### 4. Errori da evitare
- Non dire che il DNS è "solo per i siti web" — in una rete aziendale è un'infrastruttura critica per AD
- Menzionare sempre la ridondanza: server DNS primario + secondario
- Non dimenticare che il server DNS va elencato sia nella sezione hardware SIA nella sezione software della risposta

---

## Domain Controller

### 1. Spiegazione
Il Domain Controller (DC) è un server Windows su cui è installato il servizio Active Directory. Archivia tutti gli account utente, gestisce l'autenticazione Kerberos, distribuisce le Group Policy e risponde alle interrogazioni LDAP. Le aziende dovrebbero avere almeno due DC per garantire la ridondanza.

### 2. Quando citarlo nella prova
Quando si elencano hardware/server in una rete aziendale che utilizza Active Directory.

### 3. Frase/paragrafo pronto per la prova
Si prevedono almeno due Domain Controller con Windows Server per garantire la ridondanza del servizio di autenticazione. I Domain Controller gestiscono il database degli utenti e dei gruppi tramite Active Directory e distribuiscono le policy di sicurezza (GPO) a tutti i dispositivi del dominio.

### 4. Errori da evitare
- Dire sempre "almeno due" per la ridondanza — un singolo DC è un single point of failure
- Non dimenticare che il DC è un Windows Server, non un apparato separato

---

## RAID (1, 5, 6)

### 1. Spiegazione
Il RAID (Redundant Array of Independent Disks) è una tecnologia che combina più dischi per garantire la tolleranza ai guasti a livello di storage. RAID 1 utilizza il mirroring (2 dischi, stessi dati). RAID 5 distribuisce dati e parità su almeno 3 dischi, tollerando il guasto di un disco. RAID 6 è simile al RAID 5 ma tollera il guasto di 2 dischi (richiede almeno 4 dischi).

### 2. Quando citarlo nella prova
Quando si descrive lo storage dei server nella sezione hardware o nella sezione tolleranza ai guasti.

### 3. Frase/paragrafo pronto per la prova
I dischi dei server sono configurati in RAID 5 per garantire la tolleranza ai guasti: in caso di rottura di un disco, i dati vengono ricostruiti automaticamente grazie alla parità distribuita.

### 4. Errori da evitare
- La parità del RAID 5 è DISTRIBUITA su tutti i dischi, non su un disco dedicato (quello è il RAID 4)
- Il RAID NON è un backup — protegge dal guasto di un disco, non dalla cancellazione/ransomware/incendio
- Specificare sempre quale livello di RAID, non dire semplicemente "RAID"

---

## Backup (completo, incrementale, differenziale)

### 1. Spiegazione
Il backup è la copia dei dati su un supporto separato per consentirne il ripristino in caso di perdita. Il backup completo copia tutti i dati. Il backup incrementale copia solo le modifiche dall'ultimo backup (di qualsiasi tipo). Il backup differenziale copia le modifiche dall'ultimo backup completo. I backup vanno sempre conservati sia localmente (NAS) sia in una sede remota (cloud).

### 2. Quando citarlo nella prova
Sempre — ogni scenario d'esame richiede una strategia di backup nella sezione tolleranza ai guasti.

### 3. Frase/paragrafo pronto per la prova
Si prevede una politica di backup con backup completo settimanale e backup incrementali giornalieri. I dati vengono salvati sia su NAS locale per il ripristino rapido, sia su cloud per garantire la protezione in caso di disastro fisico (incendio, allagamento).

### 4. Errori da evitare
- Non menzionare mai solo il backup locale o solo il backup su cloud — sempre entrambi
- Non confondere il RAID con il backup — il RAID protegge dal guasto di un disco, il backup protegge dalla perdita di dati
- Specificare la frequenza (settimanale/giornaliero), non dire solo "si effettuano backup"

---

## NAS vs SAN

### 1. Spiegazione
Il NAS (Network Attached Storage) è un dispositivo di archiviazione collegato alla rete aziendale normale, accessibile tramite protocolli di condivisione file. È semplice, economico, adatto per la condivisione file e il backup. La SAN (Storage Area Network) è una rete dedicata allo storage che utilizza Fibre Channel/iSCSI; i server vedono i dischi come locali. È più veloce, costosa, utilizzata per database e applicazioni critiche. Piccola/media azienda → NAS. Grande azienda con database pesanti → SAN.

### 2. Quando citarlo nella prova
Nella sezione hardware (NAS/SAN come dispositivo) e nella sezione tolleranza ai guasti (storage centralizzato + destinazione per i backup).

### 3. Frase/paragrafo pronto per la prova
Per lo storage centralizzato si adotta un NAS con dischi in configurazione RAID 5, utilizzato sia per la condivisione dei file aziendali sia come destinazione per i backup locali.

### 4. Errori da evitare
- Non usare NAS e SAN come sinonimi — sono architetture diverse
- NAS = accesso a livello file sulla rete normale; SAN = accesso a livello blocco su rete dedicata
- Per la maggior parte degli scenari d'esame, il NAS è sufficiente — menzionare la SAN solo se lo scenario prevede grandi database o requisiti di alte prestazioni

---

## Dual ISP (doppia connettività Internet)

### 1. Spiegazione
La doppia connettività Internet prevede due collegamenti WAN con ISP differenti. Se uno si guasta, l'altro mantiene l'azienda online. Il firewall/router gestisce il failover (commutazione automatica) o il load balancing (utilizzo simultaneo di entrambi i collegamenti).

### 2. Quando citarlo nella prova
Nella sezione tolleranza ai guasti, ogni volta che lo scenario richiede alta disponibilità o accesso continuo a Internet.

### 3. Frase/paragrafo pronto per la prova
Per garantire la continuità della connessione a Internet, si prevedono due collegamenti WAN con ISP differenti. Il firewall è configurato in modalità failover: in caso di guasto della linea principale, il traffico viene automaticamente dirottato sulla linea secondaria.

### 4. Errori da evitare
- Dire "ISP differenti" (provider diversi), non solo "due connessioni" — se entrambe sono dello stesso provider e la sua infrastruttura ha un guasto, entrambe vanno giù
- Specificare failover o load balancing — non dire solo "due ISP"

---

## Disaster Recovery (RPO / RTO)

### 1. Spiegazione
Il Disaster Recovery è l'insieme di procedure e infrastrutture per il ripristino dell'operatività aziendale in caso di evento catastrofico. Due metriche fondamentali: RPO (Recovery Point Objective) = la massima perdita di dati accettabile espressa in tempo; RTO (Recovery Time Objective) = il tempo massimo di inattività accettabile. Il DR basato su cloud consente di ripristinare i sistemi in una sede remota.

### 2. Quando citarlo nella prova
Nella sezione tolleranza ai guasti, specialmente quando lo scenario coinvolge servizi critici, protezione dei dati o continuità operativa.

### 3. Frase/paragrafo pronto per la prova
Il piano di disaster recovery prevede il ripristino dei servizi critici in caso di evento catastrofico. I backup vengono replicati su cloud con un RPO di 24 ore (perdita massima di un giorno di dati) e un RTO di 4 ore (tempo massimo per il ripristino operativo). Questo garantisce la continuità aziendale anche in caso di distruzione fisica dell'infrastruttura locale.

### 4. Errori da evitare
- Non dire solo "disaster recovery" senza menzionare RPO e RTO — nella prova ci si aspetta che vengano menzionati
- Non confondere il backup con il DR — il backup è una componente del DR, ma il DR include anche il piano, le procedure e l'infrastruttura di destinazione
- Menzionare sempre il cloud come destinazione del DR — ripristinare nello stesso edificio che è andato distrutto non ha senso

---

## Restore vs Recovery

### 1. Spiegazione
Il ripristino dei dati (restore) consiste nel recupero dei dati da un backup (operazione a livello dati). Il ripristino operativo (recovery) è il processo completo per rendere il sistema nuovamente operativo, che comprende il restore + il riavvio dei servizi + la riconfigurazione + la verifica (operazione a livello sistema). L'RPO si riferisce al restore (quanto è recente il backup?), l'RTO si riferisce al recovery (quanto tempo ci vuole per tornare pienamente operativi?).

### 2. Quando citarlo nella prova
Nella sezione tolleranza ai guasti / disaster recovery, per dimostrare di comprendere la differenza e saper utilizzare correttamente RPO/RTO.

### 3. Frase/paragrafo pronto per la prova
In caso di guasto, il ripristino dei dati (restore) avviene a partire dall'ultimo backup disponibile, mentre il ripristino operativo (recovery) comprende anche la riconfigurazione dei servizi e la verifica del corretto funzionamento dell'infrastruttura.

### 4. Errori da evitare
- Non usare restore e recovery come sinonimi — il restore è un passaggio all'interno del recovery
- Collegare sempre RPO al restore (perdita di dati) e RTO al recovery (tempo di inattività)

---

## FTP / SFTP / FTPS

### 1. Spiegazione
Il protocollo FTP (File Transfer Protocol) consente il trasferimento di file tra client e server, ma trasmette dati e credenziali in chiaro — non va mai usato senza cifratura. FTPS = FTP su TLS (cifrato). SFTP = trasferimento file su canale SSH (cifrato). Nella prova, menzionare sempre SFTP o FTPS, mai FTP semplice.

### 2. Quando citarlo nella prova
Quando lo scenario prevede il trasferimento di file tra sedi, reparti o utenti remoti.

### 3. Frase/paragrafo pronto per la prova
Il trasferimento dei file avviene tramite protocollo SFTP, che garantisce la cifratura dei dati e delle credenziali durante la trasmissione.

### 4. Errori da evitare
- Non menzionare MAI FTP semplice — è insicuro. Dire sempre SFTP o FTPS
- Non confondere SFTP (basato su SSH) con FTPS (basato su TLS) — entrambi sono validi, SFTP è più comune
- Non dimenticare: FTP usa la porta 21, SFTP usa la porta 22 (SSH), FTPS usa la porta 990 o 443

---

## Sicurezza Wi-Fi (WPA2-Enterprise / RADIUS / MDM)

### 1. Spiegazione
La rete Wi-Fi aziendale utilizza WPA2-Enterprise (o WPA3), dove ogni utente si autentica con le proprie credenziali personali tramite un server RADIUS che verifica le credenziali su Active Directory. Questo sostituisce l'approccio con password condivisa (WPA2-Personal) usato nelle reti domestiche. I dispositivi mobili vengono gestiti tramite MDM (Mobile Device Management) per l'applicazione remota delle policy, la gestione delle applicazioni e la cancellazione remota dei dati. I dispositivi wireless vengono collocati su una VLAN dedicata con ACL che limitano l'accesso.

Catena di autenticazione: Utente → Access Point → RADIUS → Active Directory → approvato/rifiutato.

### 2. Quando citarlo nella prova
In qualsiasi scenario che menziona tablet, smartphone, Wi-Fi, dipendenti in mobilità, BYOD o accesso ospiti.

### 3. Frase/paragrafo pronto per la prova
La rete wireless aziendale utilizza il protocollo WPA2-Enterprise con autenticazione tramite server RADIUS, integrato con Active Directory, per garantire che ogni utente acceda con le proprie credenziali personali. I dispositivi mobili (tablet e smartphone) vengono gestiti tramite una soluzione MDM che consente l'applicazione centralizzata di policy di sicurezza, l'installazione remota di applicazioni e la cancellazione dei dati in caso di furto o smarrimento. Il traffico wireless è isolato su una VLAN dedicata, con ACL che limitano l'accesso alle sole risorse autorizzate.

### 4. Errori da evitare
- Non dire MAI WPA2-Personal (password condivisa) per un'azienda — sempre WPA2-Enterprise
- Non dire mai WEP — è obsoleto e vulnerabile
- Non dimenticare la catena RADIUS → Active Directory — l'AP non verifica le credenziali direttamente
- Non mettere i dispositivi wireless sulla stessa VLAN dei server — sempre una VLAN dedicata
- Se lo scenario menziona ospiti/visitatori, aggiungere una VLAN guest separata con solo accesso a Internet

---

## WLC (Wireless LAN Controller)

### 1. Spiegazione
Il Wireless LAN Controller (WLC) consente la gestione centralizzata di più access point: configurazione, policy di sicurezza, ottimizzazione dei canali radio e roaming degli utenti. Va utilizzato quando lo scenario prevede più AP (azienda media/grande, più piani). Un piccolo ufficio con un solo AP non ne ha bisogno.

### 2. Quando citarlo nella prova
Quando lo scenario prevede più access point, più piani/edifici, o un'azienda media/grande con dispositivi wireless.

### 3. Frase/paragrafo pronto per la prova
Gli access point vengono gestiti centralmente tramite un Wireless LAN Controller (WLC), che consente la configurazione uniforme delle policy di sicurezza, l'ottimizzazione dei canali radio e il roaming trasparente degli utenti tra i diversi punti di accesso.

### 4. Errori da evitare
- Non menzionare il WLC per un piccolo ufficio con un solo access point — è sovradimensionato
- Non confondere il WLC con l'access point stesso — il WLC gestisce gli AP, non li sostituisce

---

## RADIUS

### 1. Spiegazione
RADIUS (Remote Authentication Dial-In User Service) è un server di autenticazione. In una rete Wi-Fi aziendale con WPA2-Enterprise, l'access point inoltra le credenziali dell'utente al server RADIUS, che le verifica. RADIUS può funzionare con un proprio database utenti locale, oppure integrato con Active Directory (soluzione preferita nelle aziende più grandi per evitare di gestire gli utenti in due posti diversi).

### 2. Quando citarlo nella prova
Quando lo scenario prevede Wi-Fi, WPA2-Enterprise o controllo degli accessi alla rete. Quasi sempre abbinato alla sicurezza wireless.

### 3. Frase/paragrafo pronto per la prova
L'autenticazione alla rete wireless avviene tramite server RADIUS integrato con Active Directory. In questo modo, ogni utente accede con le proprie credenziali di dominio, garantendo il controllo centralizzato degli accessi e la tracciabilità delle connessioni.

### 4. Errori da evitare
- Non dire "RADIUS controlla le password" — dire "RADIUS verifica le credenziali" o "gestisce l'autenticazione"
- Se lo scenario prevede AD, integrare sempre RADIUS con AD — non lasciarli scollegati
- RADIUS è il server, non il protocollo di cifratura Wi-Fi (quello è WPA2)

---

## Fibra ottica vs rame Ethernet

### 1. Spiegazione
La fibra ottica viene utilizzata per i collegamenti ad alta velocità del backbone di rete: tra switch, tra edifici, uplink switch-server, WAN/Internet. Il rame Ethernet (UTP Cat.5e/Cat.6) viene utilizzato per il collegamento dei dispositivi terminali (PC, stampanti). È importante sapere quando usare ciascuno, senza approfondire ulteriormente.

### 2. Quando citarlo nella prova
Nella sezione hardware, quando si descrive l'infrastruttura di cablaggio.

### 3. Frase/paragrafo pronto per la prova
Il cablaggio strutturato prevede fibra ottica per i collegamenti dorsali (backbone) tra gli switch di piano e tra gli edifici, e cavi UTP Cat.6 per il collegamento dei dispositivi terminali alle prese di rete.

### 4. Errori da evitare
- Non usare la fibra per tutto — è costosa e non necessaria per i collegamenti PC-switch
- Non dimenticare di menzionare il tipo di cablaggio nella sezione hardware — dimostra consapevolezza architetturale

---

## VPN gateway / flusso VPN client-to-site

### 1. Spiegazione
Il VPN gateway è il firewall ASA dell'azienda — non è un dispositivo separato. Quando un dipendente remoto si collega tramite VPN client-to-site: (1) il software VPN client sul laptop si connette via Internet all'ASA, (2) l'ASA autentica l'utente su AD (eventualmente tramite RADIUS + MFA), (3) l'ASA crea un tunnel cifrato, (4) il laptop riceve un IP interno e può accedere alle risorse della LAN come se fosse fisicamente connesso. Il firewall gestisce la VPN perché è già il punto di ingresso tra Internet e la rete interna.

### 2. Quando citarlo nella prova
Quando si descrive l'accesso remoto per dipendenti che lavorano da casa o in mobilità.

### 3. Frase/paragrafo pronto per la prova
I dipendenti remoti accedono alla rete aziendale tramite VPN client-to-site. Il firewall ASA funge da VPN gateway, autenticando gli utenti tramite Active Directory e stabilendo un tunnel cifrato. In questo modo, il dispositivo remoto ottiene un indirizzo IP interno e può accedere alle risorse aziendali come se fosse fisicamente collegato alla rete locale.

### 4. Errori da evitare
- Il VPN gateway NON è un dispositivo separato — è il firewall (ASA) che svolge questo ruolo
- Il dispositivo dell'utente esegue solo il software VPN client, non gestisce il tunnel
- Non dimenticare l'autenticazione: VPN senza AD/MFA è incompleta nella prova

---

## IPsec

### 1. Spiegazione
IPsec (Internet Protocol Security) è una suite di protocolli che opera a livello 3 (IP) per cifrare i tunnel VPN. Garantisce riservatezza (cifratura), integrità (dati non modificati) e autenticazione (identità verificata). La modalità tunnel cifra l'intero pacchetto (usata nelle VPN). La modalità trasporto cifra solo il payload.

### 2. Quando citarlo nella prova
Quando si descrive la VPN (sia client-to-site che site-to-site). Basta aggiungere "tramite protocollo IPsec" quando si menzionano i tunnel VPN.

### 3. Frase/paragrafo pronto per la prova
Le connessioni VPN utilizzano il protocollo IPsec in modalità tunnel per garantire la cifratura, l'integrità e l'autenticazione del traffico tra le sedi aziendali e i dispositivi remoti.

### 4. Errori da evitare
- Non spiegare IPsec nei dettagli — basta dire "tunnel VPN cifrato tramite IPsec"
- Non confondere IPsec (cifratura VPN) con TLS (cifratura web/applicativa)
- IPsec opera a livello 3 (IP), TLS opera a livello 4-7 (applicazione)

---

## Firma digitale

### 1. Spiegazione
La firma digitale garantisce l'autenticità e l'integrità di un documento. Il mittente calcola un hash del documento (SHA-256), cifra l'hash con la propria chiave privata (= la firma). Il destinatario decifra con la chiave pubblica del mittente e confronta gli hash. Distinzione fondamentale: la cifratura usa la chiave pubblica del destinatario (nasconde il contenuto), la firma usa la chiave privata del mittente (dimostra l'identità).

### 2. Quando citarlo nella prova
Quando lo scenario coinvolge documenti legali, contratti, PEC, comunicazioni ufficiali o conformità normativa.

### 3. Frase/paragrafo pronto per la prova
Per garantire l'autenticità e l'integrità dei documenti ufficiali si utilizza la firma digitale. Il documento viene sottoposto a una funzione di hash (SHA-256) e il risultato viene cifrato con la chiave privata del mittente. Il destinatario può verificare la firma utilizzando la chiave pubblica del mittente, confermando sia l'identità del firmatario sia l'integrità del documento.

### 4. Errori da evitare
- Non confondere firma digitale (chiave privata del mittente) con cifratura (chiave pubblica del destinatario) — operazioni opposte
- Non dimenticare di menzionare la funzione di hash (SHA-256)
- La firma digitale dimostra identità + integrità, NON riservatezza — il contenuto del documento resta leggibile

---

## Attacchi e contromisure

### 1. Sniffing
**Attacco:** L'attaccante intercetta il traffico di rete per leggere dati non cifrati (password, email, file).
**Contromisure:** Cifratura (HTTPS/TLS, VPN/IPsec, SFTP), segmentazione rete (VLAN), uso di switch (non hub).

### 2. Man in the Middle (MITM)
**Attacco:** L'attaccante si interpone tra due parti comunicanti, intercettando e potenzialmente modificando il traffico.
**Contromisure:** HTTPS/TLS con certificati digitali (verificano l'identità del server), VPN, MFA.

### 3. Replay
**Attacco:** L'attaccante cattura un messaggio di autenticazione valido e lo ritrasmette per ottenere accesso non autorizzato.
**Contromisure:** Kerberos (ticket con timestamp che scadono), TLS (chiavi di sessione uniche), token OTP/MFA (codici monouso).

### 4. Furto di credenziali
**Attacco:** Sottrazione di username/password tramite phishing, keylogger, brute force o violazione di database.
**Contromisure:** MFA, GPO per policy password complesse, cifratura delle credenziali, Kerberos (password mai trasmesse in rete).

### Frase/paragrafo pronto per la prova (intera sezione attacchi)
Per mitigare gli attacchi di sniffing e Man in the Middle, tutto il traffico sensibile viene cifrato tramite protocolli TLS/HTTPS e VPN con IPsec. L'utilizzo di certificati digitali consente di verificare l'identità dei server, prevenendo attacchi MITM. Il protocollo Kerberos, con ticket temporanei e timestamp, previene gli attacchi di tipo replay. Il furto di credenziali viene contrastato mediante autenticazione a più fattori (MFA), policy di complessità delle password imposte tramite GPO e la cifratura delle credenziali in transito e a riposo.

### Errori da evitare
- Non elencare gli attacchi senza le contromisure corrispondenti — abbinarli sempre
- Non dire "si usa un firewall" come unica contromisura — specificare QUALE attacco viene mitigato da ciascuna tecnologia
- Non dimenticare che Kerberos previene specificamente gli attacchi replay (timestamp + scadenza del ticket)

---

## MFA (Multi-Factor Authentication)

### 1. Spiegazione
L'autenticazione a più fattori (MFA) utilizza due o più fattori di categoria diversa: (1) qualcosa che l'utente conosce (password/PIN), (2) qualcosa che l'utente possiede (smartphone con app OTP, token, smart card), (3) qualcosa che l'utente è (impronta digitale, riconoscimento facciale — biometria). I fattori devono essere di categorie DIVERSE — password + PIN NON è MFA. Password + OTP È MFA. Impedisce l'accesso anche in caso di furto delle credenziali.

### 2. Quando citarlo nella prova
Accesso VPN, lavoratori remoti, account amministrativi, servizi sensibili, e come contromisura contro il furto di credenziali.

### 3. Frase/paragrafo pronto per la prova
L'accesso remoto alla rete aziendale richiede l'autenticazione a più fattori (MFA), che combina le credenziali di dominio (qualcosa che l'utente conosce) con un codice OTP generato da un'applicazione sullo smartphone (qualcosa che l'utente possiede). In questo modo, anche in caso di furto delle credenziali, l'accesso non autorizzato viene impedito.

### 4. Errori da evitare
- Password + PIN NON è MFA — entrambi sono "qualcosa che si conosce"
- Non dire solo "si usa MFA" — specificare quali fattori (es. credenziali + OTP)
- Non limitare l'MFA alla sola VPN — menzionarlo per qualsiasi accesso sensibile

---

## Web server (Apache / Nginx / IIS)

### 1. Spiegazione
Il web server è il software che gestisce le richieste HTTP/HTTPS e restituisce le pagine web ai browser degli utenti. Le opzioni principali: **Apache** e **Nginx** funzionano su Linux, **IIS** funziona su Windows Server. Apache è la scelta classica, Nginx è più veloce per alto traffico / load balancing, IIS si integra con gli ambienti Microsoft. Per la prova, basta sceglierne uno e giustificarlo brevemente.

### 2. Quando citarlo nella prova
Nella sezione software, ogni volta che lo scenario include un sito web pubblico o interno.

### 3. Frase/paragrafo pronto per la prova
Il sito web aziendale viene ospitato su un server Linux con web server Apache (o Nginx), collocato nella DMZ. Il web server è configurato per accettare esclusivamente connessioni HTTPS sulla porta 443, con certificato TLS rilasciato da una Certification Authority per garantire la cifratura del traffico.

### 4. Errori da evitare
- Non dire solo "web server" — specificare il software (Apache, Nginx o IIS)
- Non dimenticare di specificare il sistema operativo: Linux per Apache/Nginx, Windows per IIS
- Il web server va nella DMZ, il database NO

---

## Database server (MySQL / PostgreSQL / SQL Server)

### 1. Spiegazione
Il server database gestisce l'archiviazione e l'interrogazione dei dati applicativi. MySQL e PostgreSQL funzionano su Linux (open source). SQL Server è l'opzione Microsoft (Windows Server, integrazione con AD). Il database NON va MAI nella DMZ — si colloca nella zona server interna, dietro il firewall. Il web server nella DMZ si connette al database attraverso il firewall, che consente solo la porta specifica del database.

### 2. Quando citarlo nella prova
Nella sezione software, ogni volta che c'è un'applicazione web, un'applicazione interna o necessità di gestione dati.

### 3. Frase/paragrafo pronto per la prova
Il database (MySQL/PostgreSQL) è installato su un server dedicato nella rete interna, separato dalla DMZ. Il firewall consente al web server nella DMZ di comunicare con il database esclusivamente sulla porta del servizio (es. porta 3306 per MySQL), impedendo qualsiasi altro traffico. In questo modo, anche in caso di compromissione del web server, l'accesso diretto al database è impedito.

### 4. Errori da evitare
- Non mettere MAI il database nella DMZ — è interno, dietro il firewall
- Specificare sempre quale DBMS (MySQL, PostgreSQL, SQL Server), non dire solo "database"
- Menzionare la regola del firewall che consente la comunicazione web server → database solo sulla porta specifica

---

## Load balancing

### 1. Spiegazione
Il load balancer distribuisce il traffico in ingresso tra più server, in modo che nessun singolo server venga sovraccaricato. Se un server va giù, il load balancer reindirizza il traffico verso quelli rimanenti. Può essere un apparato hardware dedicato o un software (es. Nginx può fungere anche da load balancer). Si usa quando il traffico è elevato o la disponibilità è critica.

### 2. Quando citarlo nella prova
Quando lo scenario prevede traffico elevato, molti utenti o richiede alta disponibilità per i servizi web.

### 3. Frase/paragrafo pronto per la prova
Per gestire elevati volumi di traffico e garantire la disponibilità del servizio web, si implementa un load balancer che distribuisce le richieste tra più web server. In caso di guasto di un server, il load balancer reindirizza automaticamente il traffico verso i server attivi, garantendo la continuità del servizio.

### 4. Errori da evitare
- Non menzionare il load balancing per una piccola azienda con poco traffico — è sovradimensionato
- Non confondere il load balancing (distribuzione del traffico) con il failover (commutazione al backup)
- Il load balancing implica la necessità di più server — menzionarlo nella sezione hardware

---

## HTTPS / TLS / Certificati (chiarimento)

### 1. Spiegazione
HTTPS = HTTP + TLS. TLS è il protocollo di cifratura, HTTPS è il risultato della sua applicazione al traffico web. È necessario un certificato TLS (rilasciato da una Certification Authority) — esso dimostra l'identità del server e abilita la cifratura. Senza certificato, HTTPS non funziona. Quindi nella prova, quando si dice HTTPS, menzionare anche il certificato — sono inseparabili.

### 2. Quando citarlo nella prova
Per qualsiasi web server, qualsiasi servizio esposto agli utenti (interno o esterno).

### 3. Frase/paragrafo pronto per la prova
Il traffico web è protetto tramite protocollo HTTPS con certificato TLS rilasciato da una Certification Authority, garantendo la cifratura della comunicazione e l'autenticità del server.

### 4. Errori da evitare
- Non dire solo "HTTPS" senza menzionare il certificato TLS — sono inseparabili
- Non confondere TLS (standard attuale) con SSL (predecessore obsoleto) — dire sempre TLS
- HTTPS usa la porta 443, HTTP la porta 80 — nella prova, bloccare la porta 80 o reindirizzare alla 443

---

## DNS interno vs esterno

### 1. Spiegazione
Il DNS interno funziona all'interno della rete aziendale, risolve i nomi degli host interni (es. server-db.azienda.local → 192.168.1.10) ed è fondamentale per Active Directory (localizzazione dei Domain Controller). Il DNS esterno è gestito dal registrar del dominio o dal provider di hosting, risolve il dominio pubblico (www.azienda.it → IP pubblico) per gli utenti su Internet.

### 2. Quando citarlo nella prova
Nella sezione software. Menzionare il DNS interno per AD, il DNS esterno per il sito web pubblico.

### 3. Frase/paragrafo pronto per la prova
Il servizio DNS interno gestisce la risoluzione dei nomi all'interno del dominio aziendale ed è integrato con Active Directory per la localizzazione dei Domain Controller. Per il sito web pubblico, la risoluzione del dominio viene gestita da un DNS esterno presso il provider.

### 4. Errori da evitare
- Non dire che il DNS è solo esterno — il DNS interno è fondamentale per AD
- Non dimenticare di menzionare sia il DNS interno sia quello esterno quando lo scenario prevede sia AD sia un sito web pubblico

---

## Subnetting / Subnet mask / Wildcard mask

### 1. Spiegazione

**Subnet mask:** definisce quale parte dell'indirizzo IP è rete e quale è host. Si scrive come 255.255.255.0 o in notazione CIDR come /24. In binario: gli 1 = rete, gli 0 = host.

**Maschere da memorizzare:**
- /24 = 255.255.255.0 → 254 host utilizzabili (salto = 256)
- /25 = 255.255.255.128 → 126 host (salto = 128)
- /26 = 255.255.255.192 → 62 host (salto = 64)
- /27 = 255.255.255.224 → 30 host (salto = 32)
- /28 = 255.255.255.240 → 14 host (salto = 16)
- /29 = 255.255.255.248 → 6 host (salto = 8)
- /30 = 255.255.255.252 → 2 host (salto = 4)

**Formula:** host utilizzabili = 2^(bit host) - 2

**Calcolo rapido delle sottoreti:** salto = 256 - ultimo ottetto della maschera. Le sottoreti iniziano ai multipli del salto.

**Wildcard mask:** l'inverso della subnet mask (255.255.255.255 - maschera). Usata nelle ACL e in OSPF. Nella wildcard: 0 = deve corrispondere, 1 = indifferente.

**Consiglio per la prova:** usare /24 per ogni VLAN a meno che la traccia non richieda un subnetting ottimizzato. Non complicare le cose inutilmente.

### 2. Quando citarlo nella prova
Nella sezione piano di indirizzamento — sempre. Ogni risposta d'esame richiede un piano IP/sottoreti.

### 3. Frase/paragrafo pronto per la prova
Il piano di indirizzamento prevede l'utilizzo di indirizzi IP privati di classe C (192.168.x.0/24) per le reti interne. Ogni VLAN è associata a una sottorete dedicata con maschera /24 (255.255.255.0), che consente fino a 254 host utilizzabili. Il gateway di ciascuna sottorete è assegnato al primo indirizzo disponibile (es. 192.168.10.1). I server ricevono indirizzi IP statici, mentre i client ottengono gli indirizzi tramite DHCP.

### 4. Errori da evitare
- Non dimenticare di sottrarre 2 dal totale degli indirizzi (indirizzo di rete + broadcast)
- Non assegnare l'indirizzo di rete (.0) o l'indirizzo di broadcast (.255 per /24) ai dispositivi
- Il gateway è tipicamente il .1 di ogni sottorete
- I server ricevono IP statici, i client usano DHCP — menzionare sempre questa distinzione
- Quando la prova chiede un calcolo di subnetting, mostrare: indirizzo di rete, primo/ultimo utilizzabile, broadcast, maschera
