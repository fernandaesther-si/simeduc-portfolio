# Testes e Qualidade de Software — SIMEDUC+

## Objetivo

Estabelecer critérios para a verificação das funcionalidades do SIMEDUC+, considerando a confiabilidade das informações, a segurança dos dados e a aderência aos requisitos do sistema.

## Estratégia de testes

| Tipo de teste | Finalidade |
|---|---|
| Testes unitários | Verificar componentes e regras de negócio individualmente. |
| Testes de integração | Verificar a comunicação entre os componentes da aplicação. |
| Testes funcionais | Avaliar o atendimento aos requisitos funcionais. |
| Testes de segurança | Verificar os mecanismos de autenticação e autorização. |
| Testes de usabilidade | Avaliar a facilidade de utilização das interfaces. |
| Testes de aceitação | Validar as funcionalidades com os usuários responsáveis. |
| Testes de regressão | Verificar se alterações comprometem funcionalidades existentes. |

## Plano de casos de teste

| ID | Funcionalidade | Resultado esperado |
|---|---|---|
| CT01 | Autenticação | Permitir acesso mediante credenciais válidas. |
| CT02 | Controle de acesso | Restringir funcionalidades conforme as permissões do usuário. |
| CT03 | Cadastro de estudantes | Registrar informações válidas e impedir duplicidades conforme as regras de negócio. |
| CT04 | Registro de triagem | Associar a triagem ao estudante correspondente. |
| CT05 | Encaminhamento | Registrar a solicitação de atendimento especializado. |
| CT06 | Atendimento | Vincular o atendimento ao estudante e ao encaminhamento correspondente. |
| CT07 | Prontuário | Apresentar o histórico de acompanhamento aos usuários autorizados. |
| CT08 | Relatórios | Apresentar informações coerentes com os registros armazenados. |

## Critérios de qualidade

- Adequação funcional;
- Confiabilidade das informações;
- Segurança e proteção dos dados;
- Usabilidade das interfaces;
- Eficiência de desempenho;
- Facilidade de manutenção;
- Integridade dos registros.

## Gerenciamento de defeitos

O tratamento dos defeitos identificados durante os testes deve considerar as seguintes etapas:

1. Identificação e registro do defeito;
2. Classificação da severidade e da prioridade;
3. Análise da causa;
4. Implementação da correção;
5. Reexecução dos testes;
6. Registro do resultado e encerramento.

## Indicadores de qualidade

| Indicador | Forma de cálculo |
|---|---|
| Taxa de aprovação | Testes aprovados / testes executados x 100 |
| Cobertura dos requisitos | Requisitos testados / total de requisitos x 100 |
| Taxa de resolução de defeitos | Defeitos resolvidos / defeitos registrados x 100 |
| Taxa de reabertura | Defeitos reabertos / defeitos encerrados x 100 |

## Proteção dos dados durante os testes

Os ambientes de teste devem utilizar dados fictícios ou adequadamente anonimizados, evitando a exposição de informações pessoais e sensíveis dos estudantes.

## Critérios de aceitação

A aprovação das entregas deve considerar o atendimento aos requisitos, a execução dos testes previstos, a ausência de defeitos críticos impeditivos e a validação pelos responsáveis.

## Situação da documentação

Este documento apresenta a estratégia de testes e os critérios de qualidade propostos para o SIMEDUC+.

Os resultados efetivos dos testes deverão ser registrados conforme sua execução, permitindo acompanhar a evolução da qualidade do sistema.
