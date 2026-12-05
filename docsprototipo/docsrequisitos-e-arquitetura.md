# Especificação Técnica e Arquitetura — Mercadinho São José

## 1. Arquitetura e Segurança
- **Padrão:** Monolítico MVC com camada de serviço transacional (`@Transactional`).
- **Segurança (RNF01/RNF02):** Autenticação com senhas em hash BCrypt, variáveis de ambiente externalizadas (URL JDBC, usuário e senha), queries parametrizadas via JPA e escape automático de saída no Thymeleaf (`th:text`).
- **Desempenho (RNF03):** Meta de carregamento da tela inicial <= 3,0s (mediana de 5 execuções após 1 aquecimento) em conexão móvel simples, com massa de 200 produtos, 40 clientes e 600 lançamentos.

## 2. Modelagem de Dados
- `UsuarioOperador` (`id`, `nome`, `login`, `senha_hash`, `ativo`)
- `Produto` (`id`, `nome`, `preco_venda`, `quantidade_atual`, `estoque_minimo`, `data_validade`, `ativo`)
- `Cliente` (`id`, `nome`, `apelido_referencia`, `ativo`) — minimização de dados (LGPD)
- `LancamentoCaderneta` (`id`, `id_cliente`, `id_produto`, `tipo`, `quantidade`, `valor`, `data_hora`)

## 3. Acessibilidade (RNF04)
- Tipografia base >= 16px, contraste mínimo 4,5:1, áreas de acionamento >= 44x44px, foco visível por teclado (`Tab`), `<label>` associado aos inputs e alertas multimodais (texto + ícone + cor).