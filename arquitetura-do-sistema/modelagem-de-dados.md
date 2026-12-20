# Modelagem de Dados — SIMEDUC+

## Contextualização

A modelagem de dados do SIMEDUC+ considera as informações necessárias ao acompanhamento dos estudantes da rede municipal de ensino, envolvendo escolas, NAPE e clínicas parceiras.

A organização dessas informações busca reduzir a duplicidade de registros e facilitar a consulta ao histórico de acompanhamento dos estudantes.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| PostgreSQL | Gerenciamento do banco de dados relacional. |
| Spring Data JPA | Persistência e consulta das informações. |
| Java | Representação das entidades e processamento das informações. |
| SQL | Consulta e manipulação dos dados. |

## Principais entidades de negócio

| Entidade | Finalidade |
|---|---|
| Escola | Identificação das unidades escolares. |
| Aluno | Registro dos estudantes acompanhados. |
| Usuário | Identificação dos usuários do sistema. |
| Triagem | Registro das avaliações iniciais. |
| Encaminhamento | Registro das solicitações de atendimento especializado. |
| Clínica | Identificação das instituições parceiras. |
| Atendimento | Registro dos atendimentos realizados. |

## Modelo conceitual de referência

O diagrama apresenta uma visão simplificada dos relacionamentos entre as principais entidades de negócio.

```mermaid
erDiagram
    ESCOLA ||--o{ ALUNO : vincula
    ALUNO ||--o{ TRIAGEM : possui
    ALUNO ||--o{ ENCAMINHAMENTO : recebe
    ALUNO ||--o{ ATENDIMENTO : recebe
    CLINICA ||--o{ ATENDIMENTO : realiza
    ENCAMINHAMENTO ||--o{ ATENDIMENTO : origina
```

## Diretrizes para organização dos dados

- Identificação única dos registros;
- Integridade referencial entre as entidades;
- Redução da redundância das informações;
- Validação dos dados cadastrados;
- Controle de acesso às informações;
- Preservação do histórico de acompanhamento.

## Relação com os processos de negócio

A estrutura dos dados deve acompanhar os processos de trabalho das instituições envolvidas, permitindo relacionar os registros dos estudantes às triagens, aos encaminhamentos e aos atendimentos especializados.

## Melhorias previstas

- Consolidação do prontuário do estudante;
- Aprimoramento das consultas e dos filtros;
- Revisão das restrições de integridade;
- Elaboração do dicionário de dados;
- Aprimoramento das trilhas de auditoria;
- Definição de políticas de retenção e recuperação dos dados.

## Considerações

A modelagem apresentada corresponde a uma visão conceitual de referência. Os nomes das tabelas, atributos, relacionamentos e cardinalidades devem ser conferidos com a implementação do banco de dados.
