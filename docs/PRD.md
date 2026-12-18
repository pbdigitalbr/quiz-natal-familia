# PRD — Ho Ho Quem?

> **PRD = Documento de Requisitos do Produto.** É a ficha do app, com as regras escritas antes do código.
> A IA lê este arquivo antes de qualquer tarefa. O que não estiver decidido está marcado como **[A DEFINIR]**: não deixe a IA inventar.

---

## 1. Ficha do app

**Frase da tarefa principal** (uma só):
O **organizador** entra pra **apresentar o quiz no telão** e sai com **o time campeão revelado**.

| Campo | Resposta |
|---|---|
| Problema | Um quiz de Natal para a família jogar junta, com as perguntas no telão, times competindo, até sair o time campeão. |
| Quem usa | O organizador, que monta e apresenta o jogo. A família, que joga em times: olha o telão e, no modo celular, cada time responde pelo próprio celular. |
| Tarefa principal | O organizador abre o quiz no telão e sai com o time campeão revelado. |
| Deu certo quando | O jogo chega ao fim com o time campeão revelado no telão, sem o organizador precisar parar para consertar nada no meio. |

**Tipo de pergunta:** sobre a própria família (exemplo: "quem queimou o peru em 2019?").
**Quem cria as perguntas:** só o organizador, antes da ceia.

---

## 2. O que fica pra depois

O que **não** entra nesta versão. A IA não deve construir nada desta lista.

- Cada pessoa da família mandar as próprias perguntas (versão 2).

---

## 3. Dicionário do app

| Palavra | O que significa neste app |
|---|---|
| Organizador | A pessoa que cadastra as perguntas e apresenta o jogo. |
| Time | Um grupo de uma ou mais pessoas. Família pequena joga com uma pessoa por time; família grande junta várias no mesmo time. O app só conta pontos por time. |
| Pergunta | Uma frase com quatro alternativas, uma certa. O organizador digita as quatro e marca qual é a certa. |
| Ponto | Cada acerto vale 1 ponto para o time. Erro não tira ponto. Os pontos saem sozinhos quando o organizador aperta Revelar resposta. |
| Rodada | Uma pergunta no telão. Cada time escolhe uma alternativa, sem ver a letra dos outros. O organizador aperta Revelar resposta e o app mostra a certa, o que cada time escolheu e dá os pontos sozinho. |
| Escolha | A alternativa que um time escolheu na pergunta. Fica escondida até o Revelar: o telão mostra só "Time X já escolheu". Pode ser trocada até o Revelar. |
| Revelar resposta | O botão do telão que só o organizador aperta. É o único jeito de a certa aparecer. Nada revela sozinho. |
| Duende | Quando nenhum time escolhe a certa, o duende entra sozinho no Revelar e leva o ponto da rodada. |
| Modo de jogo | Escolhido na tela inicial, antes de começar: "O organizador conduz" ou "Cada time responde pelo celular". |
| Sala | No modo celular, o código de 4 letras e o QR code que o telão mostra para os times entrarem. |
| Telão | A tela grande que a família vê: pergunta, alternativas e placar. Nunca mostra a resposta certa antes da revelação. |

---

## 3a. Modos de jogo

A tela inicial mostra os dois modos, cada um com uma explicação curta. O organizador escolhe um antes de começar.

| Modo | Como funciona | Precisa de internet? |
|---|---|---|
| O organizador conduz | Na vez de cada time (o nome do time da vez fica em destaque), o time fala a alternativa e o organizador toca nela no telão. | Não. Funciona offline. |
| Cada time responde pelo celular | O telão mostra um QR code e o código da sala. Cada time abre o link no celular, escolhe o seu time e toca na alternativa. | Sim, no telão e nos celulares. |

Como o modo celular sincroniza: PeerJS 1.5.5 (WebRTC), copiado dentro do projeto em `prototipo/vendor/`. Não tem conta em serviço nenhum nem servidor nosso. O servidor público de sinalização do PeerJS (0.peerjs.com) só apresenta os aparelhos uns aos outros; depois os dados vão direto entre telão e celular (ou por um retransmissor público do PeerJS, se a rede bloquear a ligação direta). Pela sala passam só o nome dos times, a pergunta, as alternativas e a escolha de cada time.

