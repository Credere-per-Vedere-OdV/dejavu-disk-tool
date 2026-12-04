# Diagnostica dischi indipendente — protocollo FOG / Linux Mint / Windows 11

Stato: **proposta in sviluppo (0.6.1-beta)**, non ancora integrata o collaudata su hardware fisico.

## Obiettivo

Consentire a un operatore di verificare un disco **senza cancellarlo**, tanto su:
- Linux Mint 22.x (compresa 22.3);
- Windows 11;
- FOG/FOS via avvio PXE, per i test equivalenti supportati dalla versione installata.

La diagnostica è un'operazione **autonoma**: l'operatore sceglie quali controlli eseguire. Non deve essere prerequisito della cancellazione; la diagnostica non deve mai avviare operazioni distruttive.

## Controlli

| Controllo | Implementazione prevista | Limiti |
| --- | --- | --- |
| Inventario dischi | `lsblk` su Linux, `Get-Disk` su Windows | Controllare identità disco immediatamente prima dei test |
| SMART e attributi | smartmontools/`smartctl -j -a` | Alcune docking USB non espongono SAT/SMART |
| SMART short self-test | `smartctl -t short` e verifica successiva log | **Avviato non significa concluso o superato** |
| SMART extended self-test | `smartctl -t long` con successiva verifica | Il firmware può impiegare ore |
| Scansione superficie | Lettura fisica sequenziale **in sola lettura** | Non equivale a test distruttivi; dischi occupati/USB possono non consentirla |
| Esportazione | JSON strutturato e PDF | Archiviare localmente, non pubblicare seriali/log |

Sulla versione GitHub corrente, **0.5.7-beta Windows**, l'opzione `--diagnostics` produce principalmente inventario/JSON: non deve essere confusa con questi test di salute e superficie.

## Principi di sicurezza

1. **Non modificare** il motore di cancellazione esistente durante l'integrazione.
2. Non usare `badblocks -w`, `dd` in scrittura, formattazione, `blkdiscard`, `diskpart clean`, ATA SECURITY ERASE, TRIM o altri comandi distruttivi per diagnosticare.
3. Per la superficie aprire il disco fisico esclusivamente in lettura; in caso di permessi mancanti o blocco del controller interrompere, non tentare dismount o scritture.
4. Per SMART e scansione richiedere privilegi adeguati ma **mai** promuovere automaticamente un test incompleto a esito positivo.
5. Confrontare identificativo, capacità e seriale (se disponibile) prima di test potenzialmente lunghi; un adattatore USB può riportare un seriale generico.
6. La lettura completa può stressare un disco in cedimento: non eseguirla prima di aver recuperato dati importanti.

## Esiti normalizzati

- `CRITICITA`: guasto SMART esplicito, autotest fallito o errore di lettura rilevato.
- `DA_VERIFICARE`: attributi SMART anomali anche con health PASSED.
- `NESSUNA_CRITICITA_RILEVATA`: test realmente eseguiti senza anomalie significative; **non è una garanzia di affidabilità futura**.
- `IN_ATTESA_AUTOTEST`: autotest firmware ancora in corso, non concluso o non verificato.
- `VERIFICA_PARZIALE` / `NON_VERIFICABILE`: SMART, interfaccia o controller non supportano il controllo.
- `NON_COMPLETA`: operazione interrotta o fallita tecnicamente.

## Sequenza di integrazione

1. Mantenere il motore di cancellazione Windows e i suoi test di regressione invariati.
2. Importare il modulo diagnostico cross-platform come pacchetto isolato.
3. Avvio separato `Diagnostica dischi` in Linux Mint e Windows 11.
4. Aggiungere una voce/pulsante indipendente alla GUI principale soltanto dopo i test di regressione.
5. Verificare su docking USB Sabrent (HDD e SSD) il recupero del SMART e i blocchi di lettura.
6. Confrontare su un disco campione gli output con la versione FOG/FOS realmente presente nel laboratorio.
7. Approvare il rilascio solo dopo prove reali su Windows 11 e Mint 22.x e revisione della sicurezza.

## Stato repository

Alla data di preparazione, il ramo `main` contiene la versione Windows 0.5.7-beta, mentre l'ultima versione Linux Mint 0.6.0-beta è stata distribuita separatamente. Non sostituire i sorgenti della 0.6.0 con quelli di `main`.

Questo documento è un **piano di implementazione**, non una dichiarazione di completamento dei controlli o di equivalenza clinica/tecnica certificata con FOG.
