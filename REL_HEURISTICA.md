# Relatório de Avaliação Heurística — Projeto 1

- Autor — Seneca Brito
- Projeto — Clínica Veterinária, painel para cadastrar tutores e seus pets.
- Avaliação — `frontend/` local com `backend/` local e dados fictícios.
- Navegador — Microsoft Edge 159.0, Lighthouse 13.9.1.

## Lighthouse (Acessibilidade, Desktop)

- Antes das correções — 100/100

  ![Lighthouse antes das correções](docs/s6/lighthouse-antes.png)

- Depois das correções — 100/100

  ![Lighthouse depois das correções](docs/s6/lighthouse-depois.png)

## Teste do teclado

Foi possível preencher e enviar o cadastro de tutor com Tab e Enter. Os campos e botões mostraram foco visível. A edição levou o foco ao nome. Após remover um pet, o foco ficou no corpo da página e a navegação precisou recomeçar. A correção do problema 2 direciona o foco ao título da seção após a remoção e ao campo de nome após salvar.

## Problema 1

- Onde — ações das tabelas de tutores e pets.
- O que observei — cada linha mostra os mesmos botões `Editar` e `Remover`, sem identificar o item no nome da ação.
- Heurística violada — 6, reconhecer em vez de lembrar. Acessibilidade do nome dos botões.
- Gravidade — 3
- Correção proposta — incluir o nome do tutor ou pet no nome acessível de cada botão.
- Evidência

  ![Duas linhas de pets com ações de mesmo nome](docs/s6/p3.png)

## Problema 2

- Onde — lista de pets após remover um item.
- O que observei — a linha removida desapareceu e o foco voltou ao corpo da página, mesmo com outra linha visível.
- Heurística violada — 1, visibilidade do status do sistema. Foco após uma ação da SPA e acessibilidade por teclado.
- Gravidade — 3
- Correção proposta — mover o foco para o título da seção depois de atualizar a lista. Após salvar, focar o campo de nome.
- Evidência

  ![Lista com o pet restante após a remoção](docs/s6/p2.png)

## Problema 3

- Onde — lista de pets.
- O que observei — a data de nascimento informada no cadastro não aparece na tabela. Para consultá-la, é preciso abrir a edição.
- Heurística violada — 6, reconhecer em vez de lembrar.
- Gravidade — 2
- Correção proposta — mostrar a data na lista ou oferecer uma consulta de detalhes.
- Evidência

  ![Lista sem data de nascimento e formulário de edição com a data](docs/s6/p1.png)

## Problema 4

- Onde — aviso de erro ao salvar um pet.
- O que observei — ao enviar um nome só com espaços, o aviso aparece no alto da página, longe do campo e do botão de cadastro.
- Heurística violada — 9, reconhecer, diagnosticar e sair do erro. Específico de SPA e acessibilidade para quem usa ampliação.
- Gravidade — 3
- Correção proposta — apresentar a mensagem perto do campo e levar o foco ao campo que precisa de correção.
- Evidência

  ![Aviso no topo e formulário de pet abaixo](docs/s6/p4.png)

## Problema 5

- Onde — seleção de tutor no formulário de pet.
- O que observei — as opções exibem o nome seguido de um número com `#`, sem explicar o significado desse número.
- Heurística violada — 2, correspondência com o mundo real.
- Gravidade — 1
- Correção proposta — usar um identificador compreensível, como nome e e-mail, quando houver tutores com nomes iguais.
- Evidência

  ![Tutor selecionado com número entre parênteses](docs/s6/p4.png)

## Problema 6

- Onde — formulário durante a edição de um pet.
- O que observei — o título continua `Pets` enquanto o formulário está em edição. O nome só aparece dentro do campo.
- Heurística violada — 1, visibilidade do status do sistema.
- Gravidade — 2
- Correção proposta — mostrar `Editando pet: nome` no título do formulário enquanto a edição estiver ativa.
- Evidência

  ![Formulário em edição com título genérico](docs/s6/p1.png)

## Inspeção das 10 heurísticas

| Heurística | Observação |
|---|---|
| 1 · Visibilidade do status | O título não identifica a edição e o foco se perde após remover. Problemas 2 e 6. |
| 2 · Correspondência com o mundo real | A seleção de tutor mostra números com `#`. Problema 5. |
| 3 · Controle e liberdade | A edição oferece Cancelar e a remoção pede confirmação. |
| 4 · Consistência e padrões | Tutores e pets usam os mesmos nomes e posições para as ações. |
| 5 · Prevenção de erros | Os campos obrigatórios e a confirmação de remoção ajudam a evitar erros. O erro do nome fica longe do campo. Problema 4. |
| 6 · Reconhecer em vez de lembrar | As ações se repetem e a data só aparece na edição. Problemas 1 e 3. |
| 7 · Flexibilidade e eficiência | Enter envia os formulários. As tabelas não oferecem busca. |
| 8 · Design estético e minimalista | A lista mostra a coluna de número junto aos dados de cada item. |
| 9 · Reconhecer, diagnosticar e sair do erro | A mensagem do nome é clara e aparece longe do formulário. Problema 4. |
| 10 · Ajuda e documentação | Os campos opcionais estão identificados. A data mostra o formato esperado no próprio controle. |

## Verificações da SPA

- Carregamento — as listas mostram `Carregando…` e os botões de salvar mostram `Salvando…` durante a operação.
- Avisos — as mensagens usam uma região de status. O aviso de erro fica no topo da página.
- Foco — a edição leva ao campo de nome. A remoção perdia o foco e salvar podia devolver o foco ao corpo. Problema 2.
- Erros — a mensagem aparece na página sem recarga.

## Correções feitas

| Problema | O que mudei | Commit |
|---|---|---|
| 1 | Nome acessível com a ação e o nome do item | `732c294` |
| 2 | Foco no campo de nome após salvar e no título da seção após remover | `cfceb5e` |

## Resumo

- Total de problemas — 6
- De gravidade 3 ou 4 — 3
- De acessibilidade — 3. Específicos de SPA — 3.
- Os 3 que vou levar ao Projeto 2
  1. Problema 3 — facilitar a consulta da data na lista.
  2. Problema 4 — aproximar o erro do campo e orientar a correção.
  3. Problema 6 — deixar claro qual item está sendo editado.
