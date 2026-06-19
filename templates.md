# Scheda di Riferimento — Tecnologie e Frasi Pronte

## Riferimento Rapido Tecnologie

### Rete e Infrastruttura

| Tecnologia | Cos'è | Quando citarlo |
|---|---|---|
| **DMZ** | Zona demilitarizzata: rete separata per servizi pubblici | Web server pubblico, servizi esposti a Internet |
| **Firewall / ASA** | Filtra traffico tra zone (Internet, DMZ, LAN) tramite ACL | Sempre — ogni scenario |
| **ACL** | Access Control List: regole allow/deny per traffico | Con il firewall, routing inter-VLAN, sezione sicurezza |
| **VLAN** | Segmentazione logica L2 della rete | Reparti, separazione, sicurezza |
| **Subnet** | Indirizzamento IP L3 — ogni VLAN ha la sua sottorete | Sempre abbinata alle VLAN |
| **Switch L2** | Forwarding basato su MAC, gestisce VLANs | Switching a livello di accesso |
| **Switch L3** | Routing tra VLAN + ACL tra sottoreti | Routing inter-VLAN, sostituisce router-on-a-stick |
| **802.1Q** | Standard per VLAN tagging su trunk links | Switch-switch, switch-router |
| **Router** | Instradamento tra reti diverse (LAN↔WAN) | Connessione a Internet, WAN |
| **NAT** | Traduce IP privati in IP pubblici | Accesso a Internet dalla rete interna |
| **DNS interno** | Risoluzione nomi interni + localizzazione Domain Controller (AD) | Sempre — ogni scenario con AD |
| **DNS esterno** | Risoluzione dominio pubblico (gestito dal provider/registrar) | Quando c'è un sito web pubblico |
| **DHCP** | Assegnazione automatica IP ai client | Client interni, dispositivi wireless |
| **Web server** | Apache/Nginx (Linux) o IIS (Windows) — serve pagine web | Sito web pubblico, applicazioni web interne |
| **Database server** | MySQL/PostgreSQL (Linux) o SQL Server (Windows) — MAI nella DMZ | Qualsiasi applicazione web o gestione dati |
| **Load balancer** | Distribuisce traffico tra più server (anche Nginx può farlo) | Traffico elevato, HA per servizi web |

### Sicurezza

| Tecnologia | Cos'è | Quando citarlo |
|---|---|---|
| **HTTPS / TLS** | Cifratura traffico web (porta 443) | Web server, servizi esposti a Internet |
| **VPN client-to-site** | Tunnel cifrato: utente remoto → rete aziendale (software VPN) | Dipendenti remoti, smart working |
| **VPN site-to-site** | Tunnel cifrato permanente tra due sedi (su router/firewall) | Sedi distaccate, filiali |
| **VPN gateway** | Il dispositivo che termina le connessioni VPN (= il firewall) | Non è un dispositivo separato — basta dire "il firewall gestisce le connessioni VPN" |
| **WPA2-Enterprise** | Wi-Fi con autenticazione individuale via RADIUS | Wi-Fi aziendale (mai WPA2-Personal) |
| **Certificates** | Certificati digitali per autenticazione e cifratura | HTTPS, VPN, Wi-Fi, autenticazione dispositivi |
| **MFA** | Autenticazione a più fattori (password + token/OTP/biometria) | Accesso remoto, VPN, servizi sensibili |
| **SFTP** | Trasferimento file cifrato (su SSH, porta 22) | Trasferimento file (mai FTP in chiaro) |
| **IPsec** | Suite protocolli cifratura VPN a livello 3 (cifratura + integrità + autenticazione) | Quando si descrivono i tunnel VPN |
| **Firma digitale** | Hash cifrato con chiave privata del mittente → prova identità + integrità | Documenti legali, contratti, PEC, conformità normativa |

### Attacchi e Contromisure

| Attacco | Cos'è | Contromisure principali |
|---|---|---|
| **Sniffing** | Intercettazione traffico di rete | TLS/HTTPS, VPN, SFTP, VLAN, switch |
| **MITM** | Attaccante si interpone tra due parti | Certificati digitali, TLS, VPN, MFA |
| **Replay** | Ritrasmissione messaggio autenticazione catturato | Kerberos (ticket con timestamp), OTP/MFA, TLS |
| **Furto credenziali** | Phishing, keylogger, brute force | MFA, GPO password policy, Kerberos, cifratura |

### Autenticazione e Identità

