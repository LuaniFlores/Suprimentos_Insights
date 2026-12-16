<div align="center">

# 📦 Suprimentos Insights

**Dashboard em Power BI para análise de compras: gasto, prazo de entrega e desempenho de fornecedores.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-13%20medidas-542477?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-M-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

<img src="dashboard.png" alt="Dashboard Suprimentos Insights" width="900">

</div>

---

## 🎯 Contexto

Projeto desenvolvido como **case de processo seletivo**. O desafio: transformar uma base de pedidos de compra em um painel executivo que ajude a área de **Suprimentos** a responder:

- Quanto estamos gastando e **onde** (categoria, departamento, fornecedor)?
- Os fornecedores estão **entregando no prazo**?
- Quais fornecedores concentram mais **atrasos**?
- Como o gasto **evolui ao longo do tempo**?

> ⚠️ **Os dados são fictícios**, criados apenas para este exercício. Nenhuma informação corresponde a empresas, fornecedores ou valores reais.

## 📊 O que o dashboard mostra

| Bloco | Conteúdo |
|---|---|
| **Filtros** | Departamento solicitante · Categoria · Fornecedor |
| **KPIs** | Valor dos Pedidos · Total de Pedidos · % Entregas no Prazo · Lead Time Médio · Pedidos em Aberto · Pedidos Atrasados |
| **Gasto** | Valor e % do gasto por categoria · Evolução mensal do valor dos pedidos |
| **Fornecedores** | Ranking de pedidos atrasados · Tabela com % no prazo, % do gasto, lead time e valor por fornecedor |

## 🔎 Principais insights

Sobre a base (172 pedidos emitidos de 05/01/2026 a 12/11/2026):

- 💰 **R$ 24,98 mi** em 161 pedidos válidos (os 11 cancelados ficam de fora), com ticket médio de ≈ R$ 155 mil.
- ⏱️ Só **48,1 %** das entregas realizadas chegaram no prazo, e o lead time médio é de **14,1 dias**.
- 🚨 **82 pedidos** estão atrasados (≈ 51 % do total) e outros 5 seguem em aberto.
- 🏷️ **Peças e Equipamentos** (23,2 %) e **Embalagens** (22,6 %) respondem por quase metade do gasto.
- 🏭 **Aço Forte Industrial** lidera em atrasos (8 pedidos) e entrega no prazo em apenas 27 % das vezes. **ClimaPro Refrigeração** e **CleanFactory Químicos** não tiveram nenhuma entrega dentro do prazo.

### Colunas da base

| Coluna | Descrição |
|---|---|
| `ID_Pedido` | Identificador único do pedido |
| `Data_Pedido` | Data de emissão do pedido |
| `ID_Fornecedor` / `Fornecedor` | Código e nome do fornecedor (25 fornecedores) |
| `Avaliacao_Fornecedor` | Nota de avaliação do fornecedor |
| `Categoria` | Categoria da compra (6 categorias) |
| `Departamento_Solicitante` | Área que solicitou a compra (8 departamentos) |
| `Quantidade` | Quantidade de itens |
| `Valor_Total_R$` | Valor total do pedido |
| `Data_Prevista_Entrega` / `Data_Entrega_Real` | Prazo combinado e data efetiva (vazia se não entregue) |
| `Status_Entrega` | `Entregue no prazo` · `Entregue com atraso` · `Em aberto` · `Cancelado` |
| `Dias_Atraso` | Dias de atraso sobre a data prevista (vazio em cancelados) |
| `Lead_Time_Dias` | Dias entre pedido e entrega (vazio se não entregue) |

## 🧮 Regras de negócio e medidas DAX

- Pedidos **cancelados** não entram em valor nem em contagem de pedidos.
- **% no prazo** e **lead time** consideram apenas pedidos **entregues**.
- É **atrasado** o pedido entregue com atraso *ou* em aberto com `Dias_Atraso > 0`.

| Medida | Lógica |
|---|---|
| Valor dos Pedidos | `SUM(Valor_Total_R$)` sem cancelados |
| Total de Pedidos | `DISTINCTCOUNT(ID_Pedido)` sem cancelados |
| Ticket Médio | Valor dos Pedidos ÷ Total de Pedidos |
| % do Gasto | Valor ÷ valor total no contexto filtrado (`ALLSELECTED`) |
| Pedidos Entregues | Status "no prazo" ou "com atraso" |
| Entregas no Prazo | Status "Entregue no prazo" |
| % Entregas no Prazo | Entregas no Prazo ÷ Pedidos Entregues |
| Lead Time Médio | Média de `Lead_Time_Dias` dos entregues |
| Pedidos em Aberto | Status "Em aberto" |
| Pedidos Atrasados | Entregue com atraso ou em aberto vencido |
| % Atrasados | Pedidos Atrasados ÷ Total de Pedidos |
| Atraso Médio (dias) | Média de `Dias_Atraso` dos entregues com atraso |
| Período Analisado | Texto dinâmico com menor e maior `Data_Pedido` |

Exemplo:

```dax
% Entregas no Prazo =
DIVIDE ( [Entregas no Prazo], [Pedidos Entregues], 0 )

Pedidos Atrasados =
CALCULATE (
    DISTINCTCOUNT ( Base_Suprimentos[ID_Pedido] ),
    FILTER (
        Base_Suprimentos,
        Base_Suprimentos[Status_Entrega] = "Entregue com atraso"
            || ( Base_Suprimentos[Status_Entrega] = "Em aberto"
                 && Base_Suprimentos[Dias_Atraso] > 0 )
    )
)
```

## ▶️ Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, Windows).
2. Baixe este repositório e abra `powerbi/Suprimentos_Insights.pbix`.
3. Se pedir a fonte de dados: **Transformar dados → Base_Suprimentos → Configurações da fonte de dados → Alterar origem** e selecione `Base_Suprimentos_Insights.xlsx`.
4. Clique em **Atualizar**.

## 🛠️ Tecnologias

Power BI Desktop · DAX · Power Query (M) · Excel

## 👤 Autor

**<Luani Flores>** · [LinkedIn](https://www.linkedin.com/in/luaniflores/)
