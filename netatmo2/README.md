# Sdomotica per LivingNow Smart

![Supports aarch64 Architecture][aarch64-shield] ![Home Assistant][ha-shield] ![License][license-shield]

> 🇮🇹 **Italiano** — la versione in **inglese** è più avanti in questa pagina: [English ⬇](#sdomotica-for-livingnow-smart)

> **La LivingNow Smart in Home Assistant, senza aspettare il polling.**
> Sdomotica collega l'impianto BTicino / Legrand **LivingNow Smart** a Home Assistant e mantiene allineati l'app **Control** e la dashboard **in tempo reale**, in entrambe le direzioni. In più espone tre funzioni che l'integrazione nativa non gestisce: il **controllo dei condizionatori**, il **sensore esterno wireless 3588WC** e la **data e ora di fine** del controllo manuale della temperatura.

> ℹ️ **Questa versione copre esclusivamente LivingNow Smart.** Smarther2 e gli altri prodotti Netatmo non sono ancora gestiti.

![Sdomotica LivingNow][scs1]

---

## In sintesi

- ⚡ **Tempo reale, non polling** — gli stati arrivano dal canale push dell'app Control: quello che cambia nell'impianto si vede in Home Assistant dopo circa un secondo, senza ricaricare la pagina e senza attendere il ciclo di aggiornamento.
- 🔁 **Bidirezionale** — comandi da Home Assistant arrivano all'impianto, comandi dall'app Control arrivano in Home Assistant. Le due interfacce restano sempre allineate.
- ❄️ **Controllo condizionatori** — entità `climate` completa per i Netatmo AC Controller: accensione, modalità, setpoint, ventilazione e preset. *(Solo Sdomotica)*
- 🌤️ **Sensore esterno wireless 3588WC** — temperatura, umidità, luminosità e batteria del sensore BTicino, in tempo reale. *(Solo Sdomotica)*
- 🕒 **Data e ora di fine del controllo manuale** — imposti "riscalda fino alle 23:00" da Home Assistant e l'app Control mostra lo stesso orario. *(Solo Sdomotica)*
- 🪟 **Tilt delle lamelle** — tapparelle LivingNow Smart con inclinazione delle lamelle, oltre a posizione, apertura e chiusura.
- 👤 **Account dedicato consigliato** — un utente ospite creato apposta per l'integrazione, così l'app Control resta utilizzabile.

---

## Quello che l'integrazione nativa non fa

L'integrazione **Netatmo** di Home Assistant copre già una parte dell'impianto: luci, prese e dimmer Legrand/BTicino, oltre ai prodotti Netatmo. Quello che manca è tutto il resto — ed è esattamente il motivo per cui esiste Sdomotica.

| Funzione | Integrazione nativa Netatmo | Sdomotica |
|---|---|---|
| **Aggiornamento dello stato** | Cloud polling: gli stati arrivano al ciclo di aggiornamento; per gli eventi istantanei serve un webhook, quindi Home Assistant raggiungibile da Internet sulla porta 443 | Canale push dell'app Control su connessione in uscita: nessun webhook, nessuna porta da aprire, aggiornamenti in circa un secondo |
| **Controllo condizionatori** (Netatmo AC Controller) | Non gestito | Entità `climate` completa: on/off, caldo/freddo/auto, setpoint 17–30 °C con step 0,5 °C, ventilazione, preset |
| **Sensore esterno wireless 3588WC** | Non esposto | Temperatura esterna, umidità, luminosità e batteria, aggiornati in push |
| **Data e ora di fine del controllo manuale** | Non impostabile | Scheda **Termo End Time** con data e ora, sincronizzata con l'app Control |
| **Tilt delle lamelle delle tapparelle** | Non esposto | Cinque posizioni di inclinazione (0°–90°), bidirezionale |

---

## Il tempo reale, davvero

L'integrazione nativa è classificata come *cloud polling*: Home Assistant interroga il cloud a intervalli e, per avere qualche evento immediato, deve essere raggiungibile da Internet con un webhook registrato sul backend Netatmo.

Sdomotica lavora al contrario: l'add-on apre una **connessione WebSocket permanente verso il canale push dell'app Control**, la stessa che usa l'app ufficiale sul telefono. Ogni variazione dell'impianto viene tradotta in un messaggio MQTT e pubblicata subito su Home Assistant.

In pratica:

- **Nessun polling.** Non c'è un ciclo da attendere: l'evento parte dall'impianto e arriva alla dashboard.
- **Nessuna porta aperta, nessun webhook.** La connessione è in uscita: non serve esporre Home Assistant su Internet né configurare un URL esterno.
- **Anche i passaggi intermedi.** Non arriva solo lo stato finale: se la tapparella sta scendendo o il condizionatore sta cambiando ventilazione, la dashboard segue l'evoluzione.
- **Bidirezionale.** Un comando dato da Home Assistant produce lo stesso aggiornamento nell'app Control, e viceversa. Non ci sono due verità diverse: c'è un solo impianto con due interfacce.

---

## Le tre funzioni che trovi solo qui

### 1) Controllo condizionatori

I condizionatori gestiti dalla LivingNow Smart (Netatmo AC Controller) diventano entità `climate` complete, non semplici sensori di temperatura.

Per ogni unità:

- **accensione e spegnimento**;
- **modalità**: spento, caldo, freddo, auto;
- **setpoint** da 17 a 30 °C, con step di 0,5 °C;
- **velocità di ventilazione**: da 1 a 5 oppure automatica;
- **preset**: Manual, Schedule, Frost Guard, Away;
- **temperatura e umidità** dell'ambiente come sensori separati, più il segnale.

È la differenza tra "vedere" il condizionatore e "usarlo". Con questi controlli si possono scrivere automazioni vere: accendere il freddo quando la stanza supera una soglia, spegnere tutto quando non c'è nessuno, forzare la ventilazione alta in un pomeriggio caldo.

![Controllo condizionatore in Home Assistant][img-ac]

```yaml
# Esempio: accendi il condizionatore della camera quando fa caldo
automation:
  - alias: "Camera: condizionatore se supera 26 °C"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.camera_temperature
        above: 26
    actions:
      - action: climate.set_temperature
        target:
          entity_id: climate.netatmo_ac_controller_gad19ad
        data:
          temperature: 24
```

> I nomi delle entità (`climate.…`, `sensor.…`) vengono generati dall'add-on durante il **Build** e dipendono dagli ID e dai nomi del tuo impianto.

### 2) Sensore esterno wireless 3588WC

Il **3588WC** è il sensore connesso wireless di BTicino per l'esterno: misura **temperatura** e **intensità luminosa**, è alimentato da una batteria AAA ricaricata dal pannello solare integrato, è protetto per l'uso esterno e comunica in Zigbee 3.0. L'app Control lo mostra, ma non lo rende disponibile come dati grezzi utilizzabili altrove.

Sdomotica lo espone in Home Assistant con tutte le misure disponibili, aggiornate in push:

- **temperatura esterna** (`sensor` con `device_class: temperature`);
- **umidità**;
- **luminosità** in lux (`sensor` con `device_class: illuminance`);
- **batteria**: tensione in volt e stato di carica.

![Sensore esterno wireless 3588WC][img-3588wc]

Sono i dati che servono alle automazioni più utili: tapparelle e lamelle che si regolano sulla luce reale, riscaldamento e condizionatori che tengono conto della temperatura esterna, senza aggiungere una stazione meteo.

```yaml
# Esempio: filtro sole con il tilt, misurato sul lux reale
automation:
  - alias: "Salone: lamelle a 45° quando il sole è forte"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.sensore_esterno_illuminance
        above: 30000
        for: "00:05:00"
    actions:
      - action: cover.set_cover_tilt_position
        target:
          entity_id: cover.tapparella_salone
        data:
          tilt_position: 45
```

### 3) Data e ora di fine del controllo manuale

Quando si imposta una temperatura a mano, l'impianto LivingNow Smart non la applica "per sempre": la applica **fino a un orario**. L'app Control lo scrive in chiaro — *"Controllo manuale fino alle 13:41"* — e allo scadere riprende la programmazione.

Con Sdomotica quell'orario diventa un controllo:

- la card **Termo End Time** espone la **data** e l'**ora** di fine del controllo manuale, e sono modificabili;
- la card **End Preset** riepiloga giorno e ora di fine attualmente attivi (es. *Mercoledì 13:41*), gli stessi che l'app mostra come *"Controllo manuale fino alle 13:41"*;
- modificando la data o l'ora da Home Assistant, la nuova scadenza viene inviata all'impianto e **l'app Control mostra lo stesso orario**;
- alla scadenza l'impianto torna da solo alla programmazione, come se l'avessi impostata dall'app.

Nell'immagine della sezione precedente: a sinistra l'app Control con *"Controllo manuale fino alle 13:41"*, a destra Home Assistant con la card **End Preset** che riporta lo stesso orario.

Tecnicamente l'add-on genera due helper e le automazioni che li collegano al cloud:

- `input_datetime.casa_input2` — **Termo End date**, con data e ora;
- `input_number.casa_input1` — **T Minutes Range**, la durata in minuti;
- le automazioni che convertono la data/ora in minuti e la pubblicano sul topic `…/tempo/datafinale`.

(Anche questi ID vengono generati dal **Build** e cambiano con il nome dell'impianto.)

Quindi si può impostare la scadenza sia in modo assoluto (una data e un'ora) sia in modo relativo (quanti minuti da adesso).

```yaml
# Esempio: riscaldamento manuale fino alle 23:00
- action: input_datetime.set_datetime
  target:
    entity_id: input_datetime.casa_input2
  data:
    datetime: "2026-12-09 23:00:00"
```

```yaml
# Esempio: 90 minuti di riscaldamento manuale, poi si torna alla programmazione
- action: input_number.set_value
  target:
    entity_id: input_number.casa_input1
  data:
    value: 90
```

È la funzione che rende utilizzabili gli scenari "di passaggio": il bagno caldo per la doccia, il soggiorno caldo mentre si guarda un film, la casa calda quando si rientra prima del previsto — senza dimenticare il riscaldamento acceso e senza toccare la programmazione.

---

## Come funziona

1. **Autenticazione** — l'add-on accede al cloud Legrand/Netatmo con le credenziali dell'account dedicato, sullo stesso canale usato dall'app Control.
2. **Canale push** — apre una connessione WebSocket persistente e riceve gli eventi dell'impianto appena accadono.
3. **Traduzione** — ogni evento viene normalizzato e trasformato in un messaggio MQTT (stato, attributi, evento).
4. **Home Assistant** — i topic diventano entità (`light`, `switch`, `cover`, `climate`, `sensor`, `select`, `scene`, …) tramite il package generato dal **Build** dell'add-on.

Non c'è un database intermedio né un ciclo di sincronizzazione: l'add-on è un ponte tra il cloud dell'impianto e il broker MQTT.

---

## Installazione

**Requisiti**

- Home Assistant OS o Supervised, architettura `aarch64`;
- broker MQTT (Mosquitto) e integrazione **MQTT** attiva in Home Assistant;
- impianto **LivingNow Smart** con gateway configurato nell'app Control;
- un **account dedicato** invitato alla Casa (vedi il paragrafo successivo);
- connessione a Internet.

**Passi**

1. Aggiungi il repository degli add-on: `https://github.com/sdomotica/hassio-addons`
2. Installa l'add-on **Control by Sdomotica**.
3. Avvia l'add-on e apri la sua Web UI (porta `3402`).
4. Accedi con le credenziali dell'**account dedicato**.
5. Seleziona l'impianto e premi **Build** per Home Assistant: viene generato il package con tutte le entità.
6. Copia il package nella configurazione di Home Assistant e riavvia.

Qui [il manuale][manuale] con la procedura completa.

---

## ⚠️ Prima di iniziare: crea un account dedicato e invitalo alla Casa

**È il passaggio che fa la differenza tra un'integrazione stabile e una che si disconnette.** L'integrazione apre una sessione sul cloud Legrand/Netatmo esattamente come fa l'app Control: se si usa lo stesso account dell'app, le due sessioni si contendono il canale push e si ottengono disconnessioni, notifiche perse e aggiornamenti in ritardo.

La soluzione è usare un **account separato**, creato con una **nuova casella email** e invitato alla Casa come ospite.

1. **Crea una nuova casella email** dedicata all'integrazione (ad esempio `casa.nome@gmail.com`). Non serve altro: non riceverà comunicazioni, serve solo come nome utente.
2. Apri l'app **Control** con l'account principale (quello che usi tutti i giorni).
3. Vai in **Impostazioni → Gestisci i miei ospiti**.
4. Scegli **Invita un utente** e inserisci la nuova email.
5. Apri la mail sul nuovo account, **accetta l'invito** e imposta la password.
6. Nell'add-on usa **queste** credenziali, non quelle dell'account principale.

Con l'account dedicato:

- l'app Control continua a funzionare normalmente sul telefono di tutti i familiari;
- il canale push dell'add-on resta stabile, perché non ci sono sessioni in competizione;
- se un giorno vuoi revocare l'accesso, basta rimuovere l'ospite da **Gestisci i miei ospiti**, senza toccare il tuo account.

> L'ospite ha gli stessi permessi dell'utente che invita: può comandare, invitare altri utenti e modificare l'impianto. Tratta quelle credenziali come le tue.

---

## Limiti e note

- **Solo LivingNow Smart.** Questa versione non gestisce Smarther2, valvole Netatmo, stazione meteo e gli altri prodotti Netatmo.
- **Dipende dal cloud.** Non è un'integrazione locale: se manca Internet, l'impianto continua a funzionare ma Home Assistant non riceve aggiornamenti.
- **Non è un'integrazione certificata Legrand/BTicino.** Si appoggia al canale cloud dell'app Control, senza API pubbliche documentate per queste funzioni: un aggiornamento dell'app o del cloud può richiedere un aggiornamento dell'add-on.
- **Supporto best effort.** Non essendo un prodotto ufficiale, il supporto è limitato e non è garantito il funzionamento continuativo.

---

## Domande frequenti

**Serve esporre Home Assistant su Internet?**
No. La connessione verso il cloud è in uscita: nessun webhook, nessuna porta da aprire, nessun URL esterno da configurare.

**Quanto è veloce l'aggiornamento?**
Circa un secondo tra la variazione nell'impianto e l'aggiornamento in Home Assistant, in entrambe le direzioni.

**Posso usare lo stesso account dell'app Control?**
Tecnicamente sì, ma è sconsigliato: le sessioni si contendono il canale e gli aggiornamenti diventano inaffidabili. Usa un account dedicato invitato come ospite.

**Devo rifare il Build se cambio impianto?**
Sì. Se aggiungi o rimuovi dispositivi, o cambi casa, rifai il **Build** per rigenerare le entità.

**Funziona anche con i condizionatori di altre marche?**
Solo per le unità comandate da un Netatmo AC Controller presente nell'impianto LivingNow Smart.

---

## Link utili

- **Repository add-on:** [github.com/sdomotica/hassio-addons](https://github.com/sdomotica/hassio-addons)
- **Sito:** [www.sdomotica.com](http://www.sdomotica.com)
- **Manuale:** [Addon_Sdomotica_Netatmo.pdf][manuale]
- **Discussione sulla community di Home Assistant:** [LivingNow Smart e sincronizzazione in tempo reale](https://community.home-assistant.io/t/livingnow-smart-shutters-with-slat-tilt-real-time-state-sync-sdomotica-add-on/1038472)

---

# Sdomotica for LivingNow Smart

> 🇬🇧 **English** — the Italian version is above in this page: [Italiano ⬆](#sdomotica-per-livingnow-smart)

![Supports aarch64 Architecture][aarch64-shield] ![Home Assistant][ha-shield] ![License][license-shield]

> **LivingNow Smart in Home Assistant, without waiting for polling.**
> Sdomotica connects the BTicino / Legrand **LivingNow Smart** system to Home Assistant and keeps the **Control** app and the dashboard in sync **in real time**, in both directions. It also exposes three features the native integration does not handle: **air conditioning control**, the **3588WC wireless outdoor sensor** and the **end date and time** of manual temperature overrides.

> ℹ️ **This version covers LivingNow Smart only.** Smarther2 and the other Netatmo products are not supported yet.

![Sdomotica LivingNow][scs1]

---

## At a glance

- ⚡ **Real time, not polling** — state updates come from the Control app push channel: a change in the system shows up in Home Assistant in about a second, with no page reload and no waiting for the next polling cycle.
- 🔁 **Two-way** — commands from Home Assistant reach the system, commands from the Control app reach Home Assistant. The two interfaces always match.
- ❄️ **Air conditioning control** — a full `climate` entity for Netatmo AC Controllers: on/off, mode, setpoint, fan speed and presets. *(Sdomotica only)*
- 🌤️ **3588WC wireless outdoor sensor** — temperature, humidity, illuminance and battery from the BTicino sensor, in real time. *(Sdomotica only)*
- 🕒 **Manual override end date and time** — set "heat until 11:00 pm" from Home Assistant and the Control app shows the same time. *(Sdomotica only)*
- 🪟 **Slat tilt** — LivingNow Smart shutters with slat inclination, on top of position, open and close.
- 👤 **Dedicated account recommended** — a guest user created specifically for the integration, so the Control app stays usable.

---

## What the native integration does not do

The Home Assistant **Netatmo** integration already covers part of the system: Legrand/BTicino lights, plugs and dimmers, plus Netatmo products. What is missing is all the rest — which is exactly why Sdomotica exists.

| Feature | Native Netatmo integration | Sdomotica |
|---|---|---|
| **State updates** | Cloud polling: states arrive on the polling cycle; instant events need a webhook, so Home Assistant must be reachable from the internet on port 443 | Control app push channel over an outbound connection: no webhook, no open port, updates in about a second |
| **Air conditioning control** (Netatmo AC Controller) | Not supported | Full `climate` entity: on/off, heat/cool/auto, setpoint 17–30 °C in 0.5 °C steps, fan speed, presets |
| **3588WC wireless outdoor sensor** | Not exposed | Outdoor temperature, humidity, illuminance and battery, pushed in real time |
| **Manual override end date and time** | Not settable | **Termo End Time** card with date and time, synced with the Control app |
| **Shutter slat tilt** | Not exposed | Five tilt positions (0°–90°), two-way |

---

## Real time, for real

The native integration is classified as *cloud polling*: Home Assistant queries the cloud at intervals and, to get any instant event, must be reachable from the internet with a webhook registered on the Netatmo backend.

Sdomotica works the other way round: the add-on opens a **permanent WebSocket connection to the Control app push channel**, the same one the official app uses on the phone. Every change in the system is turned into an MQTT message and published to Home Assistant immediately.

In practice:

- **No polling.** There is no cycle to wait for: the event starts in the system and lands on the dashboard.
- **No open port, no webhook.** The connection is outbound: no need to expose Home Assistant to the internet or to configure an external URL.
- **Intermediate steps too.** You do not get only the final state: if a shutter is moving or the AC is changing fan speed, the dashboard follows the transition.
- **Two-way.** A command sent from Home Assistant produces the same update in the Control app, and vice versa. There are no two different truths: one system, two interfaces.

---

## The three features only available here

### 1) Air conditioning control

Air conditioners managed by LivingNow Smart (Netatmo AC Controller) become full `climate` entities, not just temperature sensors.

For each unit:

- **power on and off**;
- **mode**: off, heat, cool, auto;
- **setpoint** from 17 to 30 °C, in 0.5 °C steps;
- **fan speed**: 1 to 5, or automatic;
- **presets**: Manual, Schedule, Frost Guard, Away;
- **room temperature and humidity** as separate sensors, plus signal.

It is the difference between "seeing" the AC and "using" it. With these controls you can write real automations: turn cooling on when a room goes above a threshold, turn everything off when nobody is home, force high fan speed on a hot afternoon.

![Air conditioning control in Home Assistant][img-ac]

```yaml
# Example: turn the bedroom AC on when it gets hot
automation:
  - alias: "Bedroom: AC above 26 °C"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.bedroom_temperature
        above: 26
    actions:
      - action: climate.set_temperature
        target:
          entity_id: climate.netatmo_ac_controller_gad19ad
        data:
          temperature: 24
```

> Entity names (`climate.…`, `sensor.…`) are generated by the add-on during the **Build** and depend on your system IDs and names.

### 2) 3588WC wireless outdoor sensor

The **3588WC** is the BTicino connected wireless outdoor sensor: it measures **temperature** and **light intensity**, is powered by an AAA battery recharged by the built-in solar panel, is weatherproof and communicates over Zigbee 3.0. The Control app shows it, but does not make it available as raw data usable elsewhere.

Sdomotica exposes it in Home Assistant with all available measurements, pushed in real time:

- **outdoor temperature** (`sensor` with `device_class: temperature`);
- **humidity**;
- **illuminance** in lux (`sensor` with `device_class: illuminance`);
- **battery**: voltage in volts and charge state.

![3588WC wireless outdoor sensor][img-3588wc]

These are the values the most useful automations need: shutters and slats that follow real light, heating and AC that account for outdoor temperature, without adding a weather station.

```yaml
# Example: sun filter with tilt, driven by real lux
automation:
  - alias: "Living room: slats at 45° when the sun is strong"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.outdoor_sensor_illuminance
        above: 30000
        for: "00:05:00"
    actions:
      - action: cover.set_cover_tilt_position
        target:
          entity_id: cover.living_room_shutter
        data:
          tilt_position: 45
```

### 3) Manual override end date and time

When you set a temperature by hand, the LivingNow Smart system does not apply it "forever": it applies it **until a given time**. The Control app says it plainly — *"Manual control until 1:41 pm"* — and when it expires, the schedule takes over again.

With Sdomotica that time becomes a control:

- the **Termo End Time** card exposes the **date** and **time** when the manual override ends, and both can be edited;
- the **End Preset** card summarises the day and time currently active (e.g. *Wednesday 13:41*), the same ones the app shows as *"Manual control until 1:41 pm"*;
- editing the date or time from Home Assistant sends the new deadline to the system, and **the Control app shows the same time**;
- when it expires, the system goes back to the schedule on its own, exactly as if you had set it from the app.

In the screenshot in the previous section: on the left the Control app with *"Manual control until 1:41 pm"*, on the right Home Assistant with the **End Preset** card reporting the same time.

Technically the add-on generates two helpers and the automations that link them to the cloud:

- `input_datetime.casa_input2` — **Termo End date**, with date and time;
- `input_number.casa_input1` — **T Minutes Range**, the duration in minutes;
- the automations that convert the date/time into minutes and publish them on the `…/tempo/datafinale` topic.

(These IDs are generated by the **Build** too and change with the system name.)

So the deadline can be set both as an absolute value (a date and a time) and as a relative one (how many minutes from now).

```yaml
# Example: manual heating until 11:00 pm
- action: input_datetime.set_datetime
  target:
    entity_id: input_datetime.casa_input2
  data:
    datetime: "2026-12-09 23:00:00"
```

```yaml
# Example: 90 minutes of manual heating, then back to the schedule
- action: input_number.set_value
  target:
    entity_id: input_number.casa_input1
  data:
    value: 90
```

It is the feature that makes "passing" scenarios usable: a warm bathroom for the shower, a warm living room during a movie, a warm house when you get home earlier than expected — without forgetting the heating on and without touching the schedule.

---

## How it works

1. **Authentication** — the add-on signs in to the Legrand/Netatmo cloud with the dedicated account credentials, on the same channel the Control app uses.
2. **Push channel** — it opens a persistent WebSocket connection and receives system events as they happen.
3. **Translation** — every event is normalised and turned into an MQTT message (state, attributes, event).
4. **Home Assistant** — the topics become entities (`light`, `switch`, `cover`, `climate`, `sensor`, `select`, `scene`, …) through the package generated by the add-on **Build**.

There is no intermediate database and no synchronisation loop: the add-on is a bridge between the system cloud and the MQTT broker.

---

## Installation

**Requirements**

- Home Assistant OS or Supervised, `aarch64` architecture;
- an MQTT broker (Mosquitto) and the **MQTT** integration enabled in Home Assistant;
- a **LivingNow Smart** system with the gateway configured in the Control app;
- a **dedicated account** invited to the Home (see the next section);
- an internet connection.

**Steps**

1. Add the add-on repository: `https://github.com/sdomotica/hassio-addons`
2. Install the **Control by Sdomotica** add-on.
3. Start the add-on and open its Web UI (port `3402`).
4. Sign in with the **dedicated account** credentials.
5. Select the system and press **Build** for Home Assistant: the package with all entities is generated.
6. Copy the package into your Home Assistant configuration and restart.

Here [the manual][manuale] with the full procedure.

---

## ⚠️ First: create a dedicated account and invite it to the Home

**This is the step that makes the difference between a stable integration and one that keeps disconnecting.** The integration opens a session on the Legrand/Netatmo cloud exactly like the Control app: if you use the same account as the app, the two sessions compete for the push channel and you get disconnections, missed notifications and delayed updates.

The solution is to use a **separate account**, created with a **new email address** and invited to the Home as a guest.

1. **Create a new email address** dedicated to the integration (e.g. `home.name@gmail.com`). Nothing else is needed: it will not receive communications, it is just a username.
2. Open the **Control** app with your main account (the one you use every day).
3. Go to **Settings → Manage my guests**.
4. Choose **Invite a user** and enter the new email address.
5. Open the email on the new account, **accept the invitation** and set the password.
6. In the add-on use **these** credentials, not your main account ones.

With the dedicated account:

- the Control app keeps working normally on every family member's phone;
- the add-on push channel stays stable, because there are no competing sessions;
- if you ever want to revoke access, just remove the guest from **Manage my guests**, without touching your own account.

> A guest has the same permissions as the user who invites them: they can control, invite other users and modify the system. Treat those credentials as your own.

---

## Limits and notes

- **LivingNow Smart only.** This version does not handle Smarther2, Netatmo valves, the weather station and the other Netatmo products.
- **Cloud dependent.** It is not a local integration: without internet the system keeps working but Home Assistant receives no updates.
- **Not a certified Legrand/BTicino integration.** It relies on the Control app cloud channel, with no public API documented for these features: an app or cloud update may require an add-on update.
- **Best-effort support.** As an unofficial product, support is limited and continuous operation is not guaranteed.

---

## FAQ

**Do I need to expose Home Assistant to the internet?**
No. The cloud connection is outbound: no webhook, no port to open, no external URL to configure.

**How fast are the updates?**
About one second between a change in the system and the update in Home Assistant, in both directions.

**Can I use the same account as the Control app?**
Technically yes, but it is not recommended: the sessions compete for the channel and updates become unreliable. Use a dedicated account invited as a guest.

**Do I have to rebuild if I change the system?**
Yes. If you add or remove devices, or change home, run the **Build** again to regenerate the entities.

**Does it work with air conditioners from other brands?**
Only for units controlled by a Netatmo AC Controller present in the LivingNow Smart system.

---

## Useful links

- **Add-on repository:** [github.com/sdomotica/hassio-addons](https://github.com/sdomotica/hassio-addons)
- **Website:** [www.sdomotica.com](http://www.sdomotica.com)
- **Manual:** [Addon_Sdomotica_Netatmo.pdf][manuale]
- **Home Assistant community thread:** [LivingNow Smart and real-time sync](https://community.home-assistant.io/t/livingnow-smart-shutters-with-slat-tilt-real-time-state-sync-sdomotica-add-on/1038472)

---

## License

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[ha-shield]: https://img.shields.io/badge/Home%20Assistant-compatible-brightgreen.svg
[license-shield]: https://img.shields.io/badge/license-Commercial-red.svg
[manuale]: http://www.sdomotica.com/gateway2/Addon_Sdomotica_Netatmo2.pdf
[scs1]: http://www.sdomotica.com/gateway2/netatmo1.jpg
[img-ac]: http://www.sdomotica.com/gateway2/livingnow-condizionatore.png
[img-3588wc]: http://www.sdomotica.com/gateway2/livingnow-3588wc.png

