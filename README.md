# MatDash: downloads

Arquivos prontos do [MatDash](https://dash.mattecnologia.com.br). O código fica em repositório privado; aqui só há os
pacotes e os workflows que os constroem.

| O quê | Para quê | Onde |
|---|---|---|
| **Imagem do totem** (`matdash-totem-<data>.img.zip`) | Raspberry Pi 3, 4, 5, 400 e Zero 2 W ligado a uma TV ou monitor | [Último totem](https://github.com/mat-tecnologia/matdash-downloads/releases?q=totem&expanded=true) |
| **Firmware da placa** (`matdash-<placa>-<versão>-completo.bin`) | Placas ESP32-S3 Guition JC4827W543C (4,3") e JC8048W550 (5"), para gravar pela USB | [Última placa](https://github.com/mat-tecnologia/matdash-downloads/releases?q=placa&expanded=true) |
| **MatDash PC para Mac** (`matdash-pc-mac-universal.zip`) | Atalhos do painel no Mac (Apple Silicon e Intel, macOS 12+) | [Último PC](https://github.com/mat-tecnologia/matdash-downloads/releases?q=pc&expanded=true) |
| **MatDash PC para Linux** (`matdash-pc-linux-amd64`, `-arm64`) | Atalhos do painel no Linux | [Último PC](https://github.com/mat-tecnologia/matdash-downloads/releases?q=pc&expanded=true) |

## Totem (Raspberry Pi)

1. Baixe o `.img.zip` do release `totem-…` mais novo.
2. Grave no cartão (8 GB ou mais) com o **Raspberry Pi Imager**: Escolher SO › Usar personalizado › o `.img.zip`.
   Não precisa usar "Editar configurações".
3. Antes de ejetar, abra a unidade `bootfs` e, se quiser, preencha o `matdash.txt` (rede Wi-Fi, rotação, resolução,
   margem da TV). Tudo é opcional.
4. Ligue o Pi na TV. Sem Wi-Fi configurado, a tela mostra a rede `MatDash-XXXX`: conecte o celular nela e escolha a
   sua rede. Depois a TV mostra um código: digite em dash.mattecnologia.com.br › Adicionar aparelho.

Só 64 bits: Pi Zero W, Pi 1 e Pi 2 antigos não funcionam.

## Placa (ESP32-S3)

Só para placa nova ou para recuperar uma: placa em uso se atualiza sozinha pela rede.

1. Baixe o `-completo.bin` da sua placa no release `placa-…` mais novo.
2. Grave no endereço `0x0`: `esptool.py --chip esp32s3 write_flash 0x0 <arquivo>`, ou pelo navegador em
   espressif.github.io/esptool-js. Se a placa não entrar em modo de gravação, segure BOOT, aperte RESET e solte BOOT.
3. A placa mostra a rede `MatDash-XXXX` para configurar o Wi-Fi e depois um código: digite em
   dash.mattecnologia.com.br › Adicionar aparelho.

Gravar o arquivo completo apaga o Wi-Fi e o pareamento salvos.

## MatDash PC

- **Mac:** descompacte e arraste o `MatDash PC.app` para Aplicativos. Na primeira vez, clique com o botão direito ›
  Abrir (a assinatura é ad-hoc).
- **Linux:** `chmod +x matdash-pc-linux-amd64 && ./matdash-pc-linux-amd64`.
- O app mostra um código na bandeja: digite em dash.mattecnologia.com.br › PCs › Adicionar.

## Como os releases nascem

Os workflows deste repositório buscam o código do `matdash` com o segredo `MATDASH_TOKEN` (token só de leitura) e
publicam aqui:

- `totem.yml`: constrói a imagem num runner arm64 (cerca de 30 min). Roda à mão (Actions › Totem › Run workflow) e
  toda madrugada, mas só gera release novo quando `painel/totem` mudou desde o último.
- `placa.yml`: compila o firmware das duas placas e monta as imagens. Roda à mão e toda madrugada; gera release
  quando a versão do firmware muda.
- `pc.yml`: constrói o app de Mac e os binários de Linux. Roda à mão e toda madrugada; gera release quando
  `pc/VERSAO` muda.
