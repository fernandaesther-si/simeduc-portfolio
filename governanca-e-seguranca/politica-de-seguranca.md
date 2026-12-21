# Política de Segurança da Informação — SIMEDUC+

## 1. Contextualização

O SIMEDUC+ foi concebido para integrar informações e processos relacionados ao acompanhamento educacional dos estudantes, envolvendo escolas, NAPE e clínicas parceiras.

Considerando o tratamento de dados pessoais e sensíveis, a Política de Segurança da Informação estabelece diretrizes para a proteção das informações e a utilização responsável dos recursos tecnológicos.

## 2. Objetivos

- Proteger as informações contra acessos não autorizados;
- Preservar a integridade dos registros;
- Promover a disponibilidade dos serviços;
- Estabelecer responsabilidades relacionadas à segurança;
- Orientar o tratamento de incidentes;
- Apoiar a adequação à Lei Geral de Proteção de Dados (LGPD);
- Promover a conscientização dos usuários.

## 3. Abrangência

As diretrizes propostas aplicam-se aos usuários, profissionais, gestores e demais partes interessadas que utilizem ou administrem o SIMEDUC+.

A política contempla os dados, sistemas, bancos de dados, documentos, recursos tecnológicos e processos relacionados à aplicação.

## 4. Princípios de segurança da informação

| Princípio | Aplicação no SIMEDUC+ |
|---|---|
| Confidencialidade | Restringir o acesso às informações aos usuários autorizados. |
| Integridade | Preservar a exatidão e a consistência dos registros. |
| Disponibilidade | Possibilitar o acesso às informações e aos serviços quando necessário. |
| Autenticidade | Verificar a identidade dos usuários e a origem dos registros. |
| Rastreabilidade | Possibilitar a identificação das operações realizadas no sistema. |
| Privacidade | Proteger os dados pessoais durante seu tratamento. |

## 5. Classificação das informações

| Classificação | Descrição | Exemplos |
|---|---|---|
| Pública | Informação autorizada para divulgação. | Materiais institucionais e indicadores agregados sem identificação pessoal. |
| Interna | Informação destinada às atividades institucionais. | Procedimentos operacionais e documentos administrativos internos. |
| Confidencial | Informação cujo acesso deve ser restrito. | Cadastros de estudantes e informações pessoais. |
| Restrita | Informação que exige controles reforçados de proteção. | Laudos, prontuários e informações relacionadas à saúde dos estudantes. |

A classificação deverá considerar a natureza dos dados, a finalidade do tratamento e os possíveis impactos de sua exposição.

## 6. Gestão de identidade e controle de acesso

- Utilizar credenciais individuais;
- Conceder permissões conforme as atribuições profissionais;
- Aplicar o princípio do menor privilégio;
- Revisar periodicamente as permissões concedidas;
- Revogar acessos quando não forem mais necessários;
- Proibir o compartilhamento de credenciais;
- Registrar operações relevantes para fins de auditoria;
- Avaliar a adoção de autenticação multifator.

## 7. Perfis de acesso

| Perfil | Diretriz de acesso |
|---|---|
| ADMIN | Administração técnica do sistema e gerenciamento de usuários, conforme autorização. |
| NAPE | Acompanhamento dos processos educacionais e dos encaminhamentos autorizados. |
| COORDENADOR | Acesso às informações necessárias às atividades da unidade escolar sob sua responsabilidade. |
| CLÍNICA | Acesso aos encaminhamentos e registros necessários aos atendimentos autorizados. |

As permissões deverão considerar as atribuições de cada perfil, a vinculação institucional e a necessidade de acesso às informações.

## 8. Proteção dos dados pessoais

O tratamento dos dados deverá observar os princípios e requisitos estabelecidos pela LGPD, especialmente:

- Finalidade;
- Adequação;
- Necessidade;
- Livre acesso;
- Qualidade dos dados;
- Transparência;
- Segurança;
- Prevenção;
- Não discriminação;
- Responsabilização e prestação de contas.

O tratamento de dados de crianças e adolescentes deverá observar seu melhor interesse e as bases legais aplicáveis.

A coleta, o armazenamento e o compartilhamento das informações deverão ser limitados às finalidades institucionais autorizadas.

## 9. Segurança no desenvolvimento de software

| Diretriz | Finalidade |
|---|---|
| Validação de entradas | Reduzir falhas decorrentes de dados inadequados ou maliciosos. |
| Autorização no servidor | Impedir operações realizadas sem a permissão necessária. |
| Controle de versões | Manter o histórico das alterações realizadas no código-fonte. |
| Revisão de código | Identificar problemas técnicos e vulnerabilidades. |
| Atualização de dependências | Reduzir a exposição a vulnerabilidades conhecidas. |
| Testes de segurança | Verificar a efetividade dos mecanismos de proteção. |
| Proteção de credenciais | Evitar a exposição de senhas, tokens e chaves de acesso. |
| Comunicação segura | Proteger os dados transmitidos entre usuários e aplicação. |
| Separação de ambientes | Reduzir os riscos associados ao desenvolvimento, aos testes e à produção. |

