# Introdução

Esta wiki visa apresentar um esboço conciso de um produto mínimo viável (MVP) para a solução em questão. O esboço inclui a definição de uma pilha tecnológica e um rol de funcionalidades com descrições detalhadas, esboçando um produto mínimo que está pronto para ser lançado em produção e sujeito a melhorias contínuas.

## Pilha Tecnológica

Definir uma pilha tecnológica enxuta e composta de ferramentas e soluções simples é crucial para o sucesso no desenvolvimento de um produto mínimo viável (MVP) por várias razões. Primeiramente, simplifica o processo de desenvolvimento, permitindo que a equipe se concentre nas funcionalidades essenciais sem se distrair com complexidades desnecessárias. Além disso, uma pilha tecnológica simplificada facilita a detecção e correção de erros, o que é vital em estágios iniciais de desenvolvimento.

### Backend / API

Sugerido:

- Linguagem: [Python](https://www.python.org/)
- Framework: [FastAPI](https://fastapi.tiangolo.com/)
- Templates: [JinjaX](https://jinjax.scaletti.dev/)

Alternativa:

- Linguagem: [Go](https://go.dev/)
- Framework: [net/http](https://pkg.go.dev/net/http)
- Templates: [templ](https://github.com/a-h/templ)

### Base de Dados / Cache

Sugerido:

- SGBD: [SQLite](https://www.sqlite.org/) :: [Turso](https://turso.tech/)
- Cache: [Valkey](https://valkey.io/)

Alternativa:

- SGBD: [Postgres](https://www.postgresql.org/)
- Cache: [KeyDB](https://keydb.dev)

### Frontend / Interfaces

Sugerido:

- UI library: [HTMX](https://htmx.org/)
- CSS library: [Bulma](https://bulma.io/)

Alternativa:

- UI library: [Svelte](https://svelte.dev/)
- CSS library: [DaisyUI](https://daisyui.com/)

### Provedor de Nuvem / Hospedagem

Sugerido:

- [Fly.io](https://fly.io/)

Alternativa:

- [AWS Lightsail](https://aws.amazon.com/pt/lightsail/)

## Funcionalidades e Módulos

TBD.