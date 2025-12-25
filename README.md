# CatalogBuddy

**Objetivo:** Construir uma API de catálogo com produtos e categorias, incluindo paginação, ordenação e filtros, usando Spring.

## Requisitos obrigatórios (todos devem ser usados):

- Spring Boot + Spring Web.
- Spring Data JPA com H2 (perfil `dev`) e seed de dados via `CommandLineRunner`.
- Validações com Bean Validation.
- Paginação e ordenação usando ``Pageable`` nos endpoints de listagem.
- Tratamento global de exceções com `@ControllerAdvice` e `@ExceptionHandler`.

## Domínio:

- `Category (id, name)`
- `Product (id, name, price, category)` — relação `Many-to-One` obrigatória.

## Funcionalidades:

- CRUD completo de `Category` e `Product`.
- `GET /products` com filtros opcionais:
  - `name` (contém, case-insensitive)
  - `minPrice` e `maxPrice`
  - `categoryId`
  - `page`, `size`, `sort` (ex.: `sort=price,desc`)
- Não permitir `price <= 0`. Categoria deve existir ao criar/atualizar produto.

## Entradas/Saídas (exemplos):
```json lines
// POST /categories
{
  "name": "Phones"
}
// 201 -> { "id": 1, "name": "Phones" }

// POST /products
{ 
  "name": "Galaxy S", 
  "price": 3500.00, 
  "categoryId": 1
}
// 201 -> { "id": 10, "name": "Galaxy S", "price": 3500.0, "category": { "id": 1, "name": "Phones" } }

// GET /products?name=gal&page=0&size=2&sort=price,desc
{
  "content":[
    {
      "id":10,
      "name":"Galaxy S",
      "price":3500.0,
      "category":{
        "id":1,
        "name":"Phones"
      }
    },
    {
      "id":7,
      "name":"Galactic Case",
      "price":99.9,
      "category":{
        "id":2,
        "name":"Accessories"
      }
    }
  ],
  "pageable":{
    "...":"..."
  },
  "totalElements":5,
  "totalPages":3
}
```

## Regras de negócio obrigatórias:

- Nome de produto entre 3–120 caracteres.
- `Category` não pode ser removida se houver `Product` associado (responder `409`).
- Mensagens de erro padronizadas (timestamp, status, error, path).

## Bônus (opcional):

- Cache de leitura de categorias (`@EnableCaching` + `@Cacheable`).
- Filtro por faixa de preço usando `Specification/Criteria`.
- Testes: `@DataJpaTest` para repositórios e `@SpringBootTest` para casos de integração.