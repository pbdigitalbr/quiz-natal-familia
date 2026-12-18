# Ho Ho Quem? · o quiz de Natal da família

Um quiz para a família jogar junta na ceia: as perguntas aparecem no telão, os times respondem (no telão ou no próprio celular) e, no fim, o telão revela o time campeão.

O organizador entra pra apresentar o quiz no telão e sai com o time campeão revelado.

## Como funciona

1. Antes da ceia, o organizador cadastra os times e as perguntas. As perguntas são sobre a própria família ("quem queimou o peru em 2019?"), cada uma com quatro alternativas e uma certa.
2. Antes de começar, o organizador escolhe o modo: **O organizador conduz** (você escolhe pelos times no telão, sem internet) ou **Cada time responde pelo celular** (o telão mostra um QR code para os times entrarem).
3. Na ceia, o telão mostra uma pergunta por vez e cada time escolhe uma alternativa. O telão mostra só "Time X já escolheu", sem a letra.
4. O organizador aperta **Revelar resposta**. Aparece a certa, o que cada time escolheu e os pontos saem sozinhos: 1 por acerto, erro não tira. Se ninguém acertou, o duende leva o ponto.
5. Na última pergunta, o telão mostra o placar final e o time campeão.

## Como abrir

1. Baixe o projeto (botão verde **Code** > **Download ZIP**) ou clone o repositório.
2. Abra o arquivo `prototipo/index.html` no navegador (dois cliques). Não precisa instalar nada. O modo conduzido funciona sem internet; o modo celular precisa de internet no telão e nos celulares.
3. Na tela do organizador, cadastre os times e as perguntas, ou clique em **Carregar exemplo** para testar.
4. Clique em **Começar no telão** e coloque o navegador em tela cheia.

As perguntas ficam guardadas só no navegador do computador onde foram cadastradas.

## Documentação

- `docs/PRD.md`: o que o app faz e as regras do produto.
- `AGENTS.md`: as regras pra IA que trabalha neste projeto.
- `prototipo/vendor/LEIA.md`: as duas bibliotecas do modo celular (PeerJS 1.5.5 e qrcode-generator 2.0.4), de onde vieram e como conferir.

## Status

Protótipo da aula 1 do Hangar Dev. Fica pra depois: cada pessoa da família mandar as próprias perguntas.
