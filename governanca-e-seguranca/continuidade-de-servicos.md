# Plano de Continuidade de Serviços de TI — SIMEDUC+

## 1. Contextualização

O SIMEDUC+ foi concebido para integrar informações e processos relacionados ao acompanhamento educacional dos estudantes, envolvendo escolas, NAPE e clínicas parceiras.

A interrupção dos serviços tecnológicos pode comprometer o acesso às informações, o acompanhamento dos estudantes, os encaminhamentos e a continuidade dos atendimentos.

O Plano de Continuidade de Serviços de TI estabelece estratégias propostas para reduzir os impactos dessas interrupções e orientar a recuperação dos serviços.

## 2. Objetivos

- Identificar os serviços tecnológicos críticos;
- Avaliar os impactos decorrentes de interrupções;
- Estabelecer prioridades de recuperação;
- Definir procedimentos de contingência;
- Orientar a recuperação de dados e serviços;
- Estabelecer responsabilidades;
- Reduzir os impactos operacionais das indisponibilidades.

## 3. Abrangência

O plano contempla os seguintes componentes:

- Aplicação web SIMEDUC+;
- Banco de dados PostgreSQL;
- Serviços de autenticação e autorização;
- Infraestrutura de hospedagem;
- Conectividade de rede;
- Rotinas de backup;
- Processos de acompanhamento educacional;
- Registros de encaminhamentos e atendimentos.

## 4. Análise de Impacto nos Negócios (BIA)

A Business Impact Analysis (BIA) permite identificar os processos críticos e avaliar as consequências de uma eventual interrupção.

| Processo ou serviço | Impacto da interrupção | Criticidade proposta |
|---|---|---|
| Autenticação de usuários | Impossibilidade de acesso ao sistema. | Alta |
| Banco de dados | Indisponibilidade dos registros institucionais. | Crítica |
| Cadastro de estudantes | Interrupção da inclusão e atualização dos registros. | Alta |
| Triagens educacionais | Atrasos na identificação das necessidades dos estudantes. | Alta |
| Encaminhamentos | Comprometimento do fluxo entre escolas, NAPE e clínicas. | Crítica |
| Registro de atendimentos | Prejuízo ao acompanhamento dos estudantes. | Crítica |
| Relatórios gerenciais | Limitação temporária das informações para tomada de decisão. | Média |
| Dashboard | Indisponibilidade temporária dos indicadores consolidados. | Média |

A classificação deverá ser validada com os responsáveis pelos processos institucionais.

## 5. Objetivos de recuperação

### Recovery Time Objective (RTO)

Representa o tempo-alvo para restabelecimento de um serviço após sua interrupção.

### Recovery Point Objective (RPO)

Representa a perda máxima tolerável de dados, expressa em tempo.

| Serviço | RTO proposto | RPO proposto |
|---|---|---|
| Banco de dados | 4 horas | 1 hora |
| Autenticação | 4 horas | 1 hora |
| Aplicação web | 4 horas | 1 hora |
| Encaminhamentos | 4 horas | 1 hora |
| Registro de atendimentos | 4 horas | 1 hora |
| Relatórios gerenciais | 24 horas | 24 horas |
| Dashboard | 24 horas | 24 horas |

Os valores apresentados constituem metas preliminares de planejamento e não representam níveis de serviço contratados ou comprovados.

Sua viabilidade depende da infraestrutura, dos recursos disponíveis, das estratégias de backup e da validação institucional.

## 6. Cenários de interrupção

