# Módulos e Funcionalidades — SIMEDUC+

## Visão geral

O SIMEDUC+ foi concebido para integrar os processos de acompanhamento educacional realizados pelas escolas, pelo NAPE e pelas clínicas parceiras.

A organização do sistema em módulos permite distribuir as funcionalidades de acordo com as necessidades operacionais e as responsabilidades dos usuários.

## Módulos funcionais

| Módulo | Finalidade |
|---|---|
| Gestão de escolas | Organizar os registros das unidades escolares. |
| Gestão de estudantes | Centralizar as informações dos estudantes acompanhados. |
| Gestão de triagens | Registrar as avaliações iniciais dos estudantes. |
| Gestão de encaminhamentos | Organizar as solicitações de atendimento especializado. |
| Gestão de clínicas | Manter os registros das instituições parceiras. |
| Gestão de atendimentos | Registrar e acompanhar os atendimentos especializados. |
| Prontuário do estudante | Consolidar o histórico de acompanhamento. |
| Relatórios gerenciais | Disponibilizar informações para acompanhamento e tomada de decisão. |
| Dashboard | Apresentar indicadores relacionados aos processos de acompanhamento. |
| Gestão de usuários | Administrar usuários, perfis e permissões de acesso. |

## Integração entre os módulos

Os módulos foram planejados para compartilhar informações relacionadas ao acompanhamento dos estudantes, respeitando as responsabilidades e as permissões de cada perfil de usuário.

```mermaid
flowchart TD
    A[Gestão de escolas] --> B[Gestão de estudantes]
    B --> C[Gestão de triagens]
    C --> D[Gestão de encaminhamentos]
    E[Gestão de clínicas] --> F[Gestão de atendimentos]
    D --> F
    F --> G[Prontuário do estudante]
    G --> H[Relatórios gerenciais]
    H --> I[Dashboard]
```

## Contribuições para a gestão dos processos

- Centralização das informações;
- Padronização dos registros;
- Redução da duplicidade de dados;
- Integração entre as instituições;
- Rastreabilidade dos encaminhamentos;
- Acompanhamento dos atendimentos;
- Apoio à tomada de decisão.

## Evolução das funcionalidades

A evolução do sistema considera a necessidade de aprimorar os mecanismos de validação, consolidar o prontuário dos estudantes, ampliar os filtros de consulta e aperfeiçoar os relatórios gerenciais.

A priorização dessas melhorias deve considerar as necessidades dos usuários, os riscos, as dependências técnicas e os recursos disponíveis.

## Considerações

A documentação apresenta a organização funcional de referência do SIMEDUC+. O estágio de implementação e validação de cada funcionalidade deve ser acompanhado individualmente.
