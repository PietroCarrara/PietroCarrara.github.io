---
date: "2020-08-25T00:00:00Z"
title: Drivers do Huion HS64
description: Eu tentando consertar drivers que não estavam quebrados no Linux
tags:
  - Huion
  - Tech
  - Linux
---

Com a pandemia de COVID-19, fiquei com tanto tempo livre que decidi experimentar um novo hobby: desenhar. Não pretendo levar isso a sério. Só queria rabiscar alguma coisa quando não tivesse nada melhor pra fazer.

Então decidi pegar emprestada a mesa digitalizadora de uma amiga que tinha uma Wacom. Era uma ferramenta bem legal. Só pluguei e tudo funcionou *out of the box*. Até consegui jogar um pouco de osu! com ela.

Devolvi a mesa depois de duas ou três semanas e decidi comprar uma. Fiz uma pesquisa rápida e vi que os dispositivos da Huion eram mais baratos. Como não ia levar o hobby a sério, escolhi o modelo HS64.

Quando ele chegou, o tablet não era *plug-and-play*, mas foi só instalar os drivers [DIGImend](https://github.com/DIGImend/digimend-kernel-drivers) que ele funcionou. Pelo menos parcialmente.

Duas coisas não funcionaram:

- As *Wacom tools* não reconheceram o dispositivo, então não dava pra fazer coisas como configurar a área ativa (pelo menos não de um jeito simples).
- Eu podia usar os dois botões da caneta, mas o sistema não reconhecia os quatro botões do tablet.

Foi aí que me lembrei desse [vídeo](https://www.youtube.com/watch?v=juGNPLdjLH4), que tem algumas dicas pra começar a mexer no kernel escrevendo drivers. Isso me deu uma ideia.

Assim que pensei nisso, já fui clonar o repositório do DIGImend e tentar entender o projeto.

O README do projeto era tão bom que consegui resolver meus problemas só de ler o guia de configuração do Xorg com o driver da Wacom. Depois de seguir o passo a passo, consegui usar as *Wacom tools* e os botões do tablet passaram a responder.

Aí descobri que o [pacote do AUR](https://aur.archlinux.org/packages/digimend-kernel-drivers-dkms-git) que eu usava não fazia essa configuração. Então, em vez de sujar as mãos com código de drivers, me contentei em escrever um [novo pacote](https://aur.archlinux.org/packages/digimend-drivers-git-dkms).

Quem sabe na próxima eu não dou a sorte de comprar um aparelho com um driver quebrado?