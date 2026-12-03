# ziekenhuis-demo-cisco — Observability & Cybersecurity voor een Nederlands ziekenhuis (Cisco-variant)

Splunk-app (Splunk Enterprise 10, single server) die de use-cases uit het document
*"Observability & Cybersecurity — Top 10 use-cases, ketenafhankelijkheden en MBO-ketenmonitoring"*
demonstreert voor het **fictieve Ziekenhuis Hollandse Waard (HWZ)**. De data wordt door de app zelf gegenereerd.

Deze variant is gelijk aan `ziekenhuis-demo`, met de firewall- en VPN-data van **Cisco Secure Firewall Threat Defense (FTD)**,
beheerd via Cisco Secure Firewall Management Center (FMC), in plaats van Palo Alto:

| Was (Palo Alto) | Nu (Cisco) | FTD-syslog |
|---|---|---|
| Traffic log | Connection events (toegestaan = einde verbinding, geblokkeerd = begin) | `%FTD-1-430003`, `%FTD-1-430002` |
| Threat log | Intrusion events (Snort 3, IPS-policy *HWZ-IPS-Balanced*) | `%FTD-1-430001` |
| GlobalProtect VPN | Remote-access VPN met Cisco Secure Client (`vpn01`) | `%FTD-6-113039`, `%FTD-4-722051`, `%FTD-4-113019` |

Velden worden uitgelezen met de native FTD-namen (`SrcIP`, `DstIP`, `IngressZone`, `EgressZone`, `AccessControlRuleAction`,
`AccessControlRuleName`, `InitiatorBytes`, `ResponderBytes`, `ApplicationProtocol`, `WebApplication`, `Message`, `Classification`,
`Priority`, `InlineResult`, `message_id`; VPN: `user`, `vpn_group`, `src_ip`, `assigned_ip`, `reason`). In het ransomwarescenario
detecteert Snort het Cobalt Strike-C2-verkeer, maar de regel staat op *Would block* (detectiemodus): een herkenbaar gesprek over IPS-tuning.

**Naast `ziekenhuis-demo` te installeren**: deze app gebruikt eigen indexen (`zkhc_*`), een eigen spoolmap en eigen state.

## Installatie

1. *Apps → Manage Apps → Install app from file* → `ziekenhuis-demo-cisco.tgz` (of uitpakken in `$SPLUNK_HOME/etc/apps/`).
2. Herstart Splunk. De app maakt zelf de indexen aan: `zkhc_app`, `zkhc_zorg`, `zkhc_int`, `zkhc_sec`, `zkhc_infra` (events) en `zkhc_metrics` (metrics).
3. Binnen 1 minuut start de datagenerator. De eerste run maakt **7 dagen historie** (~1 miljoen events, ~175 MB, circa 15 s rekentijd); het inlezen duurt daarna enkele minuten. Vanaf dan komt er elke minuut nieuwe data bij (~25 MB/dag).
4. Open de app: **Ziekenhuis Demo (Cisco)**. Startpagina = `zkh_start`.

Geen extra add-ons nodig. Alle sourcetypes hebben het voorvoegsel `zkh:` en botsen dus niet met Splunk TA's (Cisco Security Cloud, Windows, Defender, …).

> Licentie: de backfill indexeert in één keer ~175 MB. Dat past binnen een trial- of developerlicentie (500 MB/dag).
> Minder nodig? Zet `ZKH_BACKFILL_DAYS` of `ZKH_SCALE` als omgevingsvariabele van splunkd vóór de eerste start, of gebruik de CLI-opties hieronder.

## Inhoud

| Dashboard | Publiek | Inhoud |
|---|---|---|
| Start | iedereen | Overzicht, live KPI per use-case, gelaagd model, recente incidenten |
| UC01–UC10 (Techniek) | IT Operations, SOC/CISO, functioneel beheer | De 10 Observability- en Cybersecurity-use-cases, met ketenkaarten, oorzaakanalyse en ITSM-incidenten als annotaties |
| Bestuur & MBO-ketens | RvB, zorgmanagement | 10 MBO-indicatoren tegen norm, SLA-niveaus (technical → business), incidenten met zorgimpact, compliance (NEN 7510/7512/7513, NIS2) |
| Patiëntenlogistiek | zorgmanagement | ADT/opname, bedden- en capaciteitsmanagement, SEH-instroom, OK-programma |
| Acute zorg & bewaking | medisch/verpleegkundig management | IC-/patiëntbewaking, alarmdoorgifte, verpleegoproep, bloedtransfusie, pathologie, telefonie |
| Patiënt & ketenpartners | management | Patiëntenportaal, telezorg, ZorgDomein-verwijzingen, ontslagbrieven, LSP |
| Bedrijfsvoering | management | HR/Finance/ERP, gebouwbeheer en energie, leveranciers- en cloudketen |
| Demo-regie | presentator | Generatorstatus, scenario-overzicht, scenario's live starten |

Vier geplande demo-alerts (ransomware op zorgkritieke systemen, NEN 7513-inzage, vastlopende medicatieketen, verlopende certificaten) zijn zichtbaar onder *Activity → Triggered Alerts*.

## De data

