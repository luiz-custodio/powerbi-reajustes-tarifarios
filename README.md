# Power BI: reajustes tarifários de energia

Painel em Power BI que compara as tarifas de energia de cada distribuidora com as do reajuste anterior e mostra, em três páginas, quem subiu, quanto e em qual componente.

![Visão geral](imagens/01-visao-geral-claro.png)

## Que perguntas ele responde

- Quais distribuidoras já tiveram reajuste no ano e qual foi a variação média?
- Para uma distribuidora, quanto mudou cada componente da tarifa (energia, uso da rede, demanda, encargos) e como ela evoluiu desde 2016?
- Olhando todas ao mesmo tempo, onde estão as maiores altas e quedas?

## Páginas

**1. Visão geral.** Indicadores do ano, ranking da variação por distribuidora e tabela com tarifa anterior, tarifa atual e data do reajuste. O componente analisado é escolhido em um filtro.

**2. Concessionária.** Detalhe de uma distribuidora: todos os componentes lado a lado, variação absoluta e percentual, e a série histórica do componente escolhido.

![Página da concessionária](imagens/02-concessionaria-claro.png)

**3. Mapa de variações.** Matriz distribuidora por componente com cor proporcional à variação, para achar os extremos de relance. Alterna entre variação percentual e valor em R$/MWh.

![Mapa de variações](imagens/03-mapa-de-variacoes-claro.png)

## Recursos de construção

- **Tema claro e escuro no mesmo relatório**, trocado por um botão. As cores vêm de medidas DAX ligadas a uma tabela de tema, sem duplicar páginas.
- **Comparação com o reajuste anterior de cada distribuidora**, que não é necessariamente o ano anterior: a medida procura o último ano com tarifa publicada.
- **Formatação condicional** na matriz e nas tabelas (alta em azul, queda em verde).
- **Modelo em estrela** com a tabela de tarifas em formato longo (uma linha por distribuidora, ano e componente), o que permite incluir um componente novo sem mexer nos visuais.
- **Atualização por Excel:** o relatório lê uma planilha; basta acrescentar as linhas do novo reajuste e atualizar.

![Visão geral em tema escuro](imagens/01-visao-geral-escuro.png)

## Dados

Tarifas publicadas de distribuidoras brasileiras, de 2016 a 2026, consolidadas em uma planilha Excel. Não há dados de clientes nem informação confidencial.

## Arquivos

- `Reajustes.pbip`, `Reajustes.Report/` e `Reajustes.SemanticModel/`: projeto Power BI (formato PBIP).
- `imagens/`: as três páginas em tema claro e escuro, em 1920 x 1080.

---

## English

A three-page Power BI report comparing each Brazilian power distributor's current tariffs with those of its previous tariff review: yearly KPIs and ranking, a per-distributor breakdown with history since 2016, and a distributor-by-component heat map. Built with a star schema over a long-format tariff table, DAX measures for "previous review" logic, conditional formatting, and a light/dark theme switch driven by a disconnected table. Source data is public tariff information kept in an Excel workbook.
