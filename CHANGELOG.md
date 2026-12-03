# Histórico de versões do app

## v30 (03/12/2026)
- Líderes sempre em ordem alfabética: no quadro, nas listas de escolha e em "Líderes cadastrados". Líder novo já entra no lugar certo.

## v29 (02/12/2026)
- Tarefas com etapas mostram o ↻ apagado (alinhado com as outras linhas); ao tocar, explica que projeto não se repete e que a repetição vai em cada etapa.

## v28 (02/12/2026)
- Repetição "Todo dia" (`repetir: diaria`), logo abaixo de "Não repete": ao concluir, volta no dia seguinte.
- A próxima repetição sempre cai depois de hoje (antes podia cair no próprio dia ao concluir uma tarefa atrasada).

## v27 (02/12/2026)
- Prioridade A/B/C (campo `prio`): círculo antes do status; toque abre menu com o critério de cada letra. A em vermelho, B em dourado, C em cinza.
- Lista de cada líder e mensagem de WhatsApp ordenadas A → B → C → sem letra; dentro de cada letra vale a ordem arrastada. Itens com letra entram como "[A]" na mensagem.
- Aviso quando um líder passa de 3 tarefas A abertas.

## v26 (02/12/2026)
- Botão de repetição troca o seletor do sistema por um menu próprio, legível no tema escuro e no Windows: título, opção marcada com ✓ e dica (+7 dias, +15 dias, mesmo dia). Ícone ↻ no lugar do emoji 🔁, que aparecia como quadrado em alguns computadores.
- Listas suspensas usam as cores do tema (texto não some mais no fundo branco).

## v25 (02/12/2026)
- Botão 🔁 direto em cada linha, antes do prazo: escolhe Semanal, Quinzenal, Mensal ou Não repete, sem abrir o Editar. Fica dourado quando a tarefa repete.

## v24 (02/12/2026)
- Tarefas recorrentes: opção 🔁 Repetir (toda semana, a cada 15 dias, todo mês) ao criar e no Editar (campo `repetir`).
- Ao concluir uma recorrente, o app cria a próxima com o prazo do ciclo seguinte (campo `origem` aponta para a anterior). Se o prazo novo já tiver passado, avança até ficar em dia. O Desfazer/Reabrir apaga a cópia criada.
- Tarefas com etapas não repetem.

## v23 (26/11/2026)
- Tarefa principal marcada ✅ sai do quadro mesmo com etapas ainda abertas (essas etapas também saem). Ela aparece em Concluídas com o aviso "X ainda abertas".

## v22 (26/11/2026)
- Nova aba **Concluídas**: tudo que foi marcado ✅ sai do quadro de Tarefas e fica aqui, agrupado por mês, com data de conclusão, líder, projeto e quem entregou. Filtro por líder e botão **Reabrir**.
- Etapas feitas saem na hora do quadro, mesmo com o projeto aberto (o selo "2/5 etapas" continua mostrando o progresso).
- O app passa a gravar o dia exato da conclusão (campo `concluidaEm`). Para as tarefas antigas, a data mostrada é a da última alteração.
- Aviso "Concluída" com botão Desfazer ao marcar ✅.
- Busca: resultado já concluído leva para a aba Concluídas.

## v21 (até 26/11/2026)
- Versão trazida da conversa original. Ver `docs/projeto-gestao-tarefas-lideres.md`.