| Cenário | Possível consequência | Estratégia proposta |
|---|---|---|
| Falha no banco de dados | Indisponibilidade ou perda de registros. | Recuperação do banco de dados e restauração das informações. |
| Falha na hospedagem | Indisponibilidade da aplicação. | Acionamento do suporte e recuperação do ambiente. |
| Interrupção da internet | Impossibilidade de acesso remoto. | Utilização de procedimentos temporários de contingência. |
| Erro em atualização | Comprometimento das funcionalidades. | Retorno à versão estável da aplicação. |
| Ataque cibernético | Exposição, alteração ou indisponibilidade de informações. | Contenção, investigação e recuperação segura. |
| Exclusão acidental de dados | Perda de registros institucionais. | Recuperação mediante backups e mecanismos disponíveis. |
| Indisponibilidade da equipe técnica | Atraso na resolução de incidentes. | Documentação técnica e definição de responsáveis substitutos. |

## 7. Estratégias de continuidade

### 7.1 Backup e recuperação de dados

- Estabelecer rotinas automatizadas de backup;
- Definir mecanismos de recuperação compatíveis com os objetivos de RPO;
- Manter cópias protegidas em ambientes distintos;
- Restringir o acesso às cópias de segurança;
- Definir períodos de retenção;
- Monitorar a execução dos backups;
- Realizar testes periódicos de restauração.

### 7.2 Continuidade da aplicação

- Manter o código-fonte sob controle de versões;
- Documentar os procedimentos de implantação;
- Preservar versões estáveis da aplicação;
- Estabelecer procedimentos de rollback;
- Monitorar a disponibilidade dos serviços;
- Documentar as dependências tecnológicas.

### 7.3 Continuidade operacional

Durante a indisponibilidade do sistema, poderão ser utilizados procedimentos temporários de registro e acompanhamento, desde que previamente autorizados pela instituição.

Esses procedimentos deverão preservar a confidencialidade, a integridade e a rastreabilidade das informações.

Após o restabelecimento do sistema, os registros deverão ser conferidos e incorporados à aplicação, evitando duplicidades e inconsistências.

## 8. Fluxo de recuperação dos serviços

```mermaid
flowchart TD
    A[Identificação da interrupção] --> B[Registro da ocorrência]
    B --> C[Avaliação do impacto]
    C --> D{Ativar contingência?}
    D -->|Sim| E[Acionamento do plano de continuidade]
    D -->|Não| F[Tratamento operacional]
    E --> G[Recuperação dos serviços críticos]
    F --> H[Validação dos serviços]
    G --> H
    H --> I{Serviços validados?}
    I -->|Não| J[Correção das falhas identificadas]
    J --> H
    I -->|Sim| K[Restabelecimento das operações]
    K --> L[Comunicação aos envolvidos]
    L --> M[Registro das lições aprendidas]
```

## 9. Ordem de recuperação dos serviços

| Prioridade | Componente | Justificativa |
|---|---|---|
| 1 | Infraestrutura tecnológica | Disponibilizar o ambiente necessário à recuperação. |
| 2 | Banco de dados | Restabelecer o acesso às informações institucionais. |
| 3 | Autenticação e autorização | Garantir o acesso seguro dos usuários. |
| 4 | Aplicação e funcionalidades operacionais | Retomar os processos de acompanhamento educacional. |
| 5 | Relatórios e indicadores | Restabelecer os recursos de acompanhamento gerencial. |

A sequência poderá ser ajustada conforme as dependências técnicas e a natureza do incidente.

## 10. Responsabilidades propostas

| Parte interessada | Responsabilidade |
|---|---|
| Secretaria de Educação | Aprovar as estratégias de continuidade e disponibilizar os recursos necessários. |
| Administração do sistema | Coordenar a recuperação técnica e monitorar os serviços. |
| NAPE | Avaliar os impactos operacionais e acompanhar a retomada dos processos. |
| Coordenação escolar | Orientar os usuários e executar os procedimentos de contingência autorizados. |
| Clínicas parceiras | Manter a continuidade dos atendimentos e proteger os registros sob sua responsabilidade. |
| Usuários | Comunicar indisponibilidades e seguir os procedimentos estabelecidos. |

## 11. Plano de comunicação

