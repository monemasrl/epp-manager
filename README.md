# EPP Manager

> 🚧 **Coming soon.** Il codice non è ancora qui: arriverà in questo repository con la prima versione pubblica.
> *The code is not here yet: it will land in this repository with the first public release.*

EPP Manager gestisce domini `.it` e contatti sul server EPP del Registro .it (NIC), via HTTPS. È pensato per i registrar che
vogliono lavorare dal terminale, sul proprio computer o su un server.

## Che cosa comprende

- **Una CLI, `epp-manager`:** creare, modificare, trasferire, cancellare e ripristinare domini; gestire i contatti; leggere i
  messaggi del NIC.
- **Un'interfaccia a tutto schermo** nel terminale, per consultare i dati e fare le stesse operazioni da menù e finestre.
- **Un archivio locale** di domini, contatti e messaggi, su SQLite o PostgreSQL, con dump e ripristino.
- **DNSSEC:** record DS al NIC, e attivazione guidata per le zone su Cloudflare e ClouDNS.
- **Un forward proxy** facoltativo, con certificati client (mTLS), per raggiungere il NIC da un indirizzo IP autorizzato.
- **Una libreria TypeScript,** su cui si basa la CLI.

I comandi sono in inglese, i messaggi del programma in italiano.

## Quando sarà disponibile

Dopo le prove sull'ambiente di test del NIC. I pacchetti npm si chiameranno `@monema/epp` (libreria) e `@monema/epp-cli` (CLI).
Finché questo avviso è qui, non sono ancora pubblicati.

## Avvertenze

- È un progetto indipendente di Monema S.r.l.: non è un prodotto ufficiale del Registro .it, di Cloudflare o di ClouDNS.
- Per usarlo servono le credenziali EPP di un registrar accreditato presso il Registro .it.
- Alcune operazioni, come registrare o ripristinare un dominio, sono a pagamento.

## In English

EPP Manager is a command-line tool, a full-screen terminal interface and a TypeScript library for `.it` registrars. It manages
domains, contacts, registry messages and DNSSEC over EPP (HTTPS), and keeps a local copy of the data in SQLite or PostgreSQL.
Program messages are in Italian. This is an independent project, not affiliated with Registro .it.

## Licenza

[MIT](LICENSE), © 2025 Monema S.r.l. Si può usare, modificare e distribuire, anche in prodotti commerciali, mantenendo
l'avviso di copyright e il testo della licenza. Il software è fornito senza garanzie.
