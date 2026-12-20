# Segurança e Controle de Acesso — SIMEDUC+

## Contextualização

O SIMEDUC+ envolve informações educacionais e registros de atendimentos especializados. A natureza dessas informações exige cuidados com a privacidade, a segurança e o acesso aos dados.

## Autenticação e autorização

A segurança da aplicação utiliza o Spring Security para autenticação dos usuários e controle de acesso às funcionalidades.

As senhas são protegidas por meio do BCrypt, mecanismo de hash utilizado para evitar o armazenamento de senhas em texto puro.

## Perfis de acesso

| Perfil | Responsabilidade prevista |
|---|---|
| ADMIN | Administração do sistema e gerenciamento dos usuários. |
| NAPE | Acompanhamento dos estudantes, triagens e encaminhamentos. |
| COORDENADOR | Acompanhamento das demandas educacionais da escola. |
| CLINICA | Registro e acompanhamento dos atendimentos especializados. |

## Princípios de segurança

- Confidencialidade das informações;
- Integridade dos registros;
- Disponibilidade do sistema;
- Controle de acesso por perfil;
- Princípio do menor privilégio;
- Proteção dos dados pessoais.

## Proteção de dados pessoais

A evolução do SIMEDUC+ deve considerar os requisitos da Lei Geral de Proteção de Dados Pessoais (LGPD), especialmente em relação ao tratamento de informações de crianças e adolescentes e de dados relacionados à saúde.

## Riscos de segurança

| Risco | Medida de controle recomendada |
|---|---|
| Acesso não autorizado | Autenticação e autorização por perfil. |
| Exposição de credenciais | Proteção das senhas e gerenciamento seguro das configurações. |
| Vazamento de informações | Restrição de acesso e proteção dos dados. |
| Perda de registros | Rotinas de backup e recuperação. |
| Alterações indevidas | Registro de operações e trilhas de auditoria. |

## Melhorias previstas

- Aprimoramento das trilhas de auditoria;
- Revisão periódica das permissões;
- Testes de segurança da aplicação;
- Definição de rotinas de backup e recuperação;
- Avaliação dos requisitos de conformidade com a LGPD.

## Considerações

A segurança da informação deve ser considerada durante todo o ciclo de vida do projeto, desde o levantamento dos requisitos até a manutenção do sistema.
