# Avaliação Heurística — Projeto 1 (Bazar & Brechó Comunitário)

## 1. Pontuação Inicial (Lighthouse — Accessibility)
- **Página principal (`http://localhost:5500/`):** `100/100`
- **Verificações manuais pendentes:** O Lighthouse indica 10 itens que exigem validação humana (navegação por teclado, ordem lógica de `tab`, gestão de foco em novos conteúdos, etc.).

## 2. Análise Heurística (Nielsen e Acessibilidade)

| # | Heurística / Critério | Onde ocorre | Gravidade (0–4) | Descrição / Observação | Sugestão / Ação |
|---|------------------------|-------------|-----------------|------------------------|-----------------|
| 1 | Reconhecimento em vez de memorização / Acessibilidade | Formulários "Nova Categoria" e "Novo Produto" | 0 | Todos os campos possuem `<label>` visível acima do input e botões com texto claro ("Salvar Categoria", "Editar", "Remover", "Recarregar"). | Manter o padrão. |
| 2 | Visibilidade do status do sistema | Submissão de formulários e botão "Recarregar" | 2 | Confirmar se há feedback visual e sonoro (`role="status"` / `aria-live="polite"`) ao criar, editar ou remover categorias/produtos. | Garantir alerta claro de sucesso/erro anunciado por leitores de ecrã. |
| 3 | Controle e liberdade do usuário | Botão "Remover" nas tabelas | 2 | Verificar se a exclusão pede confirmação antes de apagar o registo e se existe opção de cancelar a edição. | Adicionar `confirm()` na remoção e botão "Cancelar" no modo de edição. |
| 4 | Navegação e gestão de foco | Interação por teclado (`Tab` / `Enter`) | 1 | Garantir que a ordem do `Tab` segue a ordem visual e que o foco regressa ao campo principal após salvar/remover. | Validar manualmente todos os itens da lista de verificação do Lighthouse. |

## 3. Teste de Navegação por Teclado
- **O foco é visível em todos os elementos interativos?** *(Preencha com Sim/Não após testar com `Tab`)*
- **É possível concluir os fluxos principais só com `Tab`/`Enter`?** *(Preencha com Sim/Não após testar)*