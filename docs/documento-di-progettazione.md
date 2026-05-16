# Documento di progettazione

**Progetto:** Statua di design da giardino con telecamera di sicurezza integrata
**Versione:** 0.1 — concept
**Data:** 2026-05-16

---

## 1. Panoramica

Il progetto consiste nel modificare un oggetto decorativo da giardino già esistente
in commercio — una statua in resina in stile graffiti/street-art (riferimento: bulldog
seduto multicolore con collare) — per integrarvi una telecamera di videosorveglianza
in modo discreto.

L'obiettivo non è la sorveglianza occulta di persone, ma realizzare un dispositivo di
sicurezza per la **propria proprietà** che:

- si integri esteticamente nell'arredo da giardino;
- sia poco riconoscibile come telecamera, così da **non essere individuato,
  manomesso o rubato** da un eventuale intruso (la discrezione ha funzione
  anti-manomissione);
- resista agli agenti atmosferici;
- sia conforme alla normativa privacy (vedi §10).

Telecamere di sorveglianza "camuffate" da oggetti decorativi (finte pietre, gnomi,
mangiatoie per uccelli, casette per uccelli) sono una categoria di prodotto già
esistente e commercializzata legalmente: questo progetto ne è una variante in stile
street-art.

---

## 2. Requisiti

### 2.1 Requisiti funzionali

| ID | Requisito |
|----|-----------|
| RF1 | Ripresa video a colori di giorno, almeno 1080p |
| RF2 | Visione notturna (illuminazione IR) |
| RF3 | Rilevamento del movimento con notifica |
| RF4 | Registrazione su memoria locale e/o accesso remoto via app |
| RF5 | Campo visivo ampio (≥ 100°) per compensare la posizione fissa |
| RF6 | Funzionamento continuo all'aperto |

### 2.2 Requisiti non funzionali

| ID | Requisito |
|----|-----------|
| RNF1 | Ottica non riconoscibile a colpo d'occhio dalla superficie esterna |
| RNF2 | Tenuta agli agenti atmosferici, obiettivo classe IP65 o superiore |
| RNF3 | Estetica originale della statua preservata (nessuna alterazione visibile della verniciatura) |
| RNF4 | Accesso interno per manutenzione (scheda SD, batteria, cablaggio) |
| RNF5 | Conformità a GDPR e normativa italiana sulla videosorveglianza |
| RNF6 | Sicurezza informatica del dispositivo (vedi §11) |

---

## 3. Scelta dell'oggetto base

### 3.1 Caratteristiche dell'oggetto di riferimento

La statua di riferimento è un bulldog inglese seduto, decorazione in stile graffiti.
Caratteristiche tipiche di questi prodotti in commercio:

- **Materiale:** resina/poliresina (polyresin). Facile da forare e lavorare, già
  usata per oggetti da esterno.
- **Struttura:** generalmente **cava** all'interno, con base aperta o incassata.
- **Dimensioni tipiche:** altezza 25–40 cm.
- **Elementi utili al progetto:** occhi scuri e lucidi, collare con campanellino,
  naso ampio e scuro.

### 3.2 Criteri di selezione

Nello scegliere l'esemplare concreto da acquistare verificare:

1. **Cavità interna sufficiente** ad alloggiare modulo, batteria/alimentatore e
   cablaggi (testa + torso).
2. **Spessore della parete in resina** uniforme e lavorabile (indicativamente
   3–6 mm): abbastanza sottile da forare facilmente, abbastanza spessa da reggere
   il fissaggio interno.
3. **Occhi di diametro adeguato** (≥ 12 mm) e di colore scuro/lucido: la zona
   scura maschera otticamente l'obiettivo.
4. **Base ampia e piatta** o già aperta, per ricavare lo sportello di accesso.
5. **Indicato per esterni** (resina trattata anti-UV) per limitare lo scolorimento
   della verniciatura.

> **Nota:** acquistare due esemplari identici se possibile — uno serve da "banco di
> prova" per le lavorazioni di foratura prima di intervenire sull'esemplare definitivo.

---

## 4. Analisi del posizionamento della telecamera

L'ottica va collocata dove (a) sia poco visibile, (b) abbia un buon campo visivo,
(c) la lavorazione meccanica sia agevole. Le opzioni valutate:

### 4.1 Occhi — *opzione consigliata per l'ottica principale*

