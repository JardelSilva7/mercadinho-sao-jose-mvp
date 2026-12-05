# Mercadinho São José — MVP (Caderneta Digital e Controle de Perecíveis)

Sistema web desenvolvido para apoiar a gestão diária do **Mercadinho São José** (Tremembé – SP), substituindo anotações manuais em caderneta de papel e prevenindo perdas por vencimento ou ruptura de estoque.

## Conexão com os ODS
- **ODS 8 (Meta 8.3):** Apoio à gestão produtiva e sustentabilidade operacional de micro e pequenos negócios locais.
- **ODS 12 (Meta 12.3):** Redução do desperdício de alimentos perecíveis por meio de alertas preventivos de validade e estoque mínimo.

## Stack Tecnológica
- **Linguagem / Runtime:** Java 21 LTS
- **Framework:** Spring Boot 3.4.x (Spring Web MVC, Spring Data JPA, Spring Security)
- **Interface:** Thymeleaf 3.1.x + Bootstrap 5.3.x (WCAG AA, contraste >= 4,5:1, alvos >= 44x44px)
- **Banco de Dados:** PostgreSQL 16 (gerenciado em nuvem)

## Requisitos Principais
- **RF01:** Cadastro e manutenção de produtos com estoque mínimo e data de validade.
- **RF02:** Painel de alertas críticos (estoque baixo e validade <= 7 dias) com sinalização multimodal (texto + ícone + cor).
- **RF03:** Caderneta digital com lançamentos imutáveis de `COMPRA` e `PAGAMENTO` e baixa automática de estoque.
- **RF04:** Consulta de saldo devedor consolidado e extrato cronológico por cliente.
- **RNF01–RNF04:** Autenticação segura (BCrypt), proteção contra XSS/SQLi, carregamento <= 3,0s em rede simples e acessibilidade no balcão.

## Estrutura do Repositório
- `docs/requisitos-e-arquitetura.md`: Especificação técnica, modelagem de dados e rastreabilidade.
- `docs/validacao-comunidade.md`: Roteiro de validação presencial, tarefas e critérios metrificados.
- `docs/prototipo/`: Capturas das três telas principais do MVP.
- `src/`: Código-fonte da aplicação Spring Boot.# mercadinho-sao-jose-mvp