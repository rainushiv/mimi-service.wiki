This is a high level plan of what we would like to build in terms of "features" for the Mimi App coming soon to you...

## Tech Stack

### Frontend
* React w/ Typescript: 
  * Bootstrap your application using... [`vite`](https://vite.dev/guide/) using the [`bun`](https://bun.sh/) runtime
* Use [`zustand`](https://github.com/pmndrs/zustand) for state management
  * Maybe watch a couple vidoes explaining why it's good/needed
* 

### Backend
* Hono w/ Typescript, use this [guide](https://hono.dev/docs/getting-started/bun)
* Database...
  * NoSQL: Use `mongo` or `Redis`
  * SQL: Use `SqLite` (Recommended), if need more heavy duty use `PostgreSQL`


### Infra
> This is already kind of managed but maybe you want to clean up your docker files and workflows?

## Appendix

### Interesting topics to research

**Important**
* `SQL` vs `NoSQL` databases
* `Postgres` vs `MongoDB` or `Redis`, why do these exist, what are their individual pros/cons
* What are *Indexes* used for? (Hint: for databases to make queries faster)
* What is an `ORM`? Why is it useful? What are its pitfalls?
  * Good segue into what problems Drizzle ORM solves

**Fun Distractions**
* How to use Markdown
