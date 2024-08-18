# 🏠 Bem vindos a Wiki do projeto Django Experience

Bem-vindo à página inicial da wiki do projeto Django User Registration. Aqui você encontrará uma visão geral do projeto, incluindo a comparação entre as duas versões desenvolvidas e as lições aprendidas ao longo do processo.

- Version 2.0 (que hoje está mergeada com a main)
- Version 1.0 (que está numa branch separada)

## 🔄 Comparação das Versões

📷 [Comparação com Prints](https://github.com/BelleVimercati/User_Registration/wiki/Comparacao)

### Versão 1.0 🌱

- Funcionalidade Básica: Registro e listagem de usuários.
- Tecnologias Utilizadas: Django, SQLite, HTML, CSS.
- Design da Interface: Simples, com foco na funcionalidade.
- Banco de Dados: Configuração básica, sem otimizações.
- Implementação de Validações: Mínimas, com validações de formulário básicas.
- Testes: Ausência de testes automatizados.

### Versão 2.0 🌿

- Funcionalidade Ampliada: Adição de funcionalidades extras, como atualização e exclusão de registros.
- Tecnologias Utilizadas: Django, SQLite, HTML, CSS (com uma interface mais moderna).
- Design da Interface: Refinado, com foco na experiência do usuário (UX).
- Banco de Dados: Melhorias na estrutura do banco de dados, com nova opção para otimizar desempenho.

### 📚 Lições Aprendidas (na refatoração)

#### 1. O Poder de uma Interface Amigável

A interface da versão 1.0 era funcional, mas não atraente. Ao refazer o css na versão 2.0, a usabilidade melhorou significativamente, demonstrando a importância de uma boa experiência do usuário.

#### 2. Pensar em features que auxiliem a utilização

A versão 1.0 não permitia que o usuário excluísse o banco de dados, isso só poderia ser feito direto no código. Como era uma aplicação simples, isso resultava um acumulo infinito de dados que com um simples botão na versão 2.0 resolveu.

### 📌 Próximos Passos

Infelizmente a refatoração do projeto foi feita com o único intuito de testar habilidades com css puro, portanto não está nos meus plano continuar qualquer tipo de features.
