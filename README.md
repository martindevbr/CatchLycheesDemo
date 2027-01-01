# Explorer Lychees Demo

Um jogo de sobrevivência em 2D para Windows. A Terra mandou uma pessoa a um planeta novo, muito parecido com o nosso. O foguete se partiu na chegada. Agora é você, uma picareta e o que o chão guarda.

Cave, plante, construa um abrigo, faça ferramentas melhores e desça cada vez mais. À noite, tenha paredes, luz e uma arma. A terra, a areia, a água e o fogo se comportam como matéria de verdade: a areia escorre, a água procura o fundo e a madeira queima.

> **Versão 0.4.3: atualizem todos juntos, e os servidores também.** Ela não joga com a 0.4.2 nem com versões mais antigas. Seus mundos continuam.

[English below](#english)

## O que a demo tem

- Um mundo novo a cada partida, com dia e noite, bichos, plantas, cavernas e inimigos.
- O caminho da madeira e da pedra até o **ferro e o aço**. Ali o progresso da demo termina. Você pode continuar jogando no seu mundo.
- Um treinamento curto para quem nunca jogou. Dá para pular.
- Espadas com vários golpes, arco, e arremesso do que estiver na mão.
- Caça e pesca: a carne estraga, mas dá para secar e defumar.
- Roça com sementes, colmeias com mel, previsão do tempo, chuva, neve e meteoros.
- Um mar com corais, cardumes, algas e navios afundados.
- Barcos, e uma jangada que cresce e leva uma casa em cima.
- Um jogador, ou até quatro juntos.

É uma versão de teste: há erros, e algumas coisas ainda vão mudar. A demo guarda os mundos em uma pasta só dela.

## Do que você precisa

- Windows 10 (versão 1803 ou mais nova) ou 11, de 64 bits. Ainda não testamos em um PC com Windows 10.
- Uma placa de vídeo com DirectX 12 e o driver em dia. Ainda não testamos em placas fracas, daquelas que vêm dentro do processador.
- 590 MB livres no disco para instalar. O jogo instalado ocupa 375 MB, ou até 750 MB enquanto a versão anterior fica guardada.
- Não precisa mais do Microsoft Edge WebView2.
- Teclado e mouse, ou um controle.

## Baixar e instalar

Os arquivos estão na [versão mais nova](https://github.com/martindevbr/ExplorerLycheesDemo/releases/latest).

| Arquivo | Para quê | Tamanho | SHA-256 |
|---|---|---|---|
| ExplorerLycheesDemo-Instalar.exe | jogar no Windows | 375 MB | `24a95bb575923ed0f998b8a9b2afde5087d56fc0f0a0aeebe4372b9d8e2cc8cd` |
| ExplorerLycheesDemo-Windows.zip | o mesmo jogo, sem instalador | 371 MB | `ce1c4dd7414715ff9e118c5abc7999e6003e26133c1cb4d1bffd1ab03156d257` |
| ExplorerLycheesDemo-Server-windows-x64.zip | servidor, Windows | 1,9 MB | `3fe27a7ebeec2056add639e94a5a6edf62f63c38c8db986f16a9f066725ed7f7` |
| ExplorerLycheesDemo-Server-linux-x64.tar.gz | servidor, Linux | 1,9 MB | `49c8d97607ec726ae95fab50850a991e6d24843a4f7c63d5f42c97607f84f09d` |
| ExplorerLycheesDemo-Xbox-x64.msix | Xbox Series X\|S em Dev Mode | 368 MB | `27952833ecdc413f532e2fef1bdf1ec7549dc557b4eafd1768233a83e5cc3535` |

`lista.txt` diz ao jogo qual é a versão mais nova. Você não precisa baixar esse arquivo.

1. Baixe o instalador só daqui e abra.
2. Escolha a pasta, se quiser, e clique em **Instalar**. Ele instala só para você e não pede senha de administrador.
3. Clique em **Jogar**. Leia e aceite os termos.

Prefere sem instalador? Extraia o arquivo .zip inteiro em uma pasta sua e abra **CatchLycheesDemo.exe**.

Na primeira vez o jogo demora mais para abrir, porque prepara a placa de vídeo do seu computador.

O Windows pode avisar que não conhece o programa. Antes de continuar, confira se o arquivo é o mesmo desta página. No PowerShell:

```
Get-FileHash .\ExplorerLycheesDemo-Instalar.exe
```

O resultado tem de ser igual ao SHA-256 da tabela. Se for diferente, apague o arquivo.

**Quem já jogava a demo:** instale por cima: mundos e ajustes continuam. Os mundos das versões anteriores, desde a 0.2.0, também abrem. Depois de salvar um deles aqui, não conte com abri-lo em uma versão anterior à 0.4.0. A 0.4.2 abre os mundos da 0.4.3, mas lá uma casa que só fica de pé por causa das portas ou das paredes de fundo desaba.

**Atualizar:** o jogo avisa quando há uma versão nova e abre esta página. Baixe o instalador novo e instale por cima: seus mundos e ajustes continuam. O jogo não baixa nem instala nada sozinho. Em Ajustes, Sobre, você pode desligar o aviso.

**Remover:** em Configurações do Windows, Aplicativos instalados. Seus mundos ficam guardados, a não ser que você marque que quer apagar também. Quem usou o .zip apaga a pasta.

## Qualidade dos gráficos

O jogo escolhe o nível sozinho. Em Ajustes, Gráficos, dá para trocar: **Alto**, **Médio** ou **Leve**. A resolução interna também pode ser menor que a da tela, o que ajuda em notebooks.

Em um notebook, ligue o carregador. Se ele tem duas placas de vídeo, o jogo pede a mais forte.

## Teclado e mouse

| Tecla | O que faz |
|---|---|
| A, D | andar |
| Shift | correr |
| Espaço | pular |
| W, S | subir, descer |
| C | esquivar |
| Botão esquerdo | usar, quebrar, atacar, abrir baús, portas e bancadas. Segure para o golpe forte da espada ou para puxar o arco |
| Botão direito | abrir, desfazer, cancelar um arremesso ou um tiro de arco |
| F | abrir, tirar, pegar ou soltar o remo |
| 1 a 6, roda do mouse | escolher o item |
| E | mochila e criação |
| M | mapa |
| J | diário |
| P | progresso |
| R | tocha na outra mão |
| G | trocar a flecha |
| Q | largar um. Segure para arremessar |
| Ctrl + roda | aproximar ou afastar |
| Esc | pausa |

As teclas podem ser trocadas em Ajustes.

## Controle

| Botão | O que faz |
|---|---|
| Direcional esquerdo | andar. Pouco inclinado, devagar |
| Clique no direcional esquerdo | correr, até soltar ou clicar de novo |
| Direcional esquerdo para baixo e para o lado | andar agachado |
| Direcional direito | mirar, escolher o lugar para construir ou, se você quiser, um bloco certo para quebrar |
| RT | usar o que está na mão. A ferramenta bate no que está na frente. Com um bloco na mão, segure para construir em linha |
| LT | pôr o último bloco, ou quebrar |
| A | pular |
| B | segurar: agachar. Toque rápido andando: esquivar. Cancela um arremesso ou um tiro de arco |
| X | abrir, pegar de volta, pegar ou soltar o remo |
| Y | abrir a mochila |
| LB, RB | item anterior, próximo item. Segure LB para ver todos |
| Cruz para cima | criar |
| Cruz para baixo | luz na outra mão |
| Cruz para a esquerda | largar um. Segure para arremessar |
| Cruz para a direita | próxima flecha ou diário |
| View, Menu | mapa, pausa |

Com a mochila aberta:

| Botão | O que faz |
|---|---|
| Y, um toque | levar o item escolhido para a mão |
| Y, segurar | escolher o lugar dele: um dos 6 da barra ou a outra mão |
| Y, com um baú aberto | passar o item para o outro lado |
| Clique no direcional direito | organizar a mochila e juntar os montes iguais |
| LT, RT, com um baú aberto | ir para o baú perto, anterior ou próximo |

Na criação:

| Botão | O que faz |
|---|---|
| A | criar. Segure para criar vários |
| X | criar já na mão |
| Y | ver o que dá para fazer com o item |
| Direcional direito para o lado | entrar na receita e voltar |
| B | voltar um passo, depois fechar |

Os botões também podem ser trocados em Ajustes.

## Cavar, lutar, arremessar e escalar

- **Cavar:** com o controle, segure RT: a ferramenta bate no que está na frente, ou embaixo e em cima com o direcional esquerdo. Com o mouse, ela bate no bloco que você aponta ou, se ele está longe, no que estiver no caminho. O que você construiu fica de pé, a não ser que você aponte para ele. Com água ou lava à vista atrás do bloco, a ferramenta para, a não ser que você tenha escolhido o bloco: aperte de novo para continuar.
- **Espada:** três toques seguidos dão três golpes diferentes. Segure para o golpe forte. No ar, ela desce de ponta. Correndo, ela dá uma estocada.
- **Arco:** segure para puxar a corda e solte para atirar.
- **Arremesso:** segure, mire e solte. No controle, o jogo mostra o caminho. O que cai no chão pode ser pego de volta. Comida se desfaz e vira isca.
- **Escalada:** com Agilidade 3 e uma faca de ferro na mochila, ande contra uma parede íngreme de terra ou rocha. A faca leva 4 ferros e 1 madeira, na bigorna. Fique de olho no fôlego.

Em Ajustes dá para trocar segurar e soltar por dois toques, esconder o caminho do arremesso no controle e, quando você joga sozinho, deixar o tempo mais lento ao mirar.

## Fogo, água e mundos

- **Fogo:** a chuva forte e a água apagam a tocha e a fogueira. Quando secam, elas acendem de novo sozinhas. Um teto protege.
- **Chuva longa:** na floresta a água sobe de verdade, e quem fica parado pode se afogar. Quando o aviso aparecer, suba para um lugar alto.
- **Fôlego:** só cai quando a boca fica embaixo d'água.
- **Mundo apagado:** fica 7 dias em **Mundos, Apagados**, e você pode trazê-lo de volta. Depois sai para sempre.

## Casa em terra

- **Portas e paredes de fundo sustentam o teto.** A porta vale aberta ou fechada. A parede de fundo precisa ir até o chão, ou até um piso firme, sem nenhum buraco.
- **Não faça o teto largo demais.** Reto, de madeira, com uma só fileira de blocos, sem beiral e com uma porta ou um pilar em cada ponta, ele fica firme até 14 blocos, contando as paredes. Com duas fileiras, fique em 12; com três, em 10. Com beiral, faça a casa mais estreita. Se o jogo avisar que a construção está cedendo, ponha um pilar, uma porta ou parede de fundo embaixo.
- **Use a cama uma vez:** nenhum meteoro cai a menos de 150 blocos da última cama que você usou, também na jangada. Sem a cama, a proteção acaba.

## Casa na jangada

1. Faça a jangada e ponha na água. Suba nela: você anda livre em cima.
2. Faça **Peças de jangada** (4 madeiras e 1 corda) e ponha nas pontas. Ela vai até 16 blocos de comprimento.
3. Ponha blocos, paredes de fundo, porta, cama, baú e tocha em cima, como em terra firme.
4. Olhe o peso que aparece na tela. Pesada demais, ela afunda mais na água e não aceita mais nada.
5. Para navegar, chegue perto do remo e aperte **F**. Depois use A e D. Aperte F de novo para soltar.

## Jogar junto

Até **quatro pessoas** no mesmo mundo. Todos precisam da mesma versão, a 0.4.3, e o servidor também.

Esta parte ainda está em teste. Ela foi mais testada com duas pessoas e funciona melhor na mesma rede. Quem abre o mundo deve ser quem tem o computador mais forte.

1. Quem é dono do mundo escolhe **Jogar junto**, **Abrir para amigos**, e manda o código.
2. Os outros escolhem **Jogar junto** e escrevem o código.

Na mesma rede, o mundo aparece na lista e o dono aceita quem pede para entrar.

Pela internet, o dono libera no roteador a porta TCP que o jogo mostra, quase sempre a 47624, e manda aos amigos o endereço público com o código, como o jogo explica na tela. Quem não quer mexer no roteador pode usar um servidor.

Dê o código só a quem você conhece. A conexão entre dois jogadores é direta: um pode ver o endereço de internet do outro. Ela não é cifrada, então não escreva senhas nem dados pessoais na conversa.

## Servidor

O servidor deixa um mundo aberto o tempo todo, para até quatro pessoas, sem ninguém precisar ser o dono da partida. Ele não tem janela e roda em Linux ou Windows de 64 bits. Uma máquina pequena basta: 1 processador e 1 GB de memória. Ele precisa ser da mesma versão do jogo: para a 0.4.3, troque também o servidor.

1. Rode o servidor uma vez em uma pasta vazia. Ele cria `servidor.toml` e `convite.txt`.
2. Em `servidor.toml`, preencha `endereco` com o endereço da máquina. Reinicie o servidor.
3. Libere a porta TCP 47624 no firewall da máquina.
4. Mande aos amigos a última linha de `convite.txt`.
5. No jogo: **Jogar junto**, **Servidor dedicado**, **Adicionar servidor**. Cole a linha em Endereço.

Não mostre a ninguém o arquivo `chave.pem`: ele é a identidade do seu servidor. Convide só amigos, porque quem altera o próprio jogo ainda consegue trapacear.

<!--XBOX-->
## Xbox

Só para Xbox Series X|S em **Dev Mode**, o modo de desenvolvedor da Microsoft. A demo não está na loja do Xbox e não funciona em um console comum.

1. Baixe **ExplorerLycheesDemo-Xbox-x64.msix** e **LEIA-ME-Xbox.txt** na [versão mais nova](https://github.com/martindevbr/ExplorerLycheesDemo/releases/latest).
2. Instale o pacote pelo Device Portal, como o LEIA-ME-Xbox.txt explica. Já tem a demo no console? Instale por cima, sem desinstalar.
3. No Dev Home, mude o tipo do jogo para **Game**. É preciso repetir isso depois de cada atualização.

**"Jogar junto" ainda não funciona no Xbox.** Jogamos versões anteriores em um Xbox Series X. A 0.4.3 ainda não foi testada no console, e nenhuma versão em um Series S.

<!--/XBOX-->
## Problemas conhecidos

- Ainda não testamos o novo jeito de cavar com um controle de verdade na mão, nem no Xbox.
- Em uma janela pequena (1024x768), com o controle, o texto da Bancada na tela de criação passa um pouco da moldura. A correção está em testes.
- Formigas podem montar o formigueiro em cima da cauda do foguete e cobrir parte dela com terra. A correção está em testes.
- Em computadores mais fracos, o jogo pode ficar lento em lugares com muita água, fogo ou bichos.
- A primeira abertura demora mais que as seguintes, também depois de trocar o driver da placa de vídeo.
- O Windows ou o antivírus pode desconfiar do instalador, porque ele ainda não tem assinatura da Microsoft. Confira o SHA-256 antes de abrir.
- Se o computador de quem abriu o mundo ficar sobrecarregado, os amigos podem cair. O jogo tenta voltar sozinho em alguns segundos.
- Ainda não testamos jogar pela internet entre duas casas, com internet lenta, com um servidor aberto por muitas horas, nem partidas longas. Sem servidor, alguns roteadores não deixam os amigos entrar.
- A placa de vídeo pode parar de responder. Se isso acontecer, o jogo abre de novo sozinho e volta ao último salvamento.
- Se a placa parar enquanto você joga com amigos: quem hospeda volta sozinho ao mundo, mas precisa abri-lo de novo e mandar o código novo. Quem é visitante volta ao menu e entra de novo por Jogar junto.
- Uma queda de energia ou um defeito no disco pode apagar um mundo. Em Mundos, use **Salvar cópia** para o que você não quer perder.
- A 0.4.3 não joga com a 0.4.2 nem com versões mais antigas.
- Enquanto crescem, algumas árvores ainda mostram botões de flor ou folhas pequenas soltas por um instante.
- Subindo um morro íngreme, uma estocada pode passar por baixo do inimigo. Mire nele.
- Mundos da demo podem não abrir em versões futuras.

Achou outro? Escreva para contato@hexor.com.br. Conte o que você fazia e, se puder, mande uma imagem da tela.

## Antes de jogar

Recomendamos o jogo para maiores de 16 anos, por violência, medo e conversa entre jogadores. Essa indicação é nossa. Ainda não há classificação oficial. Quem tem menos de 18 anos joga com o acordo dos pais.

**Aviso de saúde:** o jogo tem clarões, raios e explosões, que podem causar crises em quem tem epilepsia fotossensível. Se sentir tontura, visão alterada ou tremor, pare na hora e procure um médico.

## Termos de uso, em resumo

- Você pode jogar, gravar e transmitir, também em canais com anúncios.
- Não pode vender o programa, nem publicá-lo em outro lugar. Para mostrar a um amigo, mande o link desta página.
- Não pode tirar do jogo a arte, os sons ou o código para usar em outra coisa, salvo o que a lei permite.
- Os mundos que você cria são seus.
- Esta é uma versão de teste e tem erros. Seus direitos de consumidor continuam inteiros.

## Privacidade, em resumo

- Não há conta, anúncio, compra nem estatística de uso. Nós não recebemos nenhum dado do que você joga.
- Mundos, ajustes e a data em que você aceitou os termos ficam no seu computador.
- Em Jogar junto, os outros veem o nome e a aparência do seu explorador e o que você escreve. Quem se conecta direto a você pode ver o seu endereço de internet.
- Ao abrir, o jogo pergunta ao GitHub se há uma versão nova. Se houver, ele avisa e pode abrir esta página. O GitHub, que é da Microsoft, vê o seu endereço de internet e qual arquivo foi pedido. O jogo não manda nada sobre você nem sobre o que você joga. Dá para desligar em Ajustes, Sobre.

Os textos completos aparecem antes da primeira partida e depois em Ajustes, Sobre, com os créditos de imagens, fontes e sons.

---

# English

**Explorer Lychees Demo** is a 2D survival game for Windows. Earth sent one person to a new planet, much like our own. The rocket broke apart on landing. Dig, plant, build a shelter, make better tools and go deeper. The game itself is in Portuguese only.

- **What is in the demo:** everything from wood and stone up to **iron and steel**, where progress ends. You can keep playing in your world.
- **You need:** 64-bit Windows 10 (1803 or newer) or 11 and a DirectX 12 graphics card with a current driver. Not tried yet: Windows 10 and weak graphics built into the processor. WebView2 is no longer needed.
- **Install:** if you have an older version, install over it; worlds and settings stay. Download the installer from the table above, compare its SHA-256, and open it. It installs for you only, without an administrator. There is also a .zip without an installer. Windows may warn that it does not know the installer, because it is not signed. Your worlds of the older demo come over by themselves.
- **Updates:** the game tells you when there is a newer version and opens this page. Install the new one over the old; your worlds stay. You can turn the notice off in the settings.
- **New in 0.4.3:** doors and back walls now carry a house, the floating eye, the ghost and the falling stars are gone from the nights, no meteor falls within 150 blocks of the bed you used last, and the Pulse is gone. Everyone who plays together has to update, servers too: 0.4.3 does not play with 0.4.2 or older.
- **Keys:** A and D walk, Shift runs, Space jumps, left button uses and breaks, right button opens, E opens the bag, M the map, Esc pauses. Controllers work too.
- **Play together:** up to four people. Everyone needs the same version, 0.4.3, and so does the server. The owner of the world picks *Jogar junto*, *Abrir para amigos*, and sends the code. Over the internet, forward the TCP port shown in the game (usually 47624) and send your public address with the code, or run the server. This part is still in test: it has been tried most with two players and works best on the same network.
- **Xbox:** only for Xbox Series X|S in Developer Mode. You sideload ExplorerLycheesDemo-Xbox-x64.msix yourself through the Device Portal; LEIA-ME-Xbox.txt explains how, in Portuguese. Playing together does not work on the Xbox yet, and 0.4.3 has not been tried on the console.
- **Age and health:** we recommend it for ages 16 and up. This is our own advice, not an official rating. The game has flashes that may trigger seizures in people with photosensitive epilepsy.
- **Terms:** play, record and stream it freely. Do not sell it or upload it elsewhere; share the link to this page.
- **Privacy:** no account, no ads, no usage tracking, and we receive no data about your play. Players who connect directly can see each other's internet address, and that connection is not encrypted. At the start the game asks GitHub for a newer version; GitHub sees your internet address.

This is a test version and it has faults. Tell us about them: contato@hexor.com.br.

---

Feito pela [Hexor](https://hexor.com.br). Powered by Lychee Lang.