Se a conexão cair:
- O celular guarda a resposta e reenvia sozinho quando volta. Nada se perde se o telão ou o celular recarregar a página.
- Se a sala não funcionar, o botão "Continuar sem celulares" passa o jogo para o modo conduzido, com o mesmo placar.

---

## 3b. Regras da rodada (valem nos dois modos)

1. Escolha escondida: depois que um time escolhe, o telão mostra só "Time X já escolheu" (ou "já respondeu", no celular), nunca a letra.
2. Dá para trocar a escolha até o Revelar.
3. A resposta nunca é revelada sozinha, nem quando todos os times já escolheram. Só o organizador libera, apertando Revelar resposta no telão.
4. No Revelar, o telão mostra a certa e a lista "Time tal escolheu B". Os pontos saem sozinhos: 1 por acerto, erro não tira, time que não escolheu não ganha.
5. Duende: se nenhum time escolheu a certa, o duende entra sozinho no Revelar e leva o ponto da rodada. O organizador não precisa marcar nada.
6. Não existe marcação de acerto à mão nesta versão: os botões dos times no telão só passam a vez. Se um dia a marcação à mão voltar, ela tem que vir com o botão "Ninguém acertou, ponto pro duende", bem visível e com o mesmo destaque dos botões dos times.
7. No modo celular, antes do Revelar o celular mostra só "Resposta enviada" e nunca diz se acertou ou errou. O celular nem recebe a resposta certa antes do Revelar. Depois que o telão revela, o celular mostra "Olhe o telão!" por 1,5 segundo e só então o resultado do time.
8. Se mais de um celular responder pelo mesmo time, vale a última resposta enviada.

---

## 4. Mapa de dados

Cada dado que o app guarda. Se o app funciona sem um dado, ele não entra aqui.

| Dado | Quem cria | Quem vê | Quem edita | Sensível? |
|---|---|---|---|---|
| Perguntas e alternativas | Organizador, antes da ceia | A família, no telão, uma por vez | Só o organizador | Não |
| Resposta certa | Organizador | Só o organizador, até a pergunta ser revelada no telão | Só o organizador | Não |
| Nome dos times | Organizador | Todo mundo, no telão | Só o organizador | Não |
| Placar dos times | O jogo, sozinho, no Revelar (1 por acerto; ponto do duende quando ninguém acerta) | Todo mundo, no telão | Só o organizador (zerar ou jogar de novo) | Não |
| Modo de jogo | Organizador, na tela inicial | Organizador, no telão | Só o organizador | Não |
| Escolha de cada time na pergunta | O organizador no telão (modo conduzido) ou o time no celular (modo celular) | Ninguém até o Revelar; depois, todo mundo no telão | Quem escolheu, até o Revelar | Não |
| Código da sala | O app, no modo celular | Todo mundo, no telão e no QR code | Ninguém (o app troca sozinho se o código estiver ocupado) | Não |
| Time escolhido e resposta pendente no celular | O time, no celular | Só aquele celular | O time | Não |

Não guarda nome de pessoa, telefone nem e-mail. Não tem chave de API nem senha. O telão guarda os dados no próprio navegador; o celular guarda só o time escolhido e a resposta ainda não entregue.

---

## 5. Plano em etapas

Passos pequenos, cada um testável sozinho.

1. O organizador cadastra as perguntas (e os times). Testar.
2. A pergunta aparece no telão, sem mostrar a certa. Testar.
3. Os times ganham pontos e aparece o time campeão. Testar.
4. Cada time escolhe a alternativa no telão, escondida até o Revelar; pontos automáticos e duende quando ninguém acerta. Testar.
5. Modo "Cada time responde pelo celular": sala com QR code, resposta pelo celular, reconexão sem perder a resposta e saída para o modo conduzido. Testar.

---

## Pontos [A DEFINIR]

Perguntas que ainda precisam de resposta.

- E se dois times empatarem no fim? (O protótipo mostra "empate" com os times empatados; falta decidir se tem pergunta de desempate.)
- Onde as perguntas ficam guardadas entre o dia do cadastro e a ceia? (O protótipo guarda no navegador do computador do organizador.)
- O organizador cadastra no mesmo computador que liga no telão?
- Se o servidor público do PeerJS sair do ar na noite de Natal, o modo celular não abre (o conduzido continua). Aceitamos esse risco ou vale ter um servidor próprio no futuro?
