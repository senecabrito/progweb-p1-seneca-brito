# S6 · Parte A — Achados no painel de clientes

Avaliador — Seneca Brito

Inspeção do painel original no Edge. As correções correspondem aos três commits seguintes ao painel original.

| # | Onde | O que observei | Heurística | Gravidade | Correção |
|---|------|----------------|------------|-----------|----------|
| 1 | Salvar | O botão mostra `POST`. | 2 · Correspondência com o mundo real | 3 | 3 |
| 2 | Formulário | Os campos mostram `nm_cliente`, `nr_doc` e `ds_email`. | 2 · Correspondência com o mundo real | 3 | 3 |
| 3 | CPF | Nenhuma dica informa que são aceitos apenas 11 números. | 10 · Ajuda e documentação | 3 | 3 |
| 4 | CPF formatado | O campo fica vermelho e aparece um aviso pequeno com `Erro 422`, que desaparece. | 9 · Reconhecer, diagnosticar e sair do erro | 4 | 3 |
| 5 | Cadastro | Após clicar em `POST`, não aparece indicação de que o cadastro está em andamento. | 1 · Visibilidade do status | 3 | 3 |
| 6 | Edição | Ao escolher `alt`, os campos são preenchidos, mas o título e o botão continuam iguais e não há opção de cancelar. | 3 · Controle e liberdade | 3 | 3 |
| 7 | Remoção | O símbolo verde `✕` remove o cliente sem pedir confirmação. | 5 · Prevenção de erros | 4 | 3 |
| 8 | Ações | Editar aparece como `alt` e remover como um pequeno símbolo verde. | 4 · Consistência e padrões | 3 | 3 |
| 9 | Teclado | Tab passa pelos campos e pelos links `alt`, sem alcançar `POST` e `✕`. | 7 · Flexibilidade e eficiência | 4 | 3 |
| 10 | Formulário | Enter dentro de um campo não cadastra o cliente. | 7 · Flexibilidade e eficiência | 4 | 3 |
| 11 | Cabeçalho e tabela | Textos claros são difíceis de ler sobre o fundo claro. | 4 · Consistência e padrões | 3 | 2 |
| 12 | Navegação | O contorno de foco não aparece de forma visível ao percorrer os campos. | 1 · Visibilidade do status | 3 | 2 |
| 13 | Cabeçalho | A barra mostra versão, ambiente e número de requisições. | 8 · Design estético e minimalista | 2 | 3 |
| 14 | Página | A aba não tem título descritivo e os títulos pulam de nível. | 6 · Reconhecer em vez de lembrar | 2 | 1 |

## Lighthouse

Acessibilidade, Desktop, navegação em janela privada do Edge. Lighthouse 13.9.1.

- Antes dos consertos — 47/100
- Depois do passo A6 — 93/100
- Depois do passo A7 — 100/100
- Depois do passo A8 — 100/100

## Teste do teclado

- Antes — Tab percorreu os campos e links de edição. O foco não tinha contorno visível e não foi possível alcançar `POST` ou `✕`. Enter no campo não enviou.
- Após A7 — o foco ficou visível, mas `POST` e `✕` continuaram fora da sequência.
- Após A8 — o formulário e as ações usam botões nativos, com foco visível e envio por Enter.