| Tecnologia | Cos'è | Quando citarlo |
|---|---|---|
| **Active Directory** | Gestione centralizzata utenti/gruppi/risorse su Windows Server | Qualsiasi azienda con più utenti |
| **Domain Controller** | Server Windows con AD installato (almeno 2 per ridondanza) | Sezione hardware, server |
| **LDAP** | Protocollo per interrogare/gestire la directory AD | Con Active Directory |
| **Kerberos** | Protocollo autenticazione SSO (ticket-based, no password in rete) | Con Active Directory |
| **SSO** | Single Sign-On: un login, accesso a tutte le risorse | Con AD/Kerberos |
| **GPO** | Group Policy: regole applicate centralmente ai dispositivi | Con Active Directory |
| **RADIUS** | Server autenticazione centralizzata (Wi-Fi, VPN, accesso rete) | Wi-Fi, VPN, controllo accesso alla rete |

### Mobile e Wireless

| Tecnologia | Cos'è | Quando citarlo |
|---|---|---|
| **Access Point** | Dispositivo per connettività wireless | Wi-Fi, dispositivi mobili |
| **Wi-Fi 6 (802.11ax)** | Standard wireless velocità (non confondere con WPA2 = sicurezza) | Sezione hardware, quando si elencano gli AP |
| **WLC** | Wireless LAN Controller: gestione centralizzata degli AP | Più AP, azienda media/grande |
| **MDM** | Mobile Device Management: gestione remota dispositivi mobili | Tablet, smartphone, BYOD |

### Tolleranza ai Guasti e Continuità

| Tecnologia | Cos'è | Quando citarlo |
|---|---|---|
| **RAID 1** | Mirroring: stessi dati su 2 dischi | Ridondanza semplice |
| **RAID 5** | Dati + parità distribuita su 3+ dischi (tollera 1 guasto) | Storage dei server (scelta più comune) |
| **NAS** | Storage di rete, condivisione file + backup locale | Storage per azienda piccola/media |
| **SAN** | Rete dedicata storage ad alte prestazioni | Azienda grande, database pesanti |
| **Backup** | Copia dati: completo (settimanale) + incrementale (giornaliero) | Sempre — locale + cloud |
| **UPS** | Continuità elettrica in caso di blackout | Sempre — sala server |
| **Dual ISP** | Due connessioni Internet con ISP diversi (failover) | Alta disponibilità, servizio continuo |
| **HA (High Availability)** | Server/firewall/switch ridondanti (active/standby) | Servizi critici |
| **DR (Disaster Recovery)** | Piano ripristino dopo evento catastrofico | Sezione tolleranza ai guasti |
| **RPO** | Recovery Point Objective: massima perdita dati accettabile (es. 24h) | Con disaster recovery |
| **RTO** | Recovery Time Objective: tempo massimo di ripristino (es. 4h) | Con disaster recovery |

### Cloud

| Tecnologia | Cos'è | Quando citarlo |
|---|---|---|
| **IaaS** | Infrastructure as a Service: VM, storage, rete su cloud | Hosting server su cloud |
| **PaaS** | Platform as a Service: piattaforma di sviluppo gestita | Sviluppo applicazioni |
| **SaaS** | Software as a Service: software pronto all'uso (es. email) | Email, strumenti di collaborazione |
| **Cloud backup** | Backup offsite su cloud provider | Disaster recovery, protezione dati |

### Cablaggio

| Tecnologia | Cos'è | Quando citarlo |
|---|---|---|
| **Fibra ottica** | Backbone: switch↔switch, edificio↔edificio, uplink server | Backbone ad alta velocità |
| **UTP Cat.6** | Rame: collegamento dispositivi terminali | Connessione PC, stampanti, telefoni |

---

## Tutte le Frasi Pronte (paragrafi riutilizzabili per la prova)

### DMZ / Web server pubblico
> I servizi accessibili da Internet, come il web server aziendale, vengono collocati in una DMZ separata dalla LAN interna. Il traffico tra Internet, DMZ e rete interna viene filtrato dal firewall tramite regole specifiche, consentendo solo le porte necessarie, ad esempio HTTPS sulla porta 443. In questo modo, anche in caso di compromissione del server pubblico, l'attaccante non avrebbe accesso diretto ai server interni.

### 802.1Q / Trunk
> Le porte trunk tra gli switch utilizzano lo standard IEEE 802.1Q per il trasporto del traffico di più VLAN su un unico collegamento fisico. Ogni frame viene contrassegnato con un tag identificativo della VLAN, consentendo agli switch e ai router di gestire correttamente la separazione del traffico.

### VLAN + Subnet
> La rete locale viene segmentata in VLAN distinte per ciascun reparto o servizio. Ad ogni VLAN viene assegnata una sottorete IP dedicata (ad esempio, VLAN 10 — Amministrazione — 192.168.10.0/24, VLAN 20 — Produzione — 192.168.20.0/24). La comunicazione tra le VLAN è gestita da uno switch di livello 3, sul quale vengono configurate ACL per consentire o bloccare il traffico in base alle esigenze di sicurezza.

