# Sdomotica per F460

> 🇮🇹 **Italiano** — la versione in **inglese** è più avanti in questa pagina: [English ⬇](#sdomotica-for-f460)

![Supports aarch64 Architecture][aarch64-shield] ![Home Assistant][ha-shield] ![License][license-shield]

> **MyHome SCS, la domotica filare BTicino, dentro Home Assistant.**
> Sdomotica porta in Home Assistant gli impianti **MyHome** su bus **SCS**: luci, tapparelle, termoregolazione, scenari ed energia. Due strade, la stessa dashboard: **F460 via cloud Home + Control** (questo add-on) oppure **F461 via protocollo OpenWebNet**, in locale.

> ℹ️ **Questo add-on integra il server F460.** L'integrazione locale con il protocollo SCS **non è disponibile sull'F460**: per quella serve un **F461** con l'add-on Sdomotica per SCS.

![Server BTicino F460](http://www.sdomotica.com/gateway2/f460.png)

---

## In sintesi

- 🧱 **Domotica filare, non Zigbee.** Il sistema è MyHome su bus SCS: attuatori e comandi cablati, nessun gateway radio in mezzo. L'F460 gestisce fino a **525 indirizzi**.
- 🏠 **Tutto l'impianto.** Luci, dimmer, tapparelle, termoregolazione, scenari, contatori di energia: quello che è nell'impianto è in Home Assistant.
- 🎬 **Gli scenari dell'F460.** Tutti gli scenari creati nell'impianto si lanciano da Home Assistant — anche da un'automazione, da un pulsante o da un assistente vocale.
- 🌡️ **Termoregolazione completa.** Programmi orari delle zone e **orario di fine del setpoint** quando imposti una temperatura a mano, come su LivingNow.
- 💡 **Philips HUE.** Le luci HUE integrate nell'F460 si comandano da Home Assistant come qualsiasi altra luce, senza una seconda integrazione.
- 🔀 **Due percorsi.** Cloud con l'F460 (questo add-on) o locale con l'F461 e l'add-on Sdomotica per SCS.

---

## F460 o F461: due modi per integrare MyHome

BTicino ha separato i due ruoli: **F460** è il server dell'impianto che parla con l'app **Home + Control**, **F461** è il server pensato per le **integrazioni di terze parti** tramite **OpenWebNet**. Non sono intercambiabili.

| | **F460** + questo add-on | **F461** + add-on Sdomotica SCS |
|---|---|---|
| **Come parla** | Cloud BTicino Home + Control | Protocollo OpenWebNet, in locale |
| **Serve Internet** | Sì | No: basta la rete locale |
| **App Home + Control** | Sì, l'impianto resta gestibile da app | No: l'F461 non è compatibile con Home + Control |
| **Accesso** | Account Home + Control | IP del server, **porta 20000**, password OpenWebNet |
| **Ideale per** | impianti già gestiti con l'app Home + Control | impianti nuovi o esistenti con F461, anche senza cloud |

> ⚠️ L'F460 **non** espone OpenWebNet e l'F461 **non** è utilizzabile con l'app Home + Control: la scelta del server determina il tipo di integrazione, non il contrario.

---

## Il percorso cloud: F460 + questo add-on

L'F460 è il server che BTicino dedica all'app **Home + Control**: è lui a conoscere l'impianto SCS, le zone di termoregolazione, gli scenari e le luci integrate.

Sdomotica si collega al cloud Home + Control con le credenziali dell'account, legge la configurazione dell'impianto e mantiene allineate le due interfacce:

- quello che comandi dall'app si vede in Home Assistant;
- quello che comandi da Home Assistant si vede nell'app;
- **non serve esporre Home Assistant su Internet**: la connessione verso il cloud è in uscita.

È la strada giusta se l'impianto è già configurato e gestito con Home + Control, e se vuoi continuare a usare l'app ufficiale per installazione e manutenzione.

---

## Il percorso locale: F461 + add-on SCS

Se vuoi che l'integrazione **non dipenda dal cloud**, la strada è l'**F461** con il protocollo **OpenWebNet** sulla rete locale.

Con l'add-on **Sdomotica per SCS**:

- comandi e stati viaggiano **solo sulla rete di casa**, sulla porta `20000`;
- l'impianto continua a funzionare e a essere comandato **anche senza Internet**;
- non c'è nessuna app cloud in mezzo.

Serve un F461 configurato, il suo indirizzo IP, la password OpenWebNet e un broker MQTT. Il manuale è quello dell'add-on SCS, linkato in fondo.

> Nota: F460 e F461 possono convivere nello stesso impianto con ruoli diversi, ma l'integrazione locale passa **solo** dall'F461.

---

## Cosa gestisci da Home Assistant

### Luci, tapparelle e attuatori

Ogni punto dell'impianto diventa l'entità corrispondente: `light` (con dimmer), `cover` (posizione e stop), `switch` per gli attuatori, `sensor` per i contatori di energia. I nomi sono quelli dell'impianto, quelli che l'installatore ha configurato con Home + Project.

### Scenari: quelli che hai già nell'impianto

Tutti gli scenari creati nell'F460 sono disponibili da Home Assistant e si lanciano con `scene.turn_on`. Non bisogna ricrearli: si usano quelli veri, quelli che funzionano anche dai pulsanti fisici.

Il caso d'uso più interessante è **mescolare i due mondi**: un sensore Zigbee che fa partire uno scenario SCS.

```yaml
# Esempio: un sensore IR Zigbee lancia uno scenario SCS dell'F460
automation:
  - alias: "Ingresso: scenario SCS al passaggio"
    triggers:
      - trigger: state
        entity_id: binary_sensor.sensore_ir_ingresso
        to: "on"
    actions:
      - action: scene.turn_on
        target:
          entity_id: scene.ingresso_sera
```

Lo scenario resta quello dell'impianto: se domani l'installatore lo modifica dall'F460, Home Assistant continua a lanciare la versione aggiornata.

### Termoregolazione: programmi e fine del setpoint

Le zone di termoregolazione diventano entità `climate` con la temperatura misurata, il setpoint e la modalità. Come su LivingNow, ci sono due cose che di solito mancano nelle integrazioni MyHome:

- **i programmi**: il programma orario attivo nella zona (comfort, eco, off, in base a come è configurato l'impianto) si legge e si imposta da Home Assistant;
- **l'orario di fine del setpoint**: quando imposti una temperatura a mano, l'impianto la applica fino a un orario. Quell'orario è visibile e modificabile da Home Assistant, e alla scadenza la zona torna da sola al programma.

```yaml
# Esempio: 22 °C in soggiorno fino alle 23:00, poi torna il programma
- action: climate.set_temperature
  target:
    entity_id: climate.soggiorno
  data:
    temperature: 22
```

> I nomi delle entità (`climate.…`, `scene.…`) vengono generati dall'add-on durante il **Build** e dipendono dai nomi configurati nell'impianto.

### Philips HUE

Se nell'F460 sono integrate lampade **Philips HUE**, arrivano in Home Assistant come luci: accensione, dimmer e, dove previsto, colore. Non serve aggiungere l'integrazione Hue né esporre il bridge a Home Assistant: le luci sono già dentro l'impianto e Sdomotica le porta fuori così come sono.

---

## Come funziona

1. **Accesso** — l'add-on si autentica al cloud BTicino con l'account Home + Control.
2. **Lettura dell'impianto** — scarica la configurazione: dispositivi, zone, programmi, scenari, luci HUE.
3. **Ponte MQTT** — ogni stato e ogni comando passa dal broker MQTT.
4. **Home Assistant** — il package generato dal **Build** trasforma i topic in entità (`light`, `cover`, `switch`, `climate`, `scene`, `sensor`).

La Web UI dell'add-on risponde sulla porta **3403**.

---

## Installazione

**Requisiti**

- Home Assistant OS o Supervised, architettura `aarch64`;
- broker MQTT (Mosquitto) e integrazione **MQTT** attiva in Home Assistant;
- impianto MyHome con server **F460** configurato e gestito dall'app Home + Control;
- un account BTicino / Home + Control;
- connessione a Internet.

**Passi**

1. Aggiungi il repository degli add-on: `https://github.com/sdomotica/hassio-addons`
2. Installa l'add-on **F460** di Sdomotica.
3. Avvia l'add-on e apri la Web UI (porta `3403`).
4. Accedi con l'account Home + Control.
5. Seleziona l'impianto e premi **Build** per Home Assistant.
6. Copia il package generato nella configurazione di Home Assistant e riavvia.

---

## Consigliato: un account dedicato per l'integrazione

Come per LivingNow, l'add-on apre una sessione sul cloud BTicino **in parallelo** all'app Home + Control. Se usi lo stesso account dell'app, le due sessioni si contendono il canale e possono comparire disconnessioni o aggiornamenti in ritardo.

La soluzione è un **account separato**, creato con una nuova email e invitato alla Casa come ospite:

1. crea una nuova casella email dedicata all'integrazione;
2. apri l'app **Home + Control** con l'account principale;
3. vai in **Impostazioni → Gestisci i miei ospiti** e scegli **Invita un utente**;
4. accetta l'invito dalla mail del nuovo account e imposta la password;
5. usa **queste** credenziali nell'add-on, non quelle dell'account principale.

> L'ospite ha gli stessi permessi dell'utente che invita. Tratta quelle credenziali come le tue: se vuoi revocare l'accesso, basta rimuovere l'ospite da **Gestisci i miei ospiti**.

---

## Limiti e note

- **L'F460 non parla OpenWebNet.** L'integrazione locale richiede un **F461**: non è una scelta dell'add-on, è una caratteristica dei due server.
- **Il percorso cloud dipende da Internet.** Con l'F460, se manca la connessione l'impianto continua a funzionare dai pulsanti, ma Home Assistant non riceve aggiornamenti. Con l'F461 e l'add-on SCS questo limite non c'è.
- **F461 non è compatibile con Home + Control.** Se ti serve l'app ufficiale, la strada resta l'F460.
- **Non è un'integrazione certificata BTicino.** Il supporto è best effort e non è garantito il funzionamento continuativo.

---

## Domande frequenti

**Posso integrare l'F460 in locale, senza cloud?**
No. L'F460 non espone il protocollo OpenWebNet: per il locale serve un F461 con l'add-on Sdomotica per SCS.

**Posso usare l'app Home + Control con l'F461?**
No, l'F461 è il server per le integrazioni di terze parti e non è gestito da Home + Control.

**Devo ricreare gli scenari in Home Assistant?**
No. Gli scenari sono quelli dell'F460: si lanciano da Home Assistant con `scene.turn_on`.

**Le lampade Hue hanno bisogno del bridge anche in Home Assistant?**
No. Se sono già integrate nell'F460, arrivano in Home Assistant tramite l'add-on.

**Devo rifare il Build se cambio l'impianto?**
Sì. Se aggiungi o modifichi dispositivi, zone o scenari, rifai il **Build** per rigenerare le entità.

---

## Link utili

- **Scheda prodotto F460:** [catalogo BTicino](https://catalogo.bticino.it/prodotto/soluzioni-per-la-smart-home/my-home---sistema-domotico/integrazione-e-controllo/BTI-F460-IT)
- **Scheda prodotto F461:** [catalogo BTicino](https://catalogo.bticino.it/prodotto/soluzioni-per-la-smart-home/my-home---sistema-domotico/integrazione-e-controllo/BTI-F461-IT)
- **Repository add-on:** [github.com/sdomotica/hassio-addons](https://github.com/sdomotica/hassio-addons)
- **Sito:** [www.sdomotica.com](http://www.sdomotica.com)
- **Manuale add-on SCS:** [Addon_Sdomotica_BTicino_2.pdf][manuale]

---

# Sdomotica for F460

> 🇬🇧 **English** — the Italian version is above in this page: [Italiano ⬆](#sdomotica-per-f460)

![Supports aarch64 Architecture][aarch64-shield] ![Home Assistant][ha-shield] ![License][license-shield]

> **MyHome SCS, BTicino wired home automation, inside Home Assistant.**
> Sdomotica brings **MyHome** systems on the **SCS** bus into Home Assistant: lights, shutters, heating, scenarios and energy. Two paths, the same dashboard: **F460 through the Home + Control cloud** (this add-on) or **F461 through the OpenWebNet protocol**, locally.

> ℹ️ **This add-on integrates the F460 server.** Local integration over the SCS protocol is **not available on the F460**: for that you need an **F461** with the Sdomotica SCS add-on.

![BTicino F460 server](images/f460.png)

---

## At a glance

- 🧱 **Wired, not Zigbee.** The system is MyHome on the SCS bus: hard-wired actuators and controls, no radio gateway in between. The F460 handles up to **525 addresses**.
- 🏠 **The whole system.** Lights, dimmers, shutters, heating, scenarios, energy meters: whatever is in the system is in Home Assistant.
- 🎬 **The F460 scenarios.** Every scenario created in the system can be started from Home Assistant — from an automation, a button or a voice assistant.
- 🌡️ **Full heating control.** Zone schedules and the **setpoint end time** when you set a temperature by hand, just like on LivingNow.
- 💡 **Philips HUE.** HUE lights integrated in the F460 are controlled from Home Assistant like any other light, with no second integration.
- 🔀 **Two paths.** Cloud with the F460 (this add-on) or local with the F461 and the Sdomotica SCS add-on.

---

## F460 or F461: two ways to integrate MyHome

BTicino split the two roles: the **F460** is the system server that talks to the **Home + Control** app, the **F461** is the server designed for **third-party integrations** over **OpenWebNet**. They are not interchangeable.

| | **F460** + this add-on | **F461** + Sdomotica SCS add-on |
|---|---|---|
| **How it talks** | BTicino Home + Control cloud | OpenWebNet protocol, locally |
| **Internet required** | Yes | No: the local network is enough |
| **Home + Control app** | Yes, the system is still managed from the app | No: the F461 is not compatible with Home + Control |
| **Access** | Home + Control account | Server IP, **port 20000**, OpenWebNet password |
| **Best for** | systems already managed with the Home + Control app | new or existing systems with an F461, cloud-free too |

> ⚠️ The F460 does **not** expose OpenWebNet and the F461 **cannot** be used with the Home + Control app: the server you own determines the kind of integration, not the other way round.

---

## The cloud path: F460 + this add-on

The F460 is the server BTicino dedicates to the **Home + Control** app: it is the one that knows the SCS system, the heating zones, the scenarios and the integrated lights.

Sdomotica connects to the Home + Control cloud with the account credentials, reads the system configuration and keeps the two interfaces aligned:

- what you command from the app shows up in Home Assistant;
- what you command from Home Assistant shows up in the app;
- **there is no need to expose Home Assistant to the internet**: the cloud connection is outbound.

This is the right path if the system is already configured and managed with Home + Control, and if you want to keep using the official app for installation and maintenance.

---

## The local path: F461 + SCS add-on

If you want the integration **not to depend on the cloud**, the path is the **F461** with the **OpenWebNet** protocol on the local network.

With the **Sdomotica SCS** add-on:

- commands and states travel **only on the home network**, on port `20000`;
- the system keeps working and can be controlled **without internet**;
- there is no cloud app in between.

You need a configured F461, its IP address, the OpenWebNet password and an MQTT broker. The manual is the SCS add-on one, linked below.

> Note: an F460 and an F461 can coexist in the same system with different roles, but local integration goes **only** through the F461.

---

## What you control from Home Assistant

### Lights, shutters and actuators

Every point of the system becomes the matching entity: `light` (with dimmer), `cover` (position and stop), `switch` for actuators, `sensor` for energy meters. Names are the system ones, the ones the installer configured with Home + Project.

### Scenarios: the ones already in the system

Every scenario created in the F460 is available in Home Assistant and starts with `scene.turn_on`. You do not recreate them: you use the real ones, the ones that also work from the physical buttons.

The most interesting use case is **mixing the two worlds**: a Zigbee sensor triggering an SCS scenario.

```yaml
# Example: a Zigbee IR sensor starts an SCS scenario on the F460
automation:
  - alias: "Hallway: SCS scenario on motion"
    triggers:
      - trigger: state
        entity_id: binary_sensor.hallway_ir_sensor
        to: "on"
    actions:
      - action: scene.turn_on
        target:
          entity_id: scene.hallway_evening
```

The scenario stays the system one: if the installer changes it on the F460 tomorrow, Home Assistant keeps starting the updated version.

### Heating: schedules and setpoint end time

Heating zones become `climate` entities with the measured temperature, the setpoint and the mode. As on LivingNow, there are two things usually missing from MyHome integrations:

- **schedules**: the active time program in the zone (comfort, eco, off, depending on how the system is configured) can be read and set from Home Assistant;
- **setpoint end time**: when you set a temperature by hand, the system applies it until a given time. That time is visible and editable from Home Assistant, and when it expires the zone goes back to its schedule on its own.

```yaml
# Example: 22 °C in the living room until 11:00 pm, then back to the schedule
- action: climate.set_temperature
  target:
    entity_id: climate.living_room
  data:
    temperature: 22
```

> Entity names (`climate.…`, `scene.…`) are generated by the add-on during the **Build** and depend on the names configured in the system.

### Philips HUE

If **Philips HUE** lamps are integrated in the F460, they show up in Home Assistant as lights: on/off, dimmer and, where supported, colour. You do not need to add the Hue integration or expose the bridge to Home Assistant: the lights are already part of the system and Sdomotica exposes them as they are.

---

## How it works

1. **Sign in** — the add-on authenticates to the BTicino cloud with the Home + Control account.
2. **System read** — it downloads the configuration: devices, zones, schedules, scenarios, HUE lights.
3. **MQTT bridge** — every state and every command goes through the MQTT broker.
4. **Home Assistant** — the package generated by the **Build** turns the topics into entities (`light`, `cover`, `switch`, `climate`, `scene`, `sensor`).

The add-on Web UI listens on port **3403**.

---

## Installation

**Requirements**

- Home Assistant OS or Supervised, `aarch64` architecture;
- an MQTT broker (Mosquitto) and the **MQTT** integration enabled in Home Assistant;
- a MyHome system with an **F460** server configured and managed by the Home + Control app;
- a BTicino / Home + Control account;
- an internet connection.

**Steps**

1. Add the add-on repository: `https://github.com/sdomotica/hassio-addons`
2. Install the Sdomotica **F460** add-on.
3. Start the add-on and open its Web UI (port `3403`).
4. Sign in with the Home + Control account.
5. Select the system and press **Build** for Home Assistant.
6. Copy the generated package into your Home Assistant configuration and restart.

---

## Recommended: a dedicated account for the integration

As with LivingNow, the add-on opens a session on the BTicino cloud **in parallel** with the Home + Control app. If you use the same account as the app, the two sessions compete for the channel and you may see disconnections or delayed updates.

The solution is a **separate account**, created with a new email address and invited to the Home as a guest:

1. create a new email address dedicated to the integration;
2. open the **Home + Control** app with your main account;
3. go to **Settings → Manage my guests** and choose **Invite a user**;
4. accept the invitation from the new account email and set the password;
5. use **these** credentials in the add-on, not your main account ones.

> A guest has the same permissions as the user who invites them. Treat those credentials as your own: to revoke access, just remove the guest from **Manage my guests**.

---

## Limits and notes

- **The F460 does not speak OpenWebNet.** Local integration needs an **F461**: this is not an add-on choice, it is a feature of the two servers.
- **The cloud path depends on the internet.** With the F460, if the connection drops the system keeps working from the physical buttons, but Home Assistant receives no updates. With the F461 and the SCS add-on this limit does not exist.
- **The F461 is not compatible with Home + Control.** If you need the official app, the path is the F460.
- **Not a certified BTicino integration.** Support is best effort and continuous operation is not guaranteed.

---

## FAQ

**Can I integrate the F460 locally, without the cloud?**
No. The F460 does not expose the OpenWebNet protocol: for local integration you need an F461 with the Sdomotica SCS add-on.

**Can I use the Home + Control app with the F461?**
No, the F461 is the server for third-party integrations and is not managed by Home + Control.

**Do I have to recreate the scenarios in Home Assistant?**
No. Scenarios are the F460 ones: you start them from Home Assistant with `scene.turn_on`.

**Do Hue lamps need the bridge in Home Assistant too?**
No. If they are already integrated in the F460, they reach Home Assistant through the add-on.

**Do I have to rebuild if I change the system?**
Yes. If you add or change devices, zones or scenarios, run the **Build** again to regenerate the entities.

---

## Useful links

- **F460 product page:** [BTicino catalogue](https://catalogo.bticino.it/prodotto/soluzioni-per-la-smart-home/my-home---sistema-domotico/integrazione-e-controllo/BTI-F460-IT)
- **F461 product page:** [BTicino catalogue](https://catalogo.bticino.it/prodotto/soluzioni-per-la-smart-home/my-home---sistema-domotico/integrazione-e-controllo/BTI-F461-IT)
- **Add-on repository:** [github.com/sdomotica/hassio-addons](https://github.com/sdomotica/hassio-addons)
- **Website:** [www.sdomotica.com](http://www.sdomotica.com)
- **SCS add-on manual:** [Addon_Sdomotica_BTicino_2.pdf][manuale]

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
[manuale]: http://www.sdomotica.com/gateway2/Addon_Sdomotica_BTicino_2.pdf
