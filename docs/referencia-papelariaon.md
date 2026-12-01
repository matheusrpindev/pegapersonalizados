# Referência: sistema PapelariaON

Levantamento da estrutura do sistema de gestão PapelariaON (papelariaon.com), usado hoje pela Pega Personalizados.
Serve de base para o nosso sistema próprio: **menos funcionalidades e mais organizado**.
Registra só estrutura (telas, campos, fluxos), sem dados de clientes.

Levantado em 01/12/2026.

---

## 1. Menu (estrutura atual)

| Área | Subitens |
|---|---|
| Dashboard | — |
| Vendas | Pedidos · Novo pedido · PDV · Calendário · Kanban |
| Produtos | Produtos · Novo produto · Arquivos digitais · Estoque das variações · Insumos · Fornecedores |
| Clientes | Clientes · Cadastrar cliente |
| Financeiro | Visão geral · Receitas · Despesas · Livro caixa |
| Relatórios | Geral · Diário · Funcionários · Notas fiscais |
| Catálogo (loja online) | Configurar · Personalizar (temas) · Cupons · Promoção · Frete · Domínio próprio |
| Configurações | Sistema · Integrações · Treinamentos · Funcionários · Indicações |
| Extras | PapelariaON Studio · Minha assinatura · Minha conta · Sair |

## 2. Dashboard

Blocos: Resumo do mês · Atenção hoje · Pedidos de hoje · Atrasados · Estoque em risco · Resumo financeiro · Alertas · Agenda · O que produzir hoje · Próximos 7 dias · Últimos pedidos · Aniversariantes.

Cards de "Atenção hoje" (atalhos filtrados para pedidos):
- Sem previsão · Aguardando pagamento · Artes pendentes · Pediram alteração · Orçamentos parados

Ações: Imprimir produção (PDF do dia) · Planejar semana · Abrir calendário · Abrir produção (Kanban).

## 3. Vendas / Pedidos

### Status do pedido
`Orçamento` → `Pendente` → `Em Produção` → `Finalizado (aguard. entrega)` → `Entregue`
Mais: `Pedido do Catálogo` (veio da loja online), `PDV` (venda rápida), `Cancelado`.

### Lista de pedidos
- Cards de contagem por status (Produção, Pendente, Orçamentos, Catálogo, Finalizados, Entregues, PDV, Cancelados).
- Cada pedido: cliente, nº, atendente, data, entrega (com selo HOJE/Atrasado), total, pago, saldo, botão "Finalizar pedido".
- Busca, filtros, tags, seleção em lote, paginação (12/24/48/100).
- Ações: Imprimir produção · Imprimir comprovantes · Exportar · Venda rápida · Criar orçamento · Novo pedido.

### Novo pedido (formulário)
Cliente (select) · Data do pedido* · Status inicial (Pendente / Em Produção / Pedido do Catálogo / Orçamento) · Previsão para produção · Previsão de entrega · Descrição.
Os itens são adicionados depois, na tela de detalhes.

### Detalhes do pedido
- Cabeçalho: nº, cliente, status, criado em, entrega.
- Ações: Editar infos · WhatsApp · Comprovante · Cupom · Emitir nota fiscal.
- Adicionar: Produto · Estoque · Item avulso · Desconto · Taxa de entrega · Pagamento · Observação · Imagem.
- Itens: Item · Preço · Qtd · Total · Editar · Remover.
- Pagamentos: lista (valor, forma, data/hora); Valor total · Pago · Sobra/Saldo.
- Resumo: Subtotal · Desconto (% ou R$) · Taxa de entrega · Total.
- Acompanhamento: link público para o cliente acompanhar.
- Aprovação de arte (aguardando/aprovada) e aprovação do orçamento.
- Comprovantes enviados pelo cliente (imagens).
- **Checklist de produção:** Arte criada · Arte aprovada · Material separado · Produção iniciada · Acabamento · Embalagem · Pronto para entrega · Feedback.
- Resultado: custos informados · resultado estimado · margem.

### Kanban
Colunas por status (Pendente, Produção, Catálogo, Finalizados) ou por tags; arrastar muda o status.
Filtros rápidos: Atrasados · Entrega hoje · Próx. 7 dias.

### Calendário
Mês com pedidos (entregas), compromissos e despesas.
Compromisso: Título* · Data* · Início · Fim · Observação.

## 4. Produtos

