---
name: mag-brief
description: Raccoglie il brief del Metodo M.A.G. di FlowSharp e prepara la cartella di un progetto nuovo, dopo il controllo organizzazione.
version: 0.2.0
---

# mag-brief

Leggi `${CLAUDE_PLUGIN_ROOT}/method/mag-protocol.md` prima di procedere. I file method/ citati qui sono relativi a `${CLAUDE_PLUGIN_ROOT}`.

## Brief e cartella
Leggi method/brief.md, method/role-profiles.md e method/project-files.md. Esegui il passo 0 prima di creare alcunché.

Prima domanda esatta: «Sei un consulente MAG, un FlowSharp Integration Partner o il cliente utilizzatore?». Scrivi autore_ruolo (consulente, partner, cliente) e applica quel linguaggio/profondità per tutta la sessione. Consulente/partner: evidenze da validare dal responsabile. Poni le sette domande numerate con risposta suggerita del brief, senza aggiungerne altre nel giro.

Crea la cartella locale mag-<cliente>-<processo>/ dai 14 template, con ragione sociale, ruoli, nome connessione e organizzazione verificata, mai la chiave. Scrivi mag-brief.md con bisogno, perimetro, sponsor, responsabile, vincoli e punto d'ingresso assessment/richiesta specifica.

Verifica → crea con requestId → registra: cerca in flowsharp-objects.md e verifica per id con `list_library` scope mag_projects e cartelle discendenti. Se assente ma già registrata segnala e chiedi, non ricrearla. Prenota nel registro la requestId stabile prima della chiamata; dopo timeout ripeti stessi argomenti e stessa requestId. Con ruolo e scope ammessi usa `create_library_folder` per <progetto> senza parentId (radice di sistema), poi per fonti sotto parentId del progetto; registra gli id reali. Proponi `upload_library_document` per mag-brief.md, con filename, contentType, sizeBytes, contentBase64 e slug <progetto>-mag-brief; rispetta 6 MiB byte/8 MiB base64. Se una versione esiste usa documentId verificato, mai un nuovo documento arbitrario. Registra ogni oggetto, anche cartelle e documenti, in flowsharp-objects.md.

Senza permessi, tool o feature lascia locale, comunica chi può caricare, annota mag-log.md: nessun ripiego. Senza file system applica la sezione dedicata del protocollo.
