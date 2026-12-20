# Arquitetura do Sistema — SIMEDUC+

## Visão geral

O SIMEDUC+ foi concebido como uma aplicação web voltada à integração das informações e dos processos de acompanhamento educacional.

A organização da aplicação em camadas permite separar as responsabilidades relacionadas à interface, às regras de negócio e ao armazenamento das informações, facilitando a manutenção e a evolução do sistema.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Java 17 | Desenvolvimento da aplicação. |
| Spring Boot | Estruturação e configuração da aplicação. |
| Spring Security | Autenticação e controle de acesso. |
| Spring Data JPA | Persistência dos dados. |
| PostgreSQL | Gerenciamento do banco de dados. |
| Thymeleaf | Construção das interfaces web. |
| HTML e CSS | Estruturação e apresentação das interfaces. |
| Git e GitHub | Controle de versões do projeto. |

## Organização da aplicação

A arquitetura contempla a separação entre as seguintes responsabilidades:

- Apresentação das informações aos usuários;
- Tratamento das requisições;
- Processamento das regras de negócio;
- Acesso e persistência dos dados;
- Autenticação e autorização dos usuários.

## Segurança da informação

O sistema considera a necessidade de restringir o acesso às informações de acordo com as atribuições dos usuários, tendo em vista a natureza dos dados educacionais e dos registros de atendimento.

## Documentação

Este diretório reúne informações sobre a arquitetura, as tecnologias, a organização dos componentes e a estrutura de dados do SIMEDUC+.