### Active Directory
> Per la gestione centralizzata degli utenti e delle risorse di rete si adotta Windows Server con il servizio Active Directory. Tramite il protocollo LDAP si gestiscono utenti, gruppi e unità organizzative, mentre il protocollo Kerberos garantisce l'autenticazione sicura e il Single Sign-On. Le Group Policy (GPO) consentono di applicare criteri di sicurezza uniformi su tutti i dispositivi del dominio.

### SSO / Kerberos
> L'autenticazione degli utenti avviene tramite il protocollo Kerberos, integrato in Active Directory, che consente il Single Sign-On: l'utente si autentica una sola volta presso il Domain Controller e riceve un ticket temporaneo, utilizzabile per accedere a tutte le risorse del dominio senza dover reinserire le credenziali. Questo approccio migliora sia la sicurezza, poiché le password non vengono trasmesse in rete, sia l'usabilità per gli utenti.

### DNS
> Il servizio DNS viene configurato per la risoluzione dei nomi di dominio interni ed esterni. In un ambiente Active Directory, il DNS è indispensabile in quanto consente ai client di localizzare i Domain Controller per l'autenticazione. Si prevede un server DNS primario e uno secondario per garantire la continuità del servizio.

### Domain Controller
> Si prevedono almeno due Domain Controller con Windows Server per garantire la ridondanza del servizio di autenticazione. I Domain Controller gestiscono il database degli utenti e dei gruppi tramite Active Directory e distribuiscono le policy di sicurezza (GPO) a tutti i dispositivi del dominio.

### RAID
> I dischi dei server sono configurati in RAID 5 per garantire la tolleranza ai guasti: in caso di rottura di un disco, i dati vengono ricostruiti automaticamente grazie alla parità distribuita.

### Backup
> Si prevede una politica di backup con backup completo settimanale e backup incrementali giornalieri. I dati vengono salvati sia su NAS locale per il ripristino rapido, sia su cloud per garantire la protezione in caso di disastro fisico (incendio, allagamento).

### NAS
> Per lo storage centralizzato si adotta un NAS con dischi in configurazione RAID 5, utilizzato sia per la condivisione dei file aziendali sia come destinazione per i backup locali.

### Dual ISP
> Per garantire la continuità della connessione a Internet, si prevedono due collegamenti WAN con ISP differenti. Il firewall è configurato in modalità failover: in caso di guasto della linea principale, il traffico viene automaticamente dirottato sulla linea secondaria.

### Disaster Recovery
> Il piano di disaster recovery prevede il ripristino dei servizi critici in caso di evento catastrofico. I backup vengono replicati su cloud con un RPO di 24 ore (perdita massima di un giorno di dati) e un RTO di 4 ore (tempo massimo per il ripristino operativo). Questo garantisce la continuità aziendale anche in caso di distruzione fisica dell'infrastruttura locale.

### Restore vs Recovery
> In caso di guasto, il ripristino dei dati (restore) avviene a partire dall'ultimo backup disponibile, mentre il ripristino operativo (recovery) comprende anche la riconfigurazione dei servizi e la verifica del corretto funzionamento dell'infrastruttura.

### SFTP
> Il trasferimento dei file avviene tramite protocollo SFTP, che garantisce la cifratura dei dati e delle credenziali durante la trasmissione.

### Wi-Fi / WPA2-Enterprise / RADIUS / MDM
> La rete wireless aziendale utilizza il protocollo WPA2-Enterprise con autenticazione tramite server RADIUS, integrato con Active Directory, per garantire che ogni utente acceda con le proprie credenziali personali. I dispositivi mobili (tablet e smartphone) vengono gestiti tramite una soluzione MDM che consente l'applicazione centralizzata di policy di sicurezza, l'installazione remota di applicazioni e la cancellazione dei dati in caso di furto o smarrimento. Il traffico wireless è isolato su una VLAN dedicata, con ACL che limitano l'accesso alle sole risorse autorizzate.

### RADIUS
> L'autenticazione alla rete wireless avviene tramite server RADIUS integrato con Active Directory. In questo modo, ogni utente accede con le proprie credenziali di dominio, garantendo il controllo centralizzato degli accessi e la tracciabilità delle connessioni.

### WLC
> Gli access point vengono gestiti centralmente tramite un Wireless LAN Controller (WLC), che consente la configurazione uniforme delle policy di sicurezza, l'ottimizzazione dei canali radio e il roaming trasparente degli utenti tra i diversi punti di accesso.

