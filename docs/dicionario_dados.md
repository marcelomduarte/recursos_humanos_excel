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
