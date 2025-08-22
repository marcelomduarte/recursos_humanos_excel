# 📊 Projeto de Análise de Recursos Humanos

![Dashboard_Ativo](./assets/1_ativo.png)
![Dashboard_Contratacoes](./assets/2_contratacoes.png)
![Dashboard_Desligamentos](./assets/3_desligamentos.png)
![Dashboard_Turnover](./assets/4_turnover.png)

[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/excel) [![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=for-the-badge&logo=power-bi&logoColor=black)](https://docs.microsoft.com/en-us/power-query/) [![Power Pivot](https://img.shields.io/badge/Power_Pivot-E74C3C?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://docs.microsoft.com/en-us/power-pivot/) [![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://docs.microsoft.com/en-us/dax/)

## 🎯 Visão Geral

Analisa dados de recursos humanos, extraindo métricas críticas sobre colaboradores ativos, movimentação de pessoal (contratações e desligamentos) e indicadores de rotatividade, automatizando o monitoramento de KPIs de RH para transformar dados de gestão de pessoas em insights estratégicos para tomada de decisão.

### Desafios Enfrentados

- 4 dias para analisar dados de RH
- Ausência de padronização nos relatórios de RH
- Dificuldade de acompanhar métricas críticas como turnover
- Necessidade de insights rápidos para apoiar decisões de gestão

## 📊 KPIs de Recursos Humanos

### Indicadores Gerais (Histórico)

| Métrica | Valor | Observação |
|---------|-------|---------|
| **Ativos** | 1.093 | Número de funcionários ativos |
| **Contratações** | 1.625 | Volume de admissões ao longo do período |
| **Desligamentos** | 532 | Saídas de funcionários registradas |
| **Turnover** | 48,67% | Taxa geral de rotatividade |

### Evolução do Quadro de Funcionários

#### 2020 vs 2021 - Análise Comparativa

| Indicador | 2020 | 2021 | Variação |
|-----------|------|------|----------|
| **Funcionários Ativos** | 1.096 | 1.093 | -0,3% ⬇️ |
| **Contratações** | 240 | 136 | -43,3% ⬇️ |
| **Desligamentos** | 102 | 139 | +36,3% ⬆️ |
| **Turnover** | 9,31% | 12,72% | +36,6% ⬆️ |

**Insight Crítico:** 2021 apresentou **redução significativa** nas contratações (-43,3%) e **aumento** nos desligamentos (+36,3%), resultando em deterioração do turnover.

### Análise por Setor

#### Top 5 Setores por Volume de Funcionários

| Posição | Setor | Funcionários | % do Quadro |
|---------|-------|-------------|-------------|
| 1º | **Desenvolvimento** | 576 | 52,7% |
| 2º | **Administrativo** | 149 | 13,6% |
| 3º | **Comercial** | 106 | 9,7% |
| 4º | **Suporte** | 102 | 9,3% |
| 5º | **Marketing** | 57 | 5,2% |

#### Performance por Setor - Análise de Turnover

| Setor | Ativos | Desligamentos | Turnover | Status |
|-------|--------|---------------|----------|---------|
| **Jurídico** | 10 | 8 | 80,00% | 🔴 Crítico |
| **DBA** | 42 | 28 | 66,67% | 🔴 Crítico |
| **Dados** | 51 | 32 | 62,75% | 🔴 Crítico |
| **Administrativo** | 149 | 76 | 51,01% | 🟡 Atenção |
| **Desenvolvimento** | 576 | 293 | 50,87% | 🟡 Atenção |
| **Comercial** | 106 | 49 | 46,23% | 🟡 Atenção |
| **Suporte** | 102 | 34 | 33,33% | 🟢 Estável |
| **Marketing** | 57 | 12 | 21,05% | 🟢 Estável |

**Insight Setorial:** Apesar de **Jurídico, DBA e Dados** representarem juntos apenas **~10% do quadro total**, eles concentram **as piores taxas de retenção**. Isso indica que, mesmo setores pequenos, podem gerar alto risco estratégico pela dificuldade de manter especialistas.

### Distribuição por Escolaridade

#### Perfil Educacional do Quadro

| Nível | Ativos | % do Total | Turnover |
|-------|--------|------------|----------|
| **Superior Completo** | 342 | 31,3% | 48,25% |
| **Especialização** | 190 | 17,4% | 57,89% |
| **Ensino Técnico** | 160 | 14,6% | 60,00% |
| **Pós-graduação** | 139 | 12,7% | 46,04% |
| **Superior Incompleto** | 94 | 8,6% | 35,11% |
| **Doutor** | 88 | 8,1% | 38,64% |
| **Mestre** | 80 | 7,3% | 37,50% |

**Insight Educacional:** Profissionais com **Ensino Técnico** apresentam o **maior turnover** (60%), seguidos por **Especialização** (57,89%).

### Análise de Gênero

#### Distribuição e Retenção por Gênero

| Gênero | Ativos | Participação | Contratações | Desligamentos | Turnover |
|--------|--------|--------------|--------------|---------------|----------|
| **Masculino** | 751 | 69% | 1.105 | 354 | 47,14% |
| **Feminino** | 342 | 31% | 520 | 178 | 52,05% |

**Insight de Gênero:** Mulheres apresentam **turnover ligeiramente superior** (52,05% vs 47,14%), apesar de representarem menor parcela do quadro.

## 🚀 Resultados da Implementação

| Métrica de Gestão | Antes | Depois | Melhoria |
|------------------|-------|--------|----------|
| **Tempo de Análise RH** | 4 dias | 1 dia | 75% redução |
| **Relatórios Executivos** | Mensal | Diário | Decisão mais ágil |
| **Qualidade dos Dados** | Inconsistentes | Padronizados | Confiabilidade ↑ |
|**Gestão de RH** | Reativa | Preditiva | Antecipação de riscos |

## 📊 Arquitetura da Solução

```mermaid
graph LR
    subgraph Input ["📥 FONTE DE DADOS"]
        A["📄 data_base_rh.xlsx<br/>Base única de funcionários"]
    end
    
    subgraph ETL ["⚙️ ETL - MICROSOFT EXCEL"]
        B["🔄 Power Query"]
        C["🏗️ Power Pivot"]
        D["📊 Medidas DAX"]
    end
    
    subgraph Output ["📈 SAÍDAS"]
        E["📊 Dashboard Interativo<br/>Visualizações Dinâmicas"]
        F["📋 Tabela Dinâmica<br/>Análise Detalhada"]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    D --> F

    %% Estilização
    style Input fill:#F8FFFE,stroke:#34495E,stroke-width:2px,color:#2C3E50
    style ETL fill:#FFF8E7,stroke:#E67E22,stroke-width:2px,color:#D35400
    style Output fill:#F0F8FF,stroke:#3498DB,stroke-width:2px,color:#1565C0
    
    style A fill:#7F8C8D,stroke:#5D6D7E,stroke-width:2px,color:#FFFFFF
    
    style B fill:#F39C12,stroke:#E67E22,stroke-width:3px,color:#FFFFFF
    style C fill:#E74C3C,stroke:#C0392B,stroke-width:3px,color:#FFFFFF
    style D fill:#0078D4,stroke:#005A9D,stroke-width:3px,color:#FFFFFF
    
    style E fill:#2E86C1,stroke:#1B4F72,stroke-width:3px,color:#FFFFFF
    style F fill:#27AE60,stroke:#229954,stroke-width:3px,color:#FFFFFF
```

## 📁 Estrutura do Projeto

```text
recursos_humanos_excel/
│
├── data/
│   └── raw/                         # Dados brutos
│       └── data_base_rh.xlsx
│
├── reports/                         # Relatórios
│   ├── recursos_humanos_v1.xlsx
│   ├── resumo_rh_sem filtro.pdf
│   ├── dashboard_sem filtro.pdf
│   ├── dashboard_2020.pdf
│   └── dashboard_2021.pdf
│
├── assets/                          # Recursos visuais
│   ├── 1_ativo.png
│   ├── 2_contratacoes.png
│   ├── 3_desligamentos.png
│   └── 4_turnover.png
│
├── docs/                            # Documentação
│   └── dicionario_dados.md
│
└── README.md
```

## 📚 Dicionário de Dados

### Arquivo: `data_base_rh.xlsx`

| Campo | Tipo de Dado | Exemplo | Descrição |
|-------|-------------|---------|-----------|
| **Cadastro** | Numérico (Inteiro) | 4, 5, 7 | Número único de identificação do funcionário |
| **Gênero** | Texto (String) | Masculino, Feminino | Gênero do funcionário |
| **Nome** | Texto (String) | Kauan Alves, Melissa Melo | Nome completo do funcionário |
| **Endereço** | Texto (String) | Rua Gabriel Soares 400 | Endereço residencial completo |
| **Estado** | Texto (String) | São Paulo, Rio de Janeiro | Estado de residência |
| **CEP** | Texto (String) | 03974-140, 18103-195 | Código postal do endereço |
| **Data de Nascimento** | Data (DD/MM/AAAA) | 13/07/1965, 15/05/2000 | Data de nascimento do funcionário |
| **Cargo** | Texto (String) | Analista de Marketing, Desenvolvedor | Função/cargo exercido na empresa |
| **Setor** | Texto (String) | Marketing, Suporte, DBA | Departamento/área de atuação |
| **Escolaridade** | Texto (String) | Superior completo, Ensino técnico | Nível educacional do funcionário |
| **Data Contratação** | Data (DD/MM/AAAA) | 12/02/2016, 27/06/2020 | Data de admissão na empresa |
| **Data Desligamento** | Data (DD/MM/AAAA) | 15/07/2019, 03/04/2021 | Data de saída da empresa (campo vazio para ativos) |
| **Motivo Desligamento** | Texto (String) | Pedido de demissão pelo funcionário | Razão do desligamento (campo vazio para ativos) |

### Campos Calculados (Power Pivot - Excel)

| Campo | Tipo de Dado | Fórmula DAX | Descrição |
|-------|-------------|-------------|-----------|
| **Ativos** | Numérico (Inteiro) | `CALCULATE([Contratações]-[Desligamentos];FILTER(ALL(dCalendario);dCalendario[Date]<=MAX(dCalendario[Date])))` | Funcionários sem data de desligamento |
| **Contratações** | Numérico (Inteiro) | `COUNTROWS(DadosRH)` | Total de admissões no período |
| **Desligamentos** | Numérico (Inteiro) | `CALCULATE([Contratações];DadosRH[data_desligamento]<>BLANK();USERELATIONSHIP(dCalendario[Date];DadosRH[data_desligamento]))` | Total de saídas no período |
| **Turn Over** | Numérico (%) | `DIVIDE([Desligamentos];[Ativos];0)` | Taxa de rotatividade |
