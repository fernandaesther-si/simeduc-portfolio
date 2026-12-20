# Arquitetura em Camadas — SIMEDUC+

## Visão geral

A arquitetura do SIMEDUC+ segue uma organização em camadas, separando a apresentação das informações, o processamento das regras de negócio e a persistência dos dados.

Essa estrutura facilita a manutenção do código e a evolução das funcionalidades do sistema.

## Organização das camadas

| Camada | Responsabilidade | Tecnologias |
|---|---|---|
| Apresentação | Interface e interação com os usuários. | HTML, CSS e Thymeleaf |
| Controle | Recebimento e tratamento das requisições. | Spring MVC |
| Serviço | Processamento das regras de negócio. | Java e Spring Boot |
| Persistência | Consulta e armazenamento das informações. | Spring Data JPA |
| Banco de dados | Armazenamento dos registros do sistema. | PostgreSQL |

## Representação conceitual da arquitetura

```mermaid
flowchart TD
    A[Usuários do SIMEDUC+] --> B[Camada de apresentação]
    B --> C[Camada de controle]
    C --> D[Camada de serviço]
    D --> E[Camada de persistência]
    E --> F[(PostgreSQL)]
    G[Spring Security] -.-> C
```

## Segurança da aplicação

O Spring Security é utilizado na autenticação dos usuários e no controle de acesso às funcionalidades, considerando os diferentes perfis de utilização do sistema.

## Exemplo de funcionamento

Durante o cadastro de um estudante, a interface recebe as informações preenchidas pelo usuário. A requisição é encaminhada à camada de controle, que aciona os serviços responsáveis pelo processamento das regras de negócio.

A camada de persistência realiza a comunicação com o banco de dados, permitindo o armazenamento das informações.

## Benefícios da arquitetura

- Separação de responsabilidades;
- Organização do código-fonte;
- Facilidade de manutenção;
- Reutilização de componentes;
- Redução do acoplamento;
- Possibilidade de evolução das funcionalidades.

## Evolução da arquitetura

A arquitetura poderá ser ampliada conforme as necessidades do projeto, considerando a integração por APIs REST, a evolução das interfaces e o aprimoramento dos mecanismos de segurança.
