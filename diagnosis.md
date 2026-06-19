# Fase 1 — Diagnosi Rapida

## D1: DMZ e posizionamento del web server
**Valutazione: Quasi corretto.**
- Identificati correttamente: DMZ, firewall/ASA, ACL, separazione delle zone, livelli di fiducia
- Da migliorare:
  - Specificare le direzioni del flusso di traffico (Internet→DMZ consentito su porte specifiche come 443; Internet→LAN bloccato; DMZ→LAN limitato)
  - Usare il termine completo: **Access Control List**, non "Access List"

## D2: VLAN vs sottorete
**Valutazione: Parzialmente corretto.**
- Identificati correttamente: VLAN = L2 (MAC), sottorete = L3 (IP), le VLAN segmentano i domini di broadcast
- **Area debole identificata: relazione VLAN-sottorete**
  - NON sapevo che ogni VLAN tipicamente ha la propria sottorete (VLAN 10 → 192.168.10.0/24, ecc.)
  - NON avevo collegato che il routing inter-VLAN richiede uno switch L3/router, ed è lì che si applicano le ACL
  - Avevo detto erroneamente che le VLAN NON riguardano la sicurezza — invece SÌ (segmentazione = sicurezza)
- **Correzione chiave:** la VLAN separa (L2), la sottorete indirizza (L3), le ACL controllano (chi comunica con chi). All'esame, menzionarli sempre tutti e tre insieme.

## D2 approfondimento: 802.1Q / trunk / router-on-a-stick
- Conoscevo il termine 802.1Q e che è legato al router-on-a-stick
- NON sapevo che è lo standard generale di tagging VLAN per i link trunk (anche switch-switch)
- Appreso: access port (una VLAN, senza tag) vs trunk port (più VLAN, tag 802.1Q)
- Appreso: native VLAN = VLAN senza tag sul trunk (default VLAN 1)

## D3: Active Directory
**Valutazione: Parzialmente corretto.**
- Identificati correttamente: autenticazione centralizzata, credenziali uniche
- Troppo vago — bisogna menzionare Domain Controller, SSO, GPO
- **NON conoscevo i protocolli:** LDAP (interrogazioni della directory), Kerberos (autenticazione/SSO), DNS (AD dipende da esso)
- Frase chiave da ricordare: LDAP = gestire/interrogare, Kerberos = autenticare, DNS = localizzare

## D4: VPN client-to-site vs site-to-site
**Valutazione: No.**
- **Avevo detto erroneamente che HTTPS è una VPN client-to-site** — HTTPS cifra solo il traffico browser↔web server, NON dà accesso alla rete interna
- Correttamente detto che site-to-site è configurata sui router tra due sedi
- Detto erroneamente che la differenza riguarda i livelli OSI (applicazione vs IP) — entrambe possono usare IPsec
- **Correzione chiave:** la vera differenza è CHI si collega (un singolo utente vs due reti), COME (software client VPN vs configurazione router) e QUANDO (su richiesta vs sempre attiva)

## D5: Alta Disponibilità (High Availability)
**Valutazione: Parzialmente corretto.**
- Definita correttamente la HA come "quasi sempre disponibile"
- Pensavo solo al RAID — non sapevo elencare altre tecnologie di ridondanza
- **Da memorizzare la catena completa di ridondanza:** server HA, firewall HA, switch ridondanti, RAID, NAS/SAN, backup (locale+cloud), doppio ISP, UPS, disaster recovery

## D6: Wi-Fi + dispositivi mobili
**Valutazione: Non sapevo rispondere — argomento non ancora approfondito.**
- Avevo una vaga consapevolezza dalla preparazione della seconda simulazione
- Necessaria la spiegazione completa di: WPA2-Enterprise vs Personal, catena RADIUS → AD, MDM, separazione VLAN wireless, VLAN guest

---

## DIAGNOSI COMPLETATA — Riepilogo

### Aree deboli (in ordine di priorità)
1. **Distinzione VPN vs HTTPS — lacuna critica** (confuso HTTPS con VPN)
2. **Alta disponibilità — elenco completo delle tecnologie** (conoscevo solo RAID)
3. **Sicurezza Wi-Fi — WPA2-Enterprise / RADIUS / MDM** (argomento non approfondito)
4. **VPN client-to-site vs site-to-site** (confusa con HTTPS)
5. Relazione VLAN ↔ sottorete (non sapevo che si associano 1:1)
6. Protocolli di Active Directory (LDAP, Kerberos, DNS)
7. 802.1Q / trunk vs access port
8. Tipi di backup, NAS/SAN, disaster recovery (RPO/RTO)

### Aree forti
- Concetto e posizionamento della DMZ
- Ruolo del firewall/ACL e ragionamento sulla sicurezza basata su zone
- Ragionamento sui livelli di fiducia (Internet = non affidabile)
- Sa che AD serve per l'autenticazione centralizzata
- Sa che la VPN site-to-site collega due sedi tramite router
- Comprende il concetto di HA ("nessun singolo punto di guasto")
- Sa ragionare sugli scenari, ha solo bisogno di vocabolario e connessioni tra i concetti