- **Pro:** gli occhi sono già scuri e lucidi: un foro di 3–4 mm dietro l'occhio è
  praticamente invisibile. Sono rivolti in avanti e leggermente verso l'alto →
  buona inquadratura di chi si avvicina. Posizione in altezza.
- **Contro:** apertura piccola → impone un'ottica miniaturizzata (lente su
  cavo flessibile, "pinhole").
- **Soluzione a due occhi:** un occhio ospita l'**obiettivo**, l'altro
  l'**illuminatore IR** per la visione notturna (simmetria mantenuta).

### 4.2 Campanellino / medaglietta del collare — *opzione per ottica secondaria o esca*

- **Pro:** elemento già presente e plausibile, a un'altezza diversa dagli occhi.
- **Contro:** il campanellino pendente può oscillare → instabile. Meglio sfruttare
  la **fibbia o la medaglietta fissa** del collare.
- **Uso:** posizione per una seconda ottica grandangolare oppure per un sensore PIR.

### 4.3 Naso / narici

- **Pro:** narici già forate naturalmente, zona scura.
- **Contro:** orientamento verso il basso → campo visivo ravvicinato al suolo.
- **Uso:** alternativa per un'inquadratura a copertura ravvicinata (es. soglia/ingresso).

### 4.4 Bocca leggermente aperta

- Adatta come passaggio per un **microfono**, se si decide di registrare audio.
  L'audio ha però vincoli legali più stringenti (vedi §10) — valutare se disabilitarlo.

### 4.5 Base / fronte della base

- Posizione bassa, campo visivo radente. Meno indicata per riconoscere i volti.

### 4.6 Configurazione consigliata

```
        [ Occhio sinistro ]            [ Occhio destro ]
        Obiettivo principale            Illuminatore IR 940 nm
        (lente su cavo flessibile)      (visione notturna)

        [ Collare / medaglietta ]
        Sensore PIR opzionale  oppure  seconda ottica grandangolare

        [ Torso — cavità interna ]
        Corpo del modulo, scheda, alimentazione, archiviazione

        [ Base ]
        Sportello di accesso sigillato + ingresso cavo
```

**FOV e collocazione:** usare un obiettivo grandangolare (~100–120°) per
compensare la posizione fissa. Posizionare la statua in modo che gli occhi siano
indicativamente a 1–1,5 m da terra (es. su un muretto, un pilastrino o una
fioriera rialzata) e rivolti verso l'area da sorvegliare.

---

## 5. Architettura del sistema e componenti

### 5.1 Due approcci possibili

| | **A. Modulo commerciale pronto** | **B. Soluzione DIY** |
|--|----------------------------------|----------------------|
| Base | Mini telecamera Wi-Fi con lente su cavo flessibile | ESP32-CAM o Raspberry Pi Zero 2 W + modulo camera |
| Pro | Rapido, app e notifiche già pronte, affidabile, firmware mantenuto | Massimo controllo, personalizzabile, nessun cloud di terzi obbligatorio |
| Contro | Dipendenza dal cloud/app del produttore | Richiede sviluppo firmware, configurazione di rete, più lavoro |
| Consigliato per | Prima realizzazione, affidabilità | Chi vuole controllo totale e archiviazione 100% locale |

Per la lente nell'occhio è ideale un modulo con **ottica separata dal corpo su cavo
flessibile** ("lens-on-cable" / pinhole): la piccola lente sta nell'occhio, il corpo
del modulo nel torso.

### 5.2 Componenti consigliati (lista indicativa)

| Componente | Funzione | Note |
|------------|----------|------|
| Modulo telecamera 1080p+ con lente su cavo | Ripresa video | Lente ø ~2–4 mm, FOV ampio |
| Illuminatore IR **940 nm** | Visione notturna | 940 nm = nessun bagliore rosso visibile → resta nascosto |
| Sensore PIR (opzionale) | Trigger movimento a basso consumo | In alternativa: motion detection software |
| MicroSD (es. 64–256 GB, classe endurance) | Archiviazione locale | Le schede "high endurance" reggono la riscrittura continua |
| Alimentazione (vedi §7) | — | Cavo a bassa tensione o batteria + pannello solare |
| Staffa interna (stampa 3D o schiuma sagomata) | Allinea e tiene fermo il modulo | Allinea la lente al foro dell'occhio |
| Guarnizioni / O-ring / pressacavo | Tenuta stagna | Sportello base e ingresso cavo |
| Finestrino ottico (vetrino o acrilico nero) | Protegge la lente, mimetizza | Lucido scuro, a filo dell'occhio |
| Bustine di gel di silice | Controllo umidità interna | Da sostituire periodicamente |