## 10. Gestão de incidentes de segurança

O processo proposto para tratamento de incidentes contempla as seguintes etapas:

1. Identificação da ocorrência;
2. Registro e classificação do incidente;
3. Comunicação aos responsáveis;
4. Contenção dos impactos;
5. Investigação das causas;
6. Correção e recuperação dos serviços;
7. Avaliação das obrigações de comunicação;
8. Registro das lições aprendidas.

### Fluxo de tratamento de incidentes

```mermaid
flowchart TD
    A[Identificação do incidente] --> B[Registro e classificação]
    B --> C[Comunicação aos responsáveis]
    C --> D[Contenção dos impactos]
    D --> E[Investigação das causas]
    E --> F[Correção e recuperação]
    F --> G[Avaliação das obrigações de comunicação]
    G --> H[Registro das lições aprendidas]
    H --> I[Encerramento e monitoramento]
```

Quando aplicável, o controlador deverá realizar as comunicações à Autoridade Nacional de Proteção de Dados (ANPD) e aos titulares, observando os requisitos e prazos legais e regulamentares.

## 11. Backup e recuperação

- Estabelecer rotinas periódicas de backup;
- Proteger as cópias contra acessos não autorizados;
- Definir critérios de retenção;
- Realizar testes de restauração;
- Documentar os procedimentos de recuperação;
- Monitorar a execução das rotinas de backup.

## 12. Responsabilidades propostas

| Parte interessada | Responsabilidade |
|---|---|
| Secretaria de Educação | Aprovar as diretrizes institucionais e acompanhar sua aplicação. |
| Administração do sistema | Implementar e monitorar os controles técnicos de segurança. |
| NAPE | Orientar os usuários e acompanhar o tratamento das informações em seus processos. |
| Coordenação escolar | Zelar pela utilização adequada das informações sob sua responsabilidade. |
| Clínicas parceiras | Proteger os dados tratados durante os atendimentos autorizados. |
| Usuários | Cumprir as diretrizes de segurança e comunicar ocorrências suspeitas. |

## 13. Conscientização e capacitação

Propõe-se a realização de ações de orientação relacionadas aos seguintes temas:

- Utilização segura de credenciais;
- Identificação de mensagens fraudulentas;
- Proteção de dados pessoais;
- Compartilhamento responsável de informações;
- Comunicação de incidentes;
- Utilização adequada dos recursos tecnológicos.

## 14. Monitoramento e avaliação

| Indicador | Finalidade |
|---|---|
| Quantidade de incidentes de segurança | Acompanhar as ocorrências registradas. |
| Tempo médio de tratamento de incidentes | Avaliar a capacidade de resposta. |
| Percentual de acessos revisados | Monitorar a gestão das permissões. |
| Percentual de backups bem-sucedidos | Avaliar a execução das rotinas de proteção. |
| Percentual de usuários capacitados | Acompanhar as ações de conscientização. |
| Quantidade de vulnerabilidades críticas pendentes | Monitorar a exposição a riscos técnicos. |

## 15. Revisão da política

Propõe-se a revisão anual da Política de Segurança da Informação ou sempre que ocorrerem mudanças relevantes nos processos, na legislação, na arquitetura tecnológica ou nos riscos identificados.

## 16. Controle do documento

| Informação | Descrição |
|---|---|
| Documento | Política de Segurança da Informação |
| Sistema | SIMEDUC+ |
| Versão | 1.0 |
| Situação | Proposta para avaliação |
| Periodicidade de revisão | Anual ou extraordinária |
| Aprovação institucional | Pendente de validação |

## 17. Referenciais normativos e metodológicos

- Lei nº 13.709/2018 — Lei Geral de Proteção de Dados Pessoais (LGPD).
- ISO/IEC 27001:2022 — Sistemas de gestão da segurança da informação.
- ISO/IEC 27002:2022 — Controles de segurança da informação.
- ISO/IEC 27005:2022 — Gestão de riscos de segurança da informação.
- COBIT 2019 — Governança e gestão da informação e tecnologia.

## 18. Considerações finais

Esta política constitui uma proposta de diretrizes para a segurança da informação do SIMEDUC+, elaborada para apoiar o planejamento, a governança e a evolução do sistema.

Sua adoção institucional depende da análise, validação e aprovação das partes responsáveis.

A existência deste documento não comprova a implementação integral dos controles apresentados, a conformidade legal do sistema ou a certificação em normas internacionais.