### Lista
Busca · categoria · filtro "no catálogo / fora do catálogo". Indicadores: total, no catálogo, em destaque.
Ações: Modelos prontos · Exportar · Importar · Catálogo Meta · Categorias · Subcategorias · Preço em massa.
Categorias atuais: Canecas, Copos, Garrafas, Squeezes, Vestuário.

### Novo produto (assistente em 4 passos)
1. **Produto:** nome, foto, categoria, subcategoria
2. **Preço:** como cobra
3. **Descrição:** o que o cliente precisa saber
4. **Ajustes finais** (opcional)

Há modelos prontos (ex.: Caneca 325 ml, Topo de bolo, Cartão de visita 1000 un.).

### Outros
- **Estoque das variações:** Produto · Variação · Estoque · Saldo · Entradas · Saídas · Última movimentação; histórico de movimentos.
- **Insumos:** materiais com custo, quantidade e alerta de mínimo (nenhum cadastrado hoje).
- **Fornecedores:** Nome* · Telefone · E-mail · CNPJ/CPF · Site · Observações.
- **Arquivos digitais:** produtos digitais com entregáveis.

## 5. Clientes
- Lista: Cliente · Contato · E-mail · Cidade/UF · nº de pedidos · Ações.
- Abas: Todos · Com pedidos em aberto · Sem pedidos.
- Importar/Exportar CSV/XLS, exclusão em lote.
- Relatório do cliente: itens mais comprados, histórico de pedidos (status, data, entrega, total, pago, saldo), WhatsApp, mensagem de aniversário.

## 6. Financeiro
- **Visão geral:** saldo hoje/7d/30d, pedidos em aberto (saldo devedor), custo de produção estimado, lucro bruto, previsão de caixa, contas a receber (vencidos, vence hoje, 1–7 dias).
- **Receitas:** automáticas (pagamentos de pedidos) + manuais. Colunas: Tipo · Descrição · Categoria · Data · Método · Valor.
- **Despesas:** Pendentes/Pagas, vencimento, categoria (37 categorias), alertas (vence hoje, atrasadas, 7 dias).
- **Livro caixa:** por dia/mês, entradas, saídas, saldo, acumulado; modo caixa (realizado) ou previsto.
- Formas de pagamento: PIX · Dinheiro · Cartão crédito · Cartão débito · Boleto · Shopee/ML/Elo7 · iFood · Faturado · Outros.

## 7. Relatórios
- **Geral:** produtos mais vendidos, por forma de pagamento, por cliente, despesas por categoria, lucro/margem por item.
- **Diário:** checklist do dia, caixa do dia, o que pagar hoje, entregas de hoje, atrasados, itens a produzir, insumos críticos.
- **Funcionários:** pedidos, itens, recebido e ticket médio por atendente.
- **Notas fiscais:** emissão e histórico de NF (depende de configuração fiscal).

## 8. Catálogo (loja online)
- Link público do catálogo, ordem dos produtos, destaques, banners.
- Temas visuais.
- Cupons: código, desconto, aplicação, validade, limite de uso, status.
- Promoção geral: nome, % de desconto, início/fim, banner popup.
- Frete: combinar no WhatsApp, retirada no local, entrega própria por cidade/bairro/região com taxa e prazo, frete grátis acima de X, pedido mínimo.
- Domínio próprio.

## 9. Configurações
- Perfil e marca: nome, CPF/CNPJ, e-mail, WhatsApp, endereço, cidade/UF, logo.
- PIX: tipo de chave, chave, beneficiário; desconto no PIX no catálogo.
- Quantidade mínima no carrinho; Pixel do Facebook e Google Ads.
- Segurança: pedir senha ao excluir pedido.
- Modo férias (datas e mensagem).
- Abas: Produção · Acompanhamento · WhatsApp · Fiscal · Comprovante · Avançado.
- Funcionários: login por e-mail, permissões.

---

## Observações para o nosso sistema
- O PapelariaON tem muitas funções repetidas em vários lugares (ex.: atalhos de pedidos em 4 telas, relatórios espalhados entre Financeiro e Relatórios).
- Funções sem uso hoje na conta: Insumos (0 cadastrados), Arquivos digitais, Notas fiscais (não configurada), Despesas (R$ 0).
- Uso real: pedidos (≈170 ativos/entregues), 130 clientes, 666 produtos (24 no catálogo), recebimentos via PIX.

_As instruções do que entra ou não no nosso site serão adicionadas abaixo._

## Decisões / instruções
_(a preencher)_