---

## 6. Integrazione meccanica e impermeabilizzazione

### 6.1 Lavorazione dell'occhio

1. Lavorare **dall'interno** della cavità: non toccare la superficie esterna dipinta.
2. Lasciare un guscio sottile in corrispondenza dell'occhio, poi praticare un foro
   centrato di **3–4 mm**.
3. Inserire la lente a filo del foro; l'area scura/lucida circostante la maschera.
4. Sigillare il perimetro della lente con resina epossidica trasparente, oppure
   applicare un **vetrino/disco in acrilico nero lucido** che fa anche da
   finestrino ottico e ripristina l'aspetto dell'occhio.

### 6.2 Foro per l'illuminatore IR

La resina attenua l'infrarosso: prevedere una piccola apertura dedicata dietro
l'altro occhio (stessa lavorazione). Usare LED **940 nm** per evitare il
bagliore rosso visibile dei 850 nm.

### 6.3 Fissaggio interno

Realizzare una staffa (stampa 3D o schiuma rigida sagomata) incollata nella cavità
che tenga fermo il corpo del modulo e mantenga la lente allineata al foro.
Prevedere un minimo smorzamento delle vibrazioni.

### 6.4 Sportello di accesso

Sulla base (zona piatta, non visibile): se la statua è già aperta sul fondo,
sfruttare l'apertura; altrimenti ritagliare uno sportello. Chiudere con una piastra
avvitata e **guarnizione/O-ring**. Serve per scheda SD, batteria e cablaggi.

### 6.5 Tenuta agli agenti atmosferici

- Obiettivo: classe **IP65** o superiore per l'assieme.
- Sigillare: foro lente, foro IR, sportello base, ingresso cavo (pressacavo/grommet).
- Inserire gel di silice nella cavità; prevedere un piccolo foro di drenaggio
  schermato sul punto più basso per evitare ristagni di condensa.
- Tenere l'elettronica sollevata dal fondo della base.

---

## 7. Alimentazione

| Opzione | Descrizione | Pro / Contro |
|---------|-------------|--------------|
| **Cavo a bassa tensione** (consigliata) | Cavo 5 V/12 V dalla base, interrato in guaina/corrugato fino a un alimentatore al coperto | + Affidabile, nessuna manutenzione · − Richiede posa del cavo |
| **Batteria + pannello solare** | Batteria ricaricabile interna, pannello solare esterno | + Nessun cavo · − Pannello difficile da nascondere; conviene registrazione su trigger PIR per risparmiare energia |
| **Solo batteria** | Batteria da ricaricare periodicamente | + Installazione semplice · − Autonomia limitata, manutenzione frequente |

**Raccomandazione:** cavo a bassa tensione come soluzione primaria. Se il cavo non
è praticabile, batteria + pannello solare con registrazione attivata dal movimento.

---

## 8. Connettività, archiviazione e software

- **Connettività:** Wi-Fi verso la rete domestica. Verificare la copertura del
  segnale nel punto di installazione in giardino (eventuale ripetitore/outdoor AP).
- **Archiviazione:** microSD locale come base; in opzione NVR domestico o cloud.
  Preferire l'archiviazione **locale** per privacy e per non dipendere da terzi.
- **Funzioni software:** rilevamento del movimento, notifiche, registrazione
  ciclica, zone di privacy mascherate (vedi §10), gestione della ritenzione dati.

---

## 9. Integrazione estetica

- **Non alterare la verniciatura esterna:** tutte le lavorazioni dall'interno.
- **Occhi:** sfruttare il nero lucido già presente; il finestrino in acrilico nero
  ripristina riflesso e profondità dell'occhio.
- **Simmetria:** obiettivo in un occhio, illuminatore IR nell'altro → i due occhi
  restano uguali a vista.
- **Ritocchi:** se servono piccoli ritocchi di vernice, usare colori acrilici per
  esterni coerenti con il motivo graffiti e fissare con vernice trasparente
  protettiva anti-UV.
- **Occhio "esca":** se si usa una sola ottica, l'altro occhio può ospitare un
  semplice duomo nero non funzionale, per mantenere la simmetria.

---

## 10. Conformità legale e privacy

