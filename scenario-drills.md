# Esercizi sugli Scenari — Esercizi e Risposte Modello

## Esercizio 1: Sito web pubblico

**Scenario:** "L'azienda ha un sito web pubblico accessibile da Internet."

### Risposta dello studente (sintesi)

- DMZ per il web server, Firewall ASA con ACL, VLAN + subnetting + switch L3, NAT, DHCP, HTTPS (porta 443), NAS + RAID 5, backup completo settimanale + backup incrementale giornaliero, doppio ISP, UPS
- Non ho menzionato l'autenticazione poiché lo scenario era focalizzato sul web server pubblico

### Correzioni

- **Mancante:** DNS (interno per AD + esterno per il dominio pubblico)
- **Mancante:** software del web server (Apache/Nginx) e server database (MySQL/PostgreSQL) — il DB nella zona interna, NON nella DMZ
- **Mancante:** certificato TLS per HTTPS
- **ACL:** bisogna specificare le direzioni del traffico (Internet→DMZ: solo 443; DMZ→LAN: solo porta DB; Internet→LAN: bloccato)
- **RAID ≠ HA:** il RAID è tolleranza ai guasti dei dischi, la HA è ridondanza dei server
- **Backup ≠ piano DR:** bisogna menzionare RPO/RTO

### Risposta modello (come dovrebbe apparire la risposta all'esame)

---

**Infrastruttura di rete:**

La rete aziendale è suddivisa in tre zone principali gestite dal firewall ASA: la zona Internet (WAN), la DMZ e la rete interna (LAN). Il router di frontiera collega l'azienda a Internet tramite due ISP differenti per garantire la continuità della connettività. Il firewall ASA gestisce il traffico tra le zone e funge da VPN gateway.

**DMZ e servizi pubblici:**

Il web server (Linux con Apache/Nginx) è collocato nella DMZ, accessibile da Internet esclusivamente sulla porta 443 (HTTPS) con certificato TLS rilasciato da una Certification Authority. Il database (MySQL/PostgreSQL) è installato su un server dedicato nella rete interna, separato dalla DMZ. Il firewall consente al web server nella DMZ di comunicare con il database esclusivamente sulla porta del servizio (es. porta 3306 per MySQL), impedendo qualsiasi altro traffico diretto. In questo modo, anche in caso di compromissione del web server, l'attaccante non avrebbe accesso diretto ai dati.

**Regole ACL del firewall:**

- Internet → DMZ: consentito solo HTTPS (porta 443)
- DMZ → LAN: consentito solo il traffico verso il database (porta 3306)
- Internet → LAN: tutto bloccato
- LAN → DMZ: consentito per la gestione/manutenzione dei server
- LAN → Internet: consentito con NAT

**Rete interna:**

La rete locale viene segmentata in VLAN distinte per ciascun reparto. Ad ogni VLAN viene assegnata una sottorete IP dedicata (ad esempio, VLAN 10 — Amministrazione — 192.168.10.0/24, VLAN 20 — Produzione — 192.168.20.0/24). La comunicazione tra le VLAN è gestita da uno switch di livello 3, sul quale vengono configurate ACL. Il servizio DHCP assegna automaticamente gli indirizzi IP ai client. Il NAT consente ai dispositivi interni di accedere a Internet utilizzando l'indirizzo IP pubblico aziendale.

**Software e servizi:**

- Web server: Apache/Nginx su Linux (DMZ)
- Database: MySQL/PostgreSQL su server Linux (LAN)
- DNS interno: per la risoluzione dei nomi nel dominio Active Directory
- DNS esterno: gestito dal provider per la risoluzione pubblica del dominio
- DHCP: assegnazione automatica IP ai client
- Active Directory su Windows Server: gestione centralizzata utenti, gruppi, GPO
- Almeno due Domain Controller per ridondanza

**Sicurezza:**

Il traffico web è protetto tramite HTTPS/TLS. Le ACL del firewall limitano il traffico tra le zone. La rete interna è segmentata in VLAN con ACL sullo switch L3. Per mitigare gli attacchi di sniffing e MITM, tutto il traffico sensibile è cifrato. L'autenticazione degli utenti avviene tramite Active Directory con Kerberos (SSO) e, per gli accessi critici, MFA.

**Tolleranza ai guasti:**

Per garantire la continuità operativa: server e firewall in configurazione High Availability (active/standby), dischi in RAID 5, NAS per lo storage centralizzato e come destinazione backup locale. Si prevede una politica di backup con backup completo settimanale e backup incrementali giornalieri, replicati su cloud. Il piano di disaster recovery prevede un RPO di 24 ore e un RTO di 4 ore. Doppia connettività Internet tramite due ISP differenti con failover automatico. Gruppi di continuità (UPS) per la protezione dall'interruzione elettrica.

---

### Punto chiave dell'Esercizio 1

Lo studente aveva circa l'80% delle tecnologie corrette. Lacune principali: menzionare sempre il DNS, specificare sempre i nomi dei software (Apache, MySQL), separare sempre il web server (DMZ) dal database (zona interna), e menzionare sempre i certificati TLS con HTTPS. Le regole ACL devono indicare la direzione del traffico, non solo "blocca tutto tranne la 443."
