# AcolheMente

Requisitos: Java 17, Maven, Docker.

1. `docker compose up -d` (sobe o PostgreSQL)
2. `mvn spring-boot:run`
3. Abra http://localhost:8080

Variaveis de ambiente: DB_USER, DB_PASSWORD, ADMIN_USER, ADMIN_PASSWORD (troque os padroes!).

Rotas: GET /api/perguntas, GET /api/instituicoes?cidade=, POST /api/triagem,
e (login Basic) POST/PUT/DELETE /api/admin/instituicoes.

LGPD: a triagem guarda so pontuacao e faixa (sem identificacao); use HTTPS em producao;
substitua as instituicoes EXEMPLO por dados reais do CNES/DATASUS (config/DataSeeder.java).