> Questa sezione è parte integrante del progetto. Il dispositivo va progettato e
> installato per essere conforme fin dall'inizio (*privacy by design*).
> Le indicazioni che seguono non sostituiscono una consulenza legale.

### 10.1 Principi

- La videosorveglianza della **propria proprietà privata** è lecita.
- L'**esenzione per uso domestico** del GDPR si applica solo a un trattamento
  strettamente personale che **non riprende spazi pubblici né proprietà altrui**.
  Se l'inquadratura va oltre, si applicano gli obblighi pieni del GDPR.

### 10.2 Regole di progetto e installazione

1. **Inquadratura limitata alla propria proprietà.** Orientare la telecamera per
   escludere strada, marciapiede, suolo pubblico e proprietà dei vicini.
2. **Zone di privacy.** Usare le maschere software per oscurare eventuali porzioni
   non di propria pertinenza che restassero nel campo visivo.
3. **Cartellonistica.** Esporre l'apposito cartello informativo di area
   videosorvegliata quando richiesto.
4. **Audio.** La registrazione audio ha vincoli più stringenti del video:
   valutare se **disabilitarla**.
5. **Ritenzione dei dati.** Conservare le registrazioni per il tempo minimo
   necessario e poi cancellarle automaticamente.
6. **Accesso.** Limitare e proteggere l'accesso alle registrazioni (vedi §11).

### 10.3 Usi non ammessi

Il progetto **non** deve essere usato per:

- riprendere persone a loro insaputa in luoghi con aspettativa di privacy
  (interni abitativi, bagni, camere, immobili in affitto, B&B);
- sorvegliare proprietà o spazi non propri;
- collocare il dispositivo su proprietà altrui.

Questi usi sono illeciti e fuori dall'ambito del progetto.

---

## 11. Sicurezza informatica del dispositivo

Una telecamera connessa è essa stessa una superficie d'attacco. Misure minime:

- Cambiare le **credenziali di default**; usare password robuste.
- Mantenere il **firmware aggiornato**.
- Isolare la telecamera su una **rete/VLAN guest**, separata dai dispositivi
  principali.
- Disabilitare servizi e porte non necessari (es. UPnP, accessi P2P non usati).
- Cifrare la microSD se supportato; proteggere l'accesso all'app/NVR.
- Preferire l'archiviazione locale a servizi cloud poco affidabili.

---

## 12. Stima dei costi (indicativa)

| Voce | Fascia indicativa |
|------|-------------------|
| Statua in resina (oggetto base) | € 20 – 60 |
| Modulo telecamera + lente su cavo / scheda DIY | € 25 – 80 |
| Illuminatore IR + sensore PIR | € 5 – 20 |
| MicroSD high endurance | € 10 – 30 |
| Alimentazione (cavo + alimentatore *oppure* batteria + pannello) | € 15 – 60 |
| Materiali di consumo (staffa, guarnizioni, resina, viti, gel silice) | € 10 – 25 |
| **Totale indicativo** | **€ 85 – 275** |

Acquistare un secondo esemplare della statua per le prove di foratura aggiunge il
costo della sola statua.

---

## 13. Prossimi passi

1. Selezionare e acquistare l'esemplare concreto della statua; verificare cavità
   interna e spessore della parete.
2. Scegliere l'approccio del sistema (A modulo commerciale / B DIY) e definire la
   distinta materiali (BOM) definitiva.
3. Prototipare la foratura dell'occhio sull'esemplare di prova.
4. Progettare la staffa interna di fissaggio.
5. Definire alimentazione e posa dei cavi in base al punto di installazione.
6. Assemblaggio, sigillatura e test di tenuta (IP).
7. Configurazione software, zone di privacy, test sul campo.
8. Verifica finale di conformità privacy e installazione della cartellonistica.

---

## Appendice — Glossario

- **Poliresina:** materiale plastico di colata usato per statue decorative.
- **Pinhole / lens-on-cable:** ottica miniaturizzata separata dal corpo del modulo,
  collegata da un cavo flessibile.
- **PIR:** sensore a infrarossi passivo per il rilevamento del movimento.
- **IR 940 nm:** infrarosso senza bagliore rosso visibile, adatto a illuminatori
  che devono restare non individuabili.
- **IP65:** grado di protezione (tenuta a polvere e getti d'acqua).
- **Zone di privacy:** maschere software che oscurano porzioni dell'inquadratura.
