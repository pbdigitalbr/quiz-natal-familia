# PRD — Quiz de Natal da família

> **PRD = Documento de Requisitos do Produto.** É a ficha do app, com as regras escritas antes do código.
> A IA lê este arquivo antes de qualquer tarefa. O que não estiver decidido está marcado como **[A DEFINIR]**: não deixe a IA inventar.

---

## 1. Ficha do app

**Frase da tarefa principal** (uma só):
O **organizador** entra pra **apresentar o quiz no telão** e sai com **o time campeão revelado**.

| Campo | Resposta |
|---|---|
| Problema | Um quiz de Natal para a família jogar junta, com as perguntas no telão, times competindo, até sair o time campeão. |
| Quem usa | O organizador, que monta e apresenta o jogo. A família, que joga em times e só olha o telão. |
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
| Ponto | Cada acerto vale 1 ponto para o time. Erro não tira ponto. |
| Rodada | Uma pergunta no telão, todos os times respondem, o organizador revela a certa e marca os pontos de quem acertou. |
| Telão | A tela grande que a família vê: pergunta, alternativas e placar. Nunca mostra a resposta certa antes da revelação. |

---

## 4. Mapa de dados

Cada dado que o app guarda. Se o app funciona sem um dado, ele não entra aqui.

| Dado | Quem cria | Quem vê | Quem edita | Sensível? |
|---|---|---|---|---|
| Perguntas e alternativas | Organizador, antes da ceia | A família, no telão, uma por vez | Só o organizador | Não |
| Resposta certa | Organizador | Só o organizador, até a pergunta ser revelada no telão | Só o organizador | Não |
| Nome dos times | Organizador | Todo mundo, no telão | Só o organizador | Não |
| Placar dos times | O jogo, quando o organizador marca o ponto | Todo mundo, no telão | Só o organizador | Não |

Não guarda nome de pessoa, telefone nem e-mail. Não tem chave de API nem senha.

---

## 5. Plano em etapas

Passos pequenos, cada um testável sozinho.

1. O organizador cadastra as perguntas (e os times). Testar.
2. A pergunta aparece no telão, sem mostrar a certa. Testar.
3. Os times ganham pontos e aparece o time campeão. Testar.

---

## Pontos [A DEFINIR]

Perguntas que ainda precisam de resposta.

- E se dois times empatarem no fim? (O protótipo mostra "empate" com os times empatados; falta decidir se tem pergunta de desempate.)
- Onde as perguntas ficam guardadas entre o dia do cadastro e a ceia? (O protótipo guarda no navegador do computador do organizador.)
- O organizador cadastra no mesmo computador que liga no telão?
