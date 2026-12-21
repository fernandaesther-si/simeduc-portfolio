# LGPD e Proteção de Dados — SIMEDUC+

## Contextualização

O SIMEDUC+ foi concebido para integrar informações relacionadas ao acompanhamento educacional dos estudantes, envolvendo escolas, NAPE e clínicas parceiras.

Considerando o tratamento de dados pessoais e de informações relacionadas à saúde dos estudantes, o projeto deve observar as disposições da Lei Geral de Proteção de Dados Pessoais (LGPD), Lei nº 13.709/2018.

## Objetivos

- Proteger os dados pessoais dos estudantes;
- Restringir o acesso às informações conforme as responsabilidades dos usuários;
- Reduzir os riscos de exposição indevida de dados;
- Orientar o tratamento e o compartilhamento das informações;
- Promover a segurança e a confiabilidade dos registros.

## Classificação das informações

| Categoria | Exemplos |
|---|---|
| Dados pessoais | Nome, data de nascimento e identificação do estudante. |
| Dados educacionais | Escola, turma e informações sobre o acompanhamento escolar. |
| Dados pessoais sensíveis | Diagnósticos, informações de saúde e registros clínicos. |
| Dados administrativos | Encaminhamentos, registros operacionais e informações institucionais. |

## Princípios da LGPD aplicados ao projeto

| Princípio | Aplicação prevista |
|---|---|
| Finalidade | Utilização dos dados para propósitos específicos e legítimos. |
| Adequação | Compatibilidade do tratamento com a finalidade informada. |
| Necessidade | Coleta das informações necessárias ao acompanhamento dos estudantes. |
| Segurança | Adoção de medidas técnicas e administrativas de proteção. |
| Prevenção | Identificação e redução dos riscos associados ao tratamento. |
| Transparência | Disponibilização de informações claras sobre o tratamento dos dados. |
| Qualidade dos dados | Manutenção de registros corretos e atualizados. |
| Livre acesso | Garantia de consulta pelos titulares, conforme a legislação. |
| Não discriminação | Prevenção do tratamento discriminatório ilícito ou abusivo. |
| Responsabilização e prestação de contas | Demonstração das medidas adotadas para proteção dos dados. |

## Controle de acesso

O projeto contempla diferentes perfis de usuários, considerando as responsabilidades institucionais.

| Perfil | Diretriz de acesso |
|---|---|
| Administrador | Gerenciamento técnico e administrativo conforme autorização. |
| NAPE | Acompanhamento dos estudantes e gerenciamento dos encaminhamentos autorizados. |
| Coordenador escolar | Consulta e acompanhamento dos estudantes vinculados à sua instituição. |
| Clínica parceira | Acesso às informações necessárias aos atendimentos autorizados. |

As permissões devem observar o princípio do menor privilégio, restringindo o acesso às informações necessárias ao exercício de cada função.

## Medidas técnicas e administrativas

- Autenticação de usuários;
- Controle de acesso baseado em perfis (RBAC);
- Validação das permissões no servidor;
- Registro e rastreabilidade das operações;
- Proteção das credenciais de acesso;
- Procedimentos de backup e recuperação;
- Revisão periódica das permissões;
- Procedimentos de resposta a incidentes de segurança.

## Tratamento de dados de crianças e adolescentes

O tratamento das informações deve considerar o melhor interesse das crianças e dos adolescentes, conforme o artigo 14 da LGPD.

A definição das bases legais, das responsabilidades dos agentes de tratamento e das condições de compartilhamento deve ser validada pelas instituições responsáveis.

## Riscos relacionados à proteção de dados

| Risco | Medida preventiva proposta |
|---|---|
| Acesso não autorizado | Controle de permissões e autenticação. |
| Exposição de informações sensíveis | Restrição de acesso e proteção dos dados. |
| Perda de informações | Backup e procedimentos de recuperação. |
| Compartilhamento indevido | Definição de responsabilidades e regras de compartilhamento. |
| Alteração indevida de registros | Controle de permissões e trilhas de auditoria. |

## Situação dos controles

A arquitetura do projeto contempla autenticação e controle de acesso com Spring Security.

A efetividade desses controles, assim como a implementação das demais medidas de proteção, deverá ser demonstrada por testes, registros técnicos e evidências documentais.

Este documento apresenta diretrizes de proteção de dados e não constitui uma declaração de conformidade integral com a LGPD.

## Referência normativa

BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD).

https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
