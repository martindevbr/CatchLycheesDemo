# Catch Lychees Demo

Um jogo de sobrevivência em 2D para Windows. A Terra mandou uma pessoa a um planeta novo, muito parecido com o nosso. O foguete se partiu na chegada. Agora é você, uma picareta e o que o chão guarda.

Cave, plante, construa um abrigo, faça ferramentas melhores e desça cada vez mais. À noite, tenha paredes, luz e uma arma. A terra, a areia, a água e o fogo se comportam como matéria de verdade: a areia escorre, a água procura o fundo e a madeira queima.

[English below](#english)

## O que a demo tem

- Um mundo novo a cada partida, com dia e noite, bichos, plantas, cavernas e inimigos.
- O caminho da madeira e da pedra até o **ferro e o aço**. Ali o progresso da demo termina. Você pode continuar jogando no seu mundo.
- Um treinamento curto para quem nunca jogou. Dá para pular.
- Roça com sementes, colmeias com mel, previsão do tempo, chuva, neve e meteoros.
- Um mar com corais, cardumes, algas e navios afundados.
- Barcos, e uma jangada que cresce e leva uma casa em cima.
- Um jogador, ou até quatro juntos.

É uma versão de teste: há erros, e algumas coisas ainda vão mudar. A demo guarda os mundos em uma pasta só dela.

## Do que você precisa

- Windows 10 ou 11, de 64 bits.
- Uma placa de vídeo com o driver em dia. Se o jogo ficar lento, mude a Qualidade em Ajustes.
- Microsoft Edge WebView2. Ele já vem no Windows 11 e em quase todo Windows 10. Se faltar, baixe no site da Microsoft.
- Teclado e mouse, ou um controle.

## Baixar e instalar

Os arquivos do Windows e do servidor estão na [versão mais nova](https://github.com/martindevbr/CatchLycheesDemo/releases/latest). O do Xbox está na [0.1.0](https://github.com/martindevbr/CatchLycheesDemo/releases/tag/demo-0.1.0).

| Arquivo | Para quê | Tamanho | SHA-256 |
|---|---|---|---|
| CatchLycheesDemo.exe | jogar no Windows | 51 MB | `c912b8f3591a3ae6f4ff7f678d735135cd9409987501d2ef3a81799f43569acb` |
| CatchLycheesDemo-Server-windows-x64.zip | servidor, Windows | 2 MB | `1c7cee36969ad522c2d434dc0a9e10092ea9d3634512ec144687249d5cf2c4bf` |
| CatchLycheesDemo-Server-linux-x64.tar.gz | servidor, Linux | 2 MB | `80bc644c5558522031c13ca045a6f5de41123821cc6fb9cfdfa243c1339d8e04` |
| CatchLycheesDemo-Xbox.msix | Xbox em Dev Mode | 179 MB | `9fa3da700a5f8cfe19c3dc68905dfa56c29bf186ebf03f0e422048915c5d9110` |

1. Baixe o arquivo do Windows só daqui.
2. Abra o arquivo. Ele é o jogo inteiro, sem instalador.
3. Leia e aceite os termos. O jogo começa.

O Windows pode avisar que não conhece o programa. Antes de continuar, confira se o arquivo é o mesmo desta página. No PowerShell:

```
Get-FileHash .\CatchLycheesDemo.exe
```

O resultado tem de ser igual ao SHA-256 da tabela. Se for diferente, apague o arquivo.

Para remover o jogo, apague o arquivo. Seus mundos ficam no computador até você apagar cada um em Mundos.

## Teclado e mouse

| Tecla | O que faz |
|---|---|
| A, D | andar |
| Shift | correr |
| Espaço | pular |
| W, S | subir, descer |
| C | esquivar |
| Botão esquerdo | usar, quebrar, atacar, abrir baús, portas e bancadas |
| Botão direito | abrir, desfazer |
| F | abrir, tirar, pegar ou soltar o remo |
| 1 a 0, roda do mouse | escolher o item |
| E | mochila e criação |
| M | mapa |
| J | diário |
| P | progresso |
| R | tocha na outra mão |
| G | trocar a flecha |
| Q | largar |
| Ctrl + roda | aproximar ou afastar |
| Esc | pausa |

As teclas podem ser trocadas em Ajustes.

## Controle

| Botão | O que faz |
|---|---|
| Direcional esquerdo | andar. Até o fim, correr |
| Direcional direito | mirar |
| RT | usar o que está na mão |
| LT | pôr o último bloco, ou quebrar |
| A | pular |
| B | agachar. Andando, esquivar |
| X | abrir, pegar de volta, pegar ou soltar o remo |
| Y | mochila |
| LB, RB | item anterior, próximo item. Segure LB para ver todos |
| Cruz para cima | criar |
| Cruz para baixo | luz na outra mão |
| Cruz para a esquerda | largar um |
| Cruz para a direita | próxima flecha ou diário |
| View, Menu | mapa, pausa |

Os botões também podem ser trocados em Ajustes.

## Casa na jangada

1. Faça a jangada e ponha na água. Suba nela: você anda livre em cima.
2. Faça **Peças de jangada** (4 madeiras e 1 corda) e ponha nas pontas. Ela vai até 16 blocos de comprimento.
3. Ponha blocos, paredes de fundo, porta, cama, baú e tocha em cima, como em terra firme.
4. Olhe o peso que aparece na tela. Pesada demais, ela afunda mais na água e não aceita mais nada.
5. Para navegar, chegue perto do remo e aperte **F**. Depois use A e D. Aperte F de novo para soltar.

## Jogar junto

Até **quatro pessoas** no mesmo mundo. Todas precisam da mesma versão da demo.

Esta parte ainda está em teste. Ela foi mais testada com duas pessoas e funciona melhor na mesma rede. Quem abre o mundo deve ser quem tem o computador mais forte.

1. Quem é dono do mundo escolhe **Jogar junto**, **Abrir para amigos**, e manda o código.
2. Os outros escolhem **Jogar junto** e escrevem o código.

Na mesma rede, o mundo aparece na lista e o dono aceita quem pede para entrar.

Pela internet, o dono libera no roteador a porta TCP que o jogo mostra, quase sempre a 47624, e manda aos amigos o endereço público com o código, como o jogo explica na tela. Quem não quer mexer no roteador pode usar um servidor.

Dê o código só a quem você conhece. A conexão entre dois jogadores é direta: um pode ver o endereço de internet do outro. Ela não é cifrada, então não escreva senhas nem dados pessoais na conversa.

## Servidor

O servidor deixa um mundo aberto o tempo todo, para até quatro pessoas, sem ninguém precisar ser o dono da partida. Ele não tem janela e roda em Linux ou Windows de 64 bits. Uma máquina pequena basta: 1 processador e 1 GB de memória.

1. Rode o servidor uma vez em uma pasta vazia. Ele cria `servidor.toml` e `convite.txt`.
2. Em `servidor.toml`, preencha `endereco` com o endereço da máquina. Reinicie o servidor.
3. Libere a porta TCP 47624 no firewall da máquina.
4. Mande aos amigos a última linha de `convite.txt`.
5. No jogo: **Jogar junto**, **Servidor dedicado**, **Adicionar servidor**. Cole a linha em Endereço.

Não mostre a ninguém o arquivo `chave.pem`: ele é a identidade do seu servidor. Convide só amigos, porque quem altera o próprio jogo ainda consegue trapacear.

## Xbox

Só para Xbox Series X|S em **Dev Mode**, o modo de desenvolvedor da Microsoft. A demo não está na loja do Xbox e não funciona em um console comum.

1. No console, abra o Dev Home e ligue o acesso remoto.
2. No navegador do computador, abra o endereço que aparece ali e adicione o pacote desta página.
3. No Dev Home, mude o tipo do aplicativo para **Game**. Sem isso, o jogo recebe pouca memória e fica lento.

**O arquivo do Xbox ainda é o da versão 0.1.0.** As novidades da 0.1.1 não estão nele.

**Teste no Xbox: só um teste curto, em um Xbox Series X.** O jogo abriu, passou pelas telas de aviso e de aceite, entrou no mundo e rodou perto de 60 quadros por segundo em 1080p. Os botões foram enviados pela rede: ainda não testamos com um controle de verdade, nem em um Xbox Series S. Cada abertura leva uns 18 segundos. Depois de instalar ou atualizar, mude o tipo do jogo para Game no Dev Home; o LEIA-ME mostra como. Se algo der errado, escreva para contato@hexor.com.br.

É o jogo refeito para rodar direto no console, sem navegador, e está atrás da versão de Windows. O que você joga: um mundo com dia e noite, bichos, plantas, cavernas, chuva, meteoros e inimigos, da madeira até o ferro e o aço. O arquivo LEIA-ME-Xbox.txt traz os controles.

**O que ainda falta no Xbox:**

- Jogar junto.
- Lista de mundos. O jogo continua sempre no último. "Novo mundo" começa outro, e o anterior não poderá mais ser aberto.
- A queda do foguete no começo, a criação da pessoa e o treinamento.
- Pontos, níveis, provas e emblemas. As receitas até o aço já vêm abertas.
- Ler o diário e os registros encontrados.
- O painel da previsão do tempo.
- Trocar os botões, vibração e ajuda na mira.
- Alguns detalhes da imagem: as máquinas não se mexem, os baús são quase todos iguais, e as abelhas em volta das colmeias, as teias e os ninhos não aparecem.

## Problemas conhecidos

- Em computadores mais fracos, o jogo pode ficar lento em lugares com muita água, fogo ou bichos.
- A primeira abertura demora mais que as seguintes.
- Se o computador de quem abriu o mundo ficar sobrecarregado, os amigos podem cair. O jogo tenta voltar sozinho em alguns segundos.
- Pela internet, sem servidor, alguns roteadores não deixam os amigos entrar.
- Se a placa de vídeo parar de responder, o jogo tenta salvar e abrir a tela de novo. Isso pode levar alguns segundos. Se você esperava um servidor voltar, escolha o servidor de novo.
- Uma queda de energia ou um defeito no disco pode apagar um mundo. Em Mundos, use **Salvar cópia** para o que você não quer perder.
- O Windows 10 ainda não entra em servidores dedicados. Entre amigos, ele joga normalmente.
- O jogo e o servidor precisam ser da mesma versão. Quem tem a 0.1.0 não entra em um mundo da 0.1.1.
- A chuva desenhada e a luz da tocha ainda atravessam as paredes da casa na jangada.
- Se a jangada de um amigo sair do lugar enquanto a pessoa está fora, a cama dela pode ficar no mar aberto.
- Enquanto crescem, algumas árvores ainda mostram folhas soltas por um instante.
- O que está solto no chão some quando você fecha o mundo. Pegue ou guarde em um baú antes de sair.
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
- O jogo usa o Microsoft Edge WebView2, que pode enviar à Microsoft dados de diagnóstico e de segurança, conforme a política dela.

Os textos completos aparecem antes da primeira partida e depois em Ajustes, Sobre, com os créditos de imagens, fontes e sons.

---

# English

**Catch Lychees Demo** is a 2D survival game for Windows. Earth sent one person to a new planet, much like our own. The rocket broke apart on landing. Dig, plant, build a shelter, make better tools and go deeper. The game itself is in Portuguese only.

- **What is in the demo:** everything from wood and stone up to **iron and steel**, where progress ends. You can keep playing in your world.
- **You need:** 64-bit Windows 10 or 11, a graphics card with a current driver, and Microsoft Edge WebView2, which most systems already have.
- **Install:** download the Windows file from the table above, compare its SHA-256, and open it. There is no installer.
- **New in 0.1.1:** a living sea, a raft you can extend and build a house on, walking on boats, swimming zombies, better waves and slower progress. The Xbox file is still 0.1.0.
- **Keys:** A and D walk, Shift runs, Space jumps, left button uses and breaks, right button opens, E opens the bag, M the map, Esc pauses. Controllers work too.
- **Play together:** up to four people, all with the same version. The owner of the world picks *Jogar junto*, *Abrir para amigos*, and sends the code. Over the internet, forward the TCP port shown in the game (usually 47624) and send your public address with the code, or run the server. This part is still in test: it has been tried most with two players and works best on the same network.
- **Xbox:** Series X|S in Dev Mode only.
- **Age and health:** we recommend it for ages 16 and up. This is our own advice, not an official rating. The game has flashes that may trigger seizures in people with photosensitive epilepsy.
- **Terms:** play, record and stream it freely. Do not sell it or upload it elsewhere; share the link to this page.
- **Privacy:** no account, no ads, no usage tracking, and we receive no data about your play. Players who connect directly can see each other's internet address, and that connection is not encrypted. WebView2 may send diagnostic data to Microsoft.

This is a test version and it has faults. Tell us about them: contato@hexor.com.br.

---

Feito pela [Hexor](https://hexor.com.br). Powered by Lychee Lang.
