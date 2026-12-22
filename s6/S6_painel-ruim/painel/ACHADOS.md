# Achados — Avaliação Heurística do Painel de Clientes (S6)

## Notas do Lighthouse (Accessibility)
- Original: **47**
- Após Conserto 1 (HTML semântico): 65
- Após Conserto 2 (CSS contraste e foco): 79
- Após Conserto 3 (Formulário, botões, status e foco): 100

## Problemas Encontrados

| # | Problema (o que aparece na tela) | Heurística / Critério | Gravidade (0–4) | Correção proposta |
|---|---|---|---|---|
| 1 | Página sem idioma declarado, sem `<title>` e com zoom bloqueado (`user-scalable=no`). | Acessibilidade (WCAG) | 4 | Adicionar `lang="pt-BR"`, `<title>` descritivo e remover `maximum-scale`/`user-scalable=no`. |
| 2 | Logo (`img/logo.svg`) sem texto alternativo (`alt`). | Acessibilidade (WCAG) | 3 | Adicionar `alt="Logo do Banco Digital"`. |
| 3 | Sem marcação semântica (`<header>`, `<main>`) e pulo de título de `<h1>` direto para `<h4>`. | Acessibilidade (WCAG) | 2 | Usar `<header>`, `<main>` e trocar `<h4>` por `<h2>`. |
| 4 | Cabeçalho com jargão técnico (`SISBANK :: MÓDULO CAD_CLI v0.3`, `GET /clientes`, `POST`) e linha de debug exposta. | H2 (Correspondência com o mundo real) | 3 | Trocar por linguagem do usuário ("Painel de Clientes", "Cadastrar cliente", "Salvar"). |
| 5 | Baixo contraste de cores no topo, títulos, placeholders, tabela e mensagens de erro. | Acessibilidade / H8 (Estética minimalista) | 4 | Escurecer cores de texto para atingir contraste mínimo AA (4.5:1). |
| 6 | Foco de teclado removido (`outline: none !important`), impedindo saber onde está o Tab. | Acessibilidade (Teclado) | 4 | Remover `outline: none` e adicionar `:focus-visible` visível. |
| 7 | Campos sem `<label>`, identificados apenas por placeholders técnicos (`nm_cliente`, `nr_doc`, `ds_email`). | H6 (Reconhecimento em vez de memorização) / Acessibilidade | 4 | Adicionar `<label for="...">` claro para cada campo e envolver em `<form>`. |
| 8 | Botão "POST" é uma `<div>`, remover é um `<span>` ("✕") e editar é um link "alt" — não funcionam direito no teclado. | Acessibilidade / H4 (Consistência) | 4 | Trocar por `<button type="submit">` e `<button type="button">` com texto claro ("Editar", "Remover"). |
| 9 | Erro exibe apenas `Erro 400` em texto minúsculo que some em 2 segundos, sem `aria-live`, e marca sempre o CPF de vermelho. | H1 (Visibilidade do status) / H9 (Recuperação de erros) | 3 | Exibir mensagem clara da API em região `role="status"` / `aria-live="polite"` sem sumir sozinha. |
| 10 | Botão Remover apaga o cliente na hora, sem confirmação. | H5 (Prevenção de erros) | 3 | Pedir confirmação (`confirm()`) antes de remover e devolver o foco para um ponto seguro. |