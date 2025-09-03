# Cat-Api-Project
Projeto Java Spring Boot que consome TheCatAPI e expõe APIs REST

Descrição do Projeto:

Aplicação Spring Boot que consome a https://thecatapi.com/, salva dados de raças de gatos e imagens no banco de dados, e expõe determninadas APIs REST para consulta

Funcionalidades Principais:
- Coleta dados de raças de gatos da The Cat API
- Armazena até 3 imagens por raça
- Exposição de endpoint para buscar raças por: ID; Origem; Temperamento
- Processamento paralelo para agilizar a coleta de dados

Endpoints REST
- GET /api/breeds: Lista todas as raças
- GET /api/breeds/{id}: Busca oir ID da raça
- GET /api/breeds/origin/{origin}: Filtra por origem
- GET /api/breeds/temperament/{temperament}: Filtra por temperamento
- POST /api/data/collect: Inicia a coleta dos dados da Cat API
- GET /api/data/stats: Mostra estatísticas basicas
- GET /api/data/health: Verifica se a aplicação está no ar

Banco de dados:
- Desenvolvimento: H2 (em memória)
- Produção: PostgreSQL
- Uso de JPA para facilitar o acesso aos dados

Tecnologias
- Java 17
- Spring Boot
- Spring Data JPA
- WebCLient (WebFlux)
- Lombok
- jUnit + Mockito

