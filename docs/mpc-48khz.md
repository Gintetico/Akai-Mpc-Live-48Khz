# MPC Live Gen 1 — modifica 48 kHz

## Base

- Hardware: MPC Live Gen 1, SoC ARMv7/RK3288.
- Firmware: Akai ufficiale 3.11.
- Obiettivo: inizializzare i device ALSA a 48 kHz in modalità standalone.

## Approccio adottato

Il firmware ufficiale contiene già percorsi audio per 44.1, 48, 88.2 e 96 kHz.
Per questo il binario principale non è stato sostituito: la soluzione attiva è
un add-in ARMv7 caricato con `LD_PRELOAD`, che intercetta la configurazione ALSA
del processo audio e forza `48000`.

Configurazione persistente:

```text
/data/mpc-addins/rate48/libmpc_rate48.so
/data/mpc-addins/rate48/addin.manifest
/data/mpc-addins/rate48/mpc-plugin.json
```

Il caricamento viene applicato al servizio audio tramite il drop-in systemd
dell'MPC. Il binario ufficiale resta identificabile con il suo hash originale:

```text
d12a66a2f25c52c423c21eb73b71b6ff0054ea54cf1e24e6be3948f16d7f9864
```

## Verifica dopo il riavvio

```sh
systemctl is-active acvs.service
tr '\0' '\n' < /proc/$(pidof MPC)/environ | grep LD_PRELOAD
cat /proc/asound/card0/pcm0c/sub0/hw_params
cat /proc/asound/card0/pcm0p/sub0/hw_params
```

La verifica positiva deve mostrare `rate: 48000` sia in capture sia in
playback. I messaggi del log che riportano `Audio 44100Hz` possono essere
etichette/default interni e non sostituiscono il controllo di `hw_params`.

## Limiti

La modifica è specifica per MPC Live Gen 1 e firmware 3.11. Non distribuire
immagini Akai ricostruite o binari proprietari. Dopo un aggiornamento firmware
controllare che l'add-in e il drop-in siano ancora presenti e compatibili.
