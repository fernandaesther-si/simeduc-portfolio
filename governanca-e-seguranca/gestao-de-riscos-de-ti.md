# Gestão de Riscos de TI — SIMEDUC+

## Contextualização

O SIMEDUC+ integra processos e informações relacionados ao acompanhamento educacional dos estudantes, envolvendo escolas, NAPE e clínicas parceiras.

A gestão de riscos de TI busca identificar, analisar, tratar e monitorar eventos que possam comprometer a segurança das informações, a continuidade dos serviços e os objetivos institucionais.

## Objetivos

- Identificar riscos tecnológicos e operacionais;
- Avaliar a probabilidade e o impacto dos riscos;
- Estabelecer estratégias de tratamento;
- Definir responsáveis pelo acompanhamento;
- Monitorar a efetividade dos controles;
- Apoiar a tomada de decisão.

## Metodologia de avaliação

A avaliação proposta considera duas variáveis: probabilidade de ocorrência e impacto sobre os objetivos do sistema.

### Escala de probabilidade

| Pontuação | Classificação |
|---|---|
| 1 | Muito baixa |
| 2 | Baixa |
| 3 | Moderada |
| 4 | Alta |
| 5 | Muito alta |

### Escala de impacto

| Pontuação | Classificação |
|---|---|
| 1 | Insignificante |
| 2 | Baixo |
| 3 | Moderado |
| 4 | Alto |
| 5 | Crítico |

### Cálculo do nível de risco

Nível de risco = Probabilidade × Impacto

| Pontuação | Classificação |
|---|---|
| 1 a 4 | Baixo |
| 5 a 9 | Moderado |
| 10 a 16 | Alto |
| 17 a 25 | Crítico |

## Registro preliminar de riscos

| ID | Risco | Probabilidade | Impacto | Pontuação | Classificação |
|---|---|---:|---:|---:|---|
| RTI-01 | Acesso não autorizado às informações | 4 | 5 | 20 | Crítico |
| RTI-02 | Perda de dados | 3 | 5 | 15 | Alto |
| RTI-03 | Indisponibilidade do sistema | 3 | 4 | 12 | Alto |
| RTI-04 | Exposição de dados pessoais sensíveis | 4 | 5 | 20 | Crítico |
| RTI-05 | Falhas na integração dos processos | 3 | 4 | 12 | Alto |
| RTI-06 | Erros no cadastro das informações | 4 | 3 | 12 | Alto |
| RTI-07 | Resistência dos usuários à adoção do sistema | 3 | 3 | 9 | Moderado |
| RTI-08 | Dependência de conhecimento técnico individual | 4 | 4 | 16 | Alto |
| RTI-09 | Alterações indevidas nos registros | 3 | 5 | 15 | Alto |
| RTI-10 | Desatualização das dependências de software | 3 | 4 | 12 | Alto |

## Matriz de probabilidade e impacto

| Probabilidade / Impacto | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 5 — Muito alta | 5 | 10 | 15 | 20 | 25 |
| 4 — Alta | 4 | 8 | 12 | 16 | 20 |
| 3 — Moderada | 3 | 6 | 9 | 12 | 15 |
| 2 — Baixa | 2 | 4 | 6 | 8 | 10 |
| 1 — Muito baixa | 1 | 2 | 3 | 4 | 5 |

## Estratégias de tratamento

| Estratégia | Descrição |
|---|---|
| Evitar | Eliminar a atividade ou condição que origina o risco. |
| Mitigar | Reduzir a probabilidade ou o impacto do risco. |
| Transferir | Compartilhar ou transferir parte das consequências do risco a terceiros. |
| Aceitar | Reconhecer o risco e acompanhar sua exposição. |

## Plano de tratamento dos riscos

| ID | Estratégia | Medida proposta | Responsável proposto |
|---|---|---|---|
| RTI-01 | Mitigar | Revisar permissões e testar os mecanismos de autenticação e autorização. | Administração do sistema |
| RTI-02 | Mitigar | Estabelecer rotinas de backup e testes de restauração. | Administração do sistema |
| RTI-03 | Mitigar | Monitorar a disponibilidade e estabelecer procedimentos de recuperação. | Administração do sistema |
| RTI-04 | Mitigar | Restringir o acesso e revisar os procedimentos de compartilhamento de dados. | Secretaria de Educação |
| RTI-05 | Mitigar | Validar os fluxos de trabalho e as regras de negócio. | NAPE |
| RTI-06 | Mitigar | Implementar validações e orientar os responsáveis pelos cadastros. | NAPE |
| RTI-07 | Mitigar | Realizar capacitações e acompanhar a adoção do sistema. | NAPE |
| RTI-08 | Mitigar | Documentar a arquitetura, os processos e os procedimentos técnicos. | Administração do sistema |
| RTI-09 | Mitigar | Restringir permissões e estabelecer trilhas de auditoria. | Administração do sistema |
| RTI-10 | Mitigar | Monitorar vulnerabilidades e atualizar as dependências de software. | Administração do sistema |

## Monitoramento dos riscos

O acompanhamento deve considerar:

- Alterações na probabilidade e no impacto;
- Situação das medidas de tratamento;
- Identificação de novos riscos;
- Ocorrência de incidentes;
- Efetividade dos controles;
- Avaliação dos riscos residuais;
- Necessidade de revisão das estratégias adotadas.

## Indicadores propostos

| Indicador | Finalidade |
|---|---|
| Quantidade de riscos críticos | Acompanhar a exposição aos riscos prioritários. |
| Percentual de riscos tratados | Avaliar a execução das medidas de tratamento. |
| Quantidade de incidentes de segurança | Monitorar ocorrências relacionadas à segurança. |
| Tempo médio de recuperação | Avaliar a capacidade de restabelecimento dos serviços. |
| Percentual de testes de restauração bem-sucedidos | Verificar a efetividade dos procedimentos de recuperação. |

## Periodicidade de revisão

Propõe-se a revisão mensal do registro de riscos e uma avaliação extraordinária sempre que ocorrerem mudanças relevantes na arquitetura, nos processos ou nas condições de segurança do sistema.

## Resultados esperados

- Redução da exposição aos riscos tecnológicos;
- Maior segurança das informações;
- Melhoria da continuidade dos serviços;
- Maior previsibilidade operacional;
- Fortalecimento da governança de TI;
- Melhoria da tomada de decisão.

## Situação do documento

Este documento apresenta uma avaliação preliminar dos riscos relacionados ao SIMEDUC+.

As pontuações, classificações e responsabilidades constituem estimativas propostas para planejamento e deverão ser validadas pelas partes interessadas.

As medidas de tratamento apresentadas não representam, necessariamente, controles já implementados ou testados.

## Referenciais metodológicos

- ISO 31000:2018 — Gestão de riscos: diretrizes.
- ISO/IEC 27005:2022 — Gestão de riscos de segurança da informação.
- COBIT 2019 — Governança e gestão da informação e tecnologia.
