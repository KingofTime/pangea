# Pangea

O Pangea é uma API de localização que fornece os dados de paises, estados, cidades e demais divisões geopoliticas.

Ele trabalha em dois modos, o simples traz uma interface mais amigável e é indicado para aplicações que só precisem da hierarquia pais - estado - cidade. O modo complexo permite enxergar a árvore hierarquica das divisões geopolíticas de cada país.

# Modo simples

GET /countries
GET /countries/:country_id
GET /countries/aggregations


GET /states?country_id=<country_id>
GET /states/:state_id
GET /states/aggregations

GET /cities?state_id=<state_id>
GET /cities/:city_id

# Modo Hierárquico

GET /countries?extend=hierarchy
GET /countries/:country_id?extend=hierarchy
GET /countries/aggregations?extends=hierarchy

GET /entity-types
GET /entity-types/fields

GET /entities?parent_id=<country_id|entity_id>
GET /entities/:entity_id
GET /entities/:entity_id?extends=fields

# Como usar?

1. Se cadastre no site e emita um acesso, vc receberá uma chave de acesso e um segredo
2. Conecte na sua API as credenciais