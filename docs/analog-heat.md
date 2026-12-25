# Analog Heat MkII via USB

## Obiettivo

Usare l'Analog Heat MkII come interfaccia audio USB dell'MPC Live, processando
gli ingressi dell'Heat ma lasciando pulito l'audio inviato dall'MPC all'uscita
analogica dell'Heat.

## Configurazione

Sul pannello dell'Heat:

```text
SETTINGS > SYSTEM > USB CONFIG > USB AUDIO/MIDI = ON
SETTINGS > AUDIO ROUTING > USB CC MODE = POST
SETTINGS > AUDIO ROUTING > ANALOG IN/OUT = IN
```

La modalità `POST` instrada il segnale dell'ingresso analogico attraverso l'FX
verso l'host USB e poi porta il segnale dell'host all'uscita analogica. La
modalità `INSERT`, al contrario, mette l'FX direttamente nel percorso USB
bidirezionale.

## Diagnostica rapida

- Nessun `USB CC MODE`: attivare `USB AUDIO/MIDI`.
- MPC processato dall'Heat: verificare che non sia selezionato `INSERT`.
- Input non processato: verificare `ANALOG IN/OUT = IN` e che il preset non sia
  bypassato.
- Audio muto: controllare il livello `USB TO MAIN`, il volume principale e il
  dispositivo audio selezionato nell'MPC.

Le impostazioni Audio Routing sono globali sull'Analog Heat, non parte del
preset.
