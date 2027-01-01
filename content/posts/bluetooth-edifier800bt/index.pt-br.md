---
draft: true
title: "Bluetooth"
date: 2024-02-21T22:50:00-03:00
description: "Tentativas de entender o que está acontecendo com meu fone"
---

- Ele continua anunciando o LE (*Low Energy*) mesmo quando não tô conectado a ele.
- No *scan*, ele responde como "EDIFIER BLE".
- O *advertising* vem com uma *flag* indicando que ele não suporta uma conexão BR/EDR (Basic Rate/Enhanced Data Rate) ao mesmo tempo.
- Ok, acho que fui burro: deixar o menu de Bluetooth do GNOME aberto mantém o *scan* ligado.

Quando mudo o codec, aparece isto:

```
606 3.242819 host       controller HCI_CMD 21 Sent Setup Synchronous Connection
607 3.249527 controller host       HCI_EVT 7  Rcvd Command Status (Setup Synchronous Connection)
608 3.251523 controller host       HCI_EVT 20 Rcvd Synchronous Connection Complete (Status: Success (0x00))
```

Depois disso, não aparece nenhum pacote. Será que meu PC não tá conseguindo codificar o áudio? Talvez nem seja isso, já que o fone teria que mandar áudio pelo microfone, e o Wireshark capturaria esses pacotes...

Pelo que li [nesta discussão](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/1827), o problema está numa camada mais baixa da pilha de Bluetooth, o que faz algum sentido.

Vamos lá, testando o kernel 6.1... Não funcionou.

No fim, fui ver as avaliações na Amazon e achei a causa: o desgraçado também não funcionou pra outras pessoas. Deve ter algum erro na implementação do modo *hands-free*... Pelo menos posso ir dormir agora! São 3h12 do dia 8 de março de 2024.