De generator (`bin/zkh_run.py`, alleen Python-standaardbibliotheek) simuleert minuut voor minuut:

- **Zorgketens** met gedeelde sleutels: medicatieorders (`order_id` van HiX via Cloverleaf/HL7 naar AIS, Omnicell, eTDR en terug), lab, radiologie (accession, DICOM), pathologie, bloedtransfusie, ADT met HL7-fan-out, OK-programma, bedbezetting.
- **Systemen**: HiX, Citrix, SQL, Pure Storage, Cloverleaf, API gateway, Sectra RIS/PACS/VNA, GLIMS + middleware, Philips PIC iX, Ascom, telefonie, MijnHWZ (DigiD), Pexip, ZorgDomein/ZorgMail/LSP, AFAS/Unit4/Ultimo, Priva/Nedap/UPS.
- **Security**: Entra ID, AD-events, Imprivata, CyberArk, Defender (alerts/processen/bestanden), Cisco Secure Firewall (connection, intrusion en RA-VPN), DNS/DHCP, NEN 7513-audit, Tenable, Claroty.
- **Metrics** (`zkhc_metrics`): CPU/geheugen, SAN-latentie, DB-wachttijd, HL7-wachtrijen, netwerkbenutting, Wi-Fi-clients, energie, temperatuur, UPS, opslag.
- **CMDB** (`lookups/zkh_cmdb.csv`): host → applicatie, zorgketen(s), criticaliteit, leverancier. Hiermee worden technische signalen aan zorgketens gekoppeld.

Dag-/nachtritme, medicatierondes, poli-uren en weekenden zitten in de simulatie. Alle personen, patiënten, IP-adressen en domeinen zijn fictief. Aanvallers gebruiken documentatie-IP-reeksen (RFC 5737).

## Incidentscenario's

In de historie (relatief aan het installatiemoment) zitten 9 scenario's die doorwerken in de zorgketens:

| Scenario | Wat je ziet |
|---|---|
| `opslag_latentie` | SAN-controllerfout → SQL-wachttijd → HiX traag → opnames en OK-starts vertraagd |
| `certificaat_hl7_lab` | Verlopen TLS-cert Cloverleaf↔GLIMS → HL7 in wachtrij → lab-doorlooptijd omhoog |
| `backup_hersteltest` | Volle repository → HiX-DB-back-up mislukt, hersteltest boven RTO, DR-lag |
| `pacs_dicom_ct` | CRC-fouten switchpoort → DICOM C-STORE faalt → beelden te laat, OK wacht op beelden |
| `onbekend_iot_apparaat` | Raspberry Pi in medisch VLAN, scant infuuspompen, probeert naar internet |
| `inzage_zonder_relatie` | Medewerker opent 's avonds 38 dossiers buiten de eigen afdeling, waaronder VIP's |
| `leverancier_storing` | ZorgDomein down, DigiD verstoord → verwijzingen gebufferd, portaal-login faalt |
| `wifi_vleugel_b` | PoE-voedingsfout → Wi-Fi vleugel B uit → alarmen/oproepen escaleren, telemetrie weg |
| `ransomware` | MFA-fatigue → VPN → RDP → Kerberoasting → PsExec → C2 → exfiltratie → poging back-ups te wissen (geblokkeerd) → versleuteling fileserver + apotheeksysteem → medicatieketen in downtime (override) → isolatie → herstel uit immutable back-up |

**Live starten** (verschijnt binnen 1 minuut):
- Demo-regie-dashboard → klik een scenario (start het rapport *Demo - start scenario …*), of
- CLI: `$SPLUNK_HOME/bin/splunk cmd python3 $SPLUNK_HOME/etc/apps/ziekenhuis-demo-cisco/bin/zkh_run.py --trigger ransomware`
  (`--list` toont alle scenario's, `--delay-min 5` start over 5 minuten).

## Demo opnieuw beginnen

```
$SPLUNK_HOME/bin/splunk stop
$SPLUNK_HOME/bin/splunk clean eventdata -index zkhc_app -f   # idem zkhc_zorg zkhc_int zkhc_sec zkhc_infra zkhc_metrics
$SPLUNK_HOME/bin/splunk cmd python3 $SPLUNK_HOME/etc/apps/ziekenhuis-demo-cisco/bin/zkh_run.py --reset
$SPLUNK_HOME/bin/splunk start
```
Daarna wordt opnieuw 7 dagen historie gegenereerd, met de scenario's relatief aan het nieuwe moment.

## Techniek

- Scripted input `bin/zkh_run.py` (elke 60 s) schrijft bestanden naar `$SPLUNK_HOME/var/spool/ziekenhuis-demo-cisco/<sourcetype>/`. `[batch://]`-inputs lezen ze in en verwijderen ze (sinkhole).
- State: `$SPLUNK_HOME/var/lib/ziekenhuis-demo-cisco/state.json`. Na een periode uit staan, vult de generator maximaal 3 dagen aan.
- Testen buiten Splunk: `python3 bin/zkh_run.py --out /tmp/spool --state /tmp/state.json --backfill-days 1`.
- Dashboards: Dashboard Studio (absolute layout), technisch = donker thema, zorg/bestuur = licht thema.
