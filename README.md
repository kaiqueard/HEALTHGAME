# HEALTGAME
Modelagem e implementação de um banco de dados relacional (MySQL) para o HealthGame, uma plataforma de avaliação de jogos que classifica notas de recepção e impacto psicológico nos jogadores, com consultas analíticas, views, controle de acesso, transações e análise de índices.

## Sobre o projeto

A ideia do sistema é ajudar jogadores a entenderem como certos títulos afetam o bem-estar (se ajudam a relaxar ou se geram estresse, cansaço e ansiedade) e recomendar jogos mais adequados ao perfil de cada pessoa.

Para sustentar a plataforma, o banco organiza:
- Cadastro de usuários, coleções pessoais de jogos e preferências por tags.
- Catálogo de jogos vinculados às suas respectivas desenvolvedoras, plataformas e categorias.
- Sistema de avaliações (nota de 0 a 10 e nível de impacto psicológico de 1 a 5).
- Comunidades por jogo, postagens e um fluxo de denúncias gerenciado por moderadores.

## O que foi feito

- **Modelagem:** Diagrama Entidade-Relacionamento (DER), modelo lógico e script físico normalizado até a 3ª Forma Normal (3FN), com 15 tabelas e restrições de integridade.
- **População e Consultas:** Inserção de dados simulados e criação de queries com `JOIN`, `GROUP BY`, `HAVING`, subqueries, `VIEWs` (painel de moderação, ranking de jogos e filtros de preço) e comandos de manutenção (`UPDATE` e `DELETE`).
- **Segurança e Transações:** Controle de acesso com criação de perfis (`admin`, `moderador` e `analista`) usando `GRANT` e `REVOKE`, além de testes de atomicidade com `COMMIT` e `ROLLBACK`.
- **Otimização:** Análise de planos de execução com `EXPLAIN` para verificar o uso de índices nas consultas e definição de estratégia de backup e logs.

## Ferramentas

- MySQL
- MySQL Workbench

## Integrantes

- Kaique Eduardo de Abreu Buchoski
- Davi Sequinel Pereira
- Iago Piaceski da Silva
