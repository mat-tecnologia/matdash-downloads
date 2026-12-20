Firmware VERSAO das placas do MatDash (ESP32-S3).

| Placa | Arquivo para gravar pela USB |
|---|---|
| Guition JC4827W543C (4,3", 480x272) | `matdash-jc4827w543c-VERSAO-completo.bin` |
| Guition JC8048W550 (5", 800x480) | `matdash-jc8048w550-VERSAO-completo.bin` |

**Gravar** (placa nova ou para recuperar): o arquivo `-completo.bin` vai inteiro no endereço `0x0`.

```
esptool.py --chip esp32s3 --baud 460800 write_flash 0x0 matdash-<placa>-VERSAO-completo.bin
```

Ou pelo navegador (Chrome/Edge) em https://espressif.github.io/esptool-js/ : conecte, endereço `0x0`, escolha o arquivo e Program. Se a placa não entrar em modo de gravação sozinha, segure BOOT, aperte RESET e solte BOOT.

**Atenção:** gravar o arquivo completo apaga o Wi-Fi e o pareamento salvos na placa (ela volta como nova). Placa já em uso não precisa disto: ela se atualiza sozinha pela rede. Para regravar sem perder a configuração, grave só o `-ota.bin` no endereço `0x10000`. Os arquivos `-ota.bin` são só o aplicativo (os mesmos que a placa baixa na atualização).

Depois de ligar: a placa mostra a rede `MatDash-XXXX` para configurar o Wi-Fi e, em seguida, um código para digitar em dash.mattecnologia.com.br › Adicionar aparelho.


