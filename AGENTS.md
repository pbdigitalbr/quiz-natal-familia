# Regras do projeto · Ho Ho Quem?

1. Antes de qualquer tarefa, leia `docs/PRD.md`. Ele é a fonte da verdade.
2. Tarefa principal: o organizador abre o quiz no telão e sai com o time campeão revelado. Toda decisão serve a ela.
3. Não construa nada da lista "O que fica pra depois": cada pessoa da família mandar as próprias perguntas.
4. Não guarde nenhum dado fora do "Mapa de dados". Nada de nome de pessoa, telefone ou e-mail.
5. A resposta certa nunca aparece no telão nem chega ao celular antes de o organizador apertar Revelar resposta. Nada revela sozinho, nem quando todos os times já escolheram.
6. Só o organizador cria e edita perguntas, times e placar. A família vê o telão e, no modo celular, só manda a escolha do próprio time.
7. Cada pergunta tem exatamente quatro alternativas e uma certa. Acerto vale 1 ponto; erro não tira ponto. Os pontos saem sozinhos no Revelar. Se nenhum time acertou, o duende leva o ponto, sem o organizador marcar nada.
8. Use as palavras do "Dicionário do app" com o sentido que está lá: organizador, time, pergunta, ponto, rodada, telão.
9. Se algo estiver marcado como [A DEFINIR] (empate, onde guardar as perguntas), pergunte antes de decidir. Não invente.
10. Siga o "Plano em etapas": uma etapa por vez. No fim de cada uma, mostre o que mudou e como testar.
11. O jogo não pode travar no meio: qualquer erro de tela tem que ter saída sem perder o placar.
12. Chaves, senhas e tokens só no arquivo `.env`. Nunca no código, nunca no navegador, nunca no GitHub.
13. Responda em português do Brasil, explicando o porquê das decisões.
14. A escolha de cada time fica escondida até o Revelar: o telão mostra só "Time X já escolheu", nunca a letra. Dá para trocar até o Revelar.
15. Não existe marcação de acerto à mão. Se um dia voltar, ela vem com o botão "Ninguém acertou, ponto pro duende", com o mesmo destaque dos botões dos times.
16. O celular nunca diz certo ou errado antes do telão: antes do Revelar mostra só "Resposta enviada".
17. O modo "O organizador conduz" funciona sem internet e é sempre a saída se a sala dos celulares falhar. Não coloque dependência de rede nele.
18. Biblioteca de fora só copiada em `prototipo/vendor/`, com versão e hash conferidos no `vendor/LEIA.md` (hoje: PeerJS 1.5.5 e qrcode-generator 2.0.4). Nada de CDN e nada de criar conta em serviço.