| Evento | Destinatários | Informação |
|---|---|---|
| Identificação da interrupção | Administração do sistema | Descrição da ocorrência e serviços afetados. |
| Ativação da contingência | Gestores e usuários afetados | Procedimentos temporários e orientações operacionais. |
| Recuperação em andamento | Gestores responsáveis | Situação dos serviços e previsão de restabelecimento. |
| Restabelecimento | Usuários afetados | Retomada das operações e orientações complementares. |
| Encerramento | Gestores e equipe técnica | Impactos, causas identificadas e ações de melhoria. |

Incidentes envolvendo dados pessoais deverão ser avaliados conforme as obrigações legais e regulamentares aplicáveis.

## 12. Testes do plano de continuidade

| Teste proposto | Periodicidade sugerida |
|---|---|
| Verificação da execução dos backups | Diária |
| Teste de restauração do banco de dados | Trimestral |
| Simulação de indisponibilidade da aplicação | Semestral |
| Teste de recuperação do ambiente | Semestral |
| Simulação de comunicação de incidentes | Semestral |
| Revisão integral do plano de continuidade | Anual |

Os testes deverão ser realizados em condições controladas, evitando impactos indevidos sobre os serviços e os dados institucionais.

## 13. Indicadores de desempenho

| Indicador | Forma de cálculo | Meta preliminar |
|---|---|---|
| Disponibilidade dos serviços | (Tempo disponível / Tempo previsto de operação) x 100 | 99,5% |
| Taxa de sucesso dos backups | (Backups bem-sucedidos / Backups programados) x 100 | 100% |
| Cumprimento do RTO | (Recuperações dentro do RTO / Total de recuperações) x 100 | 100% |
| Cumprimento do RPO | (Recuperações dentro do RPO / Total de recuperações) x 100 | 100% |
| Taxa de sucesso dos testes de recuperação | (Testes bem-sucedidos / Testes realizados) x 100 | 100% |

As metas são propostas para avaliação. Os resultados deverão ser obtidos mediante monitoramento efetivo dos serviços.

Quando não houver ocorrências ou testes no período, os respectivos indicadores deverão ser registrados como não aplicáveis.

## 14. Melhoria contínua

Após incidentes relevantes ou testes de continuidade, recomenda-se:

- Avaliar a efetividade dos procedimentos;
- Identificar falhas e oportunidades de melhoria;
- Revisar os riscos tecnológicos;
- Atualizar os procedimentos de recuperação;
- Registrar as lições aprendidas;
- Acompanhar a execução das ações corretivas.

## 15. Controle do documento

| Informação | Descrição |
|---|---|
| Documento | Plano de Continuidade de Serviços de TI |
| Sistema | SIMEDUC+ |
| Versão | 1.0 |
| Situação | Proposta para avaliação |
| Periodicidade de revisão | Anual ou extraordinária |
| Aprovação institucional | Pendente de validação |

## 16. Referenciais normativos e metodológicos

- ISO 22301:2019 — Sistemas de gestão de continuidade de negócios.
- ISO/IEC 27001:2022 — Sistemas de gestão da segurança da informação.
- ISO/IEC 27002:2022 — Controles de segurança da informação.
- COBIT 2019 — Objetivo de gestão DSS04: Managed Continuity.
- ITIL 4 — Service Continuity Management.
- Lei nº 13.709/2018 — Lei Geral de Proteção de Dados Pessoais.

## 17. Considerações finais

O Plano de Continuidade de Serviços de TI constitui uma proposta de planejamento para reduzir os impactos de interrupções tecnológicas sobre os processos atendidos pelo SIMEDUC+.

Sua implementação depende da disponibilidade de recursos, da validação dos requisitos operacionais, da definição formal das responsabilidades e da realização de testes de recuperação.

A existência deste documento não comprova a implementação dos mecanismos de continuidade, o cumprimento das metas estabelecidas ou a certificação em normas internacionais.
