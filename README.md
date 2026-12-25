# MPC Live Gen 1 — 48 kHz + Analog Heat MkII

Documentazione del setup sperimentale per **MPC Live Gen 1**, firmware Akai
ufficiale **3.11**, e **Elektron Analog Heat MkII** usato come interfaccia audio
USB class-compliant.

## Stato attuale

- MPC Live Gen 1 / ARMv7, firmware 3.11.
- Il binario ufficiale `/usr/bin/MPC` non è stato sostituito.
- Un add-in persistente forza i parametri ALSA a **48.000 Hz** all'avvio.
- Verifica eseguita sul dispositivo: playback e capture risultano a `48000` in
  `/proc/asound/card0/pcm*/sub0/hw_params`.
- L'Analog Heat MkII funziona via USB come host audio class-compliant.

## Routing Analog Heat: ingressi processati, audio MPC pulito

Collegamento:

```text
Analog Heat USB  <──USB──>  MPC Live
Analog Heat IN  = sorgente da processare
Analog Heat OUT = monitor/uscita audio
```

Nell'Analog Heat MkII:

1. `SETTINGS > SYSTEM > USB CONFIG`
2. Attivare `USB AUDIO/MIDI`.
3. `SETTINGS > AUDIO ROUTING`
4. Impostare:

```text
USB CC MODE:   POST
ANALOG IN/OUT: IN
```

Il percorso risultante è:

```text
Analog Heat IN → FX Analog Heat → USB → MPC
MPC via USB → Analog Heat OUT, senza passare dall'FX
```

`INSERT` è una modalità dell'Analog Heat, non dell'MPC. Processa l'audio USB
proveniente dall'host e quindi non è adatta quando si desidera tenere pulito il
playback dell'MPC. `POST` invia invece il segnale dell'ingresso analogico dopo
l'effetto verso l'host e mantiene il ritorno dell'host separato dall'FX.

Se `USB CC MODE` non compare, l'Analog Heat non è in `USB AUDIO/MIDI`: è
probabilmente in `USB MIDI` o `OVERBRIDGE`.

## MPC a 48 kHz

L'add-in installato sul dispositivo si trova in:

```text
/data/mpc-addins/rate48/libmpc_rate48.so
```

Viene caricato tramite `LD_PRELOAD` nel servizio audio dell'MPC. La verifica
runtime è più affidabile dei messaggi testuali del log MPC:

```sh
cat /proc/asound/card0/pcm0c/sub0/hw_params
cat /proc/asound/card0/pcm0p/sub0/hw_params
```

Entrambi devono mostrare:

```text
rate: 48000
```

## Riproduzione e sicurezza

Questo repository contiene documentazione e procedure, non immagini firmware
Akai né binari proprietari. Conservare sempre l'immagine ufficiale 3.11 e un
backup dei dati dell'MPC prima di modificare gli add-in.

La modifica è sperimentale e non è approvata da Akai. Un aggiornamento ufficiale
può sovrascrivere l'overlay o modificare il servizio audio; dopo ogni update
verificare nuovamente il rate con `/proc/asound`.

## Riferimenti

- [Analisi firmware locale](docs/mpc-48khz.md)
- [Routing Analog Heat MkII](docs/analog-heat.md)
- [Manuale ufficiale Analog Heat MkII](https://www.elektron.se/wp-content/uploads/2024/09/Analog-Heat-MKII-User-Manual_ENG_OS1.21C_220202.pdf)
- [Akai: MPC output routing basics](https://support.akaipro.com/en/support/solutions/articles/69000868280-akai-pro-mpc-series-output-routing-basics)