### MFA
> L'accesso remoto alla rete aziendale richiede l'autenticazione a più fattori (MFA), che combina le credenziali di dominio (qualcosa che l'utente conosce) con un codice OTP generato da un'applicazione sullo smartphone (qualcosa che l'utente possiede). In questo modo, anche in caso di furto delle credenziali, l'accesso non autorizzato viene impedito.

### VPN client-to-site
> I dipendenti remoti accedono alla rete aziendale tramite VPN client-to-site. Il firewall ASA funge da VPN gateway, autenticando gli utenti tramite Active Directory e stabilendo un tunnel cifrato. In questo modo, il dispositivo remoto ottiene un indirizzo IP interno e può accedere alle risorse aziendali come se fosse fisicamente collegato alla rete locale.

### IPsec / VPN
> Le connessioni VPN utilizzano il protocollo IPsec in modalità tunnel per garantire la cifratura, l'integrità e l'autenticazione del traffico tra le sedi aziendali e i dispositivi remoti.

### Firma digitale
> Per garantire l'autenticità e l'integrità dei documenti ufficiali si utilizza la firma digitale. Il documento viene sottoposto a una funzione di hash (SHA-256) e il risultato viene cifrato con la chiave privata del mittente. Il destinatario può verificare la firma utilizzando la chiave pubblica del mittente, confermando sia l'identità del firmatario sia l'integrità del documento.

### Attacchi e contromisure
> Per mitigare gli attacchi di sniffing e Man in the Middle, tutto il traffico sensibile viene cifrato tramite protocolli TLS/HTTPS e VPN con IPsec. L'utilizzo di certificati digitali consente di verificare l'identità dei server, prevenendo attacchi MITM. Il protocollo Kerberos, con ticket temporanei e timestamp, previene gli attacchi di tipo replay. Il furto di credenziali viene contrastato mediante autenticazione a più fattori (MFA), policy di complessità delle password imposte tramite GPO e la cifratura delle credenziali in transito e a riposo.

### Web server + database
> Il sito web aziendale viene ospitato su un server Linux con web server Apache (o Nginx), collocato nella DMZ. Il database (MySQL/PostgreSQL) è installato su un server dedicato nella rete interna, separato dalla DMZ. Il firewall consente al web server nella DMZ di comunicare con il database esclusivamente sulla porta del servizio (es. porta 3306 per MySQL), impedendo qualsiasi altro traffico.

### HTTPS / TLS
> Il traffico web è protetto tramite protocollo HTTPS con certificato TLS rilasciato da una Certification Authority, garantendo la cifratura della comunicazione e l'autenticità del server.

### DNS (interno + esterno)
> Il servizio DNS interno gestisce la risoluzione dei nomi all'interno del dominio aziendale ed è integrato con Active Directory per la localizzazione dei Domain Controller. Per il sito web pubblico, la risoluzione del dominio viene gestita da un DNS esterno presso il provider.

### Load balancing
> Per gestire elevati volumi di traffico e garantire la disponibilità del servizio web, si implementa un load balancer che distribuisce le richieste tra più web server. In caso di guasto di un server, il load balancer reindirizza automaticamente il traffico verso i server attivi, garantendo la continuità del servizio.

### Piano di indirizzamento / Subnetting
> Il piano di indirizzamento prevede l'utilizzo di indirizzi IP privati di classe C (192.168.x.0/24) per le reti interne. Ogni VLAN è associata a una sottorete dedicata con maschera /24 (255.255.255.0), che consente fino a 254 host utilizzabili. Il gateway di ciascuna sottorete è assegnato al primo indirizzo disponibile (es. 192.168.10.1). I server ricevono indirizzi IP statici, mentre i client ottengono gli indirizzi tramite DHCP.

**Modello piano IP per la prova (copia e adatta):**

| VLAN | Reparto | Subnet | Mask | Gateway | Range | Hosts |
|---|---|---|---|---|---|---|
| 10 | Amministrazione | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | .2 – .254 | 254 |
| 20 | Produzione | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | .2 – .254 | 254 |
| 30 | Commerciale | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | .2 – .254 | 254 |
| 40 | Server | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | .2 – .254 | 254 |
| 50 | DMZ | 172.16.0.0/24 | 255.255.255.0 | 172.16.0.1 | .2 – .254 | 254 |

**Riferimento rapido sottoreti:**

| CIDR | Maschera | Host | Salto |
|---|---|---|---|
| /24 | 255.255.255.0 | 254 | 256 |
| /25 | 255.255.255.128 | 126 | 128 |
| /26 | 255.255.255.192 | 62 | 64 |
| /27 | 255.255.255.224 | 30 | 32 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 4 |

**Wildcard = 255.255.255.255 - maschera** (usata nelle ACL)

### Cablaggio
> Il cablaggio strutturato prevede fibra ottica per i collegamenti dorsali (backbone) tra gli switch di piano e tra gli edifici, e cavi UTP Cat.6 per il collegamento dei dispositivi terminali alle prese di rete.
