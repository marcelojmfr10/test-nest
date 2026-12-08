# AGENTS.md — 01-pokemon-app

Proyecto de práctica de testing unitario y e2e en NestJS.

## Stack

- NestJS 11.0.1
- TypeScript 5.7.3
- RxJS 7.8.1
- Jest 29.7.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run build` | `npm run test && npm run test:e2e && nest build` |
| `pnpm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `pnpm start` | `nest start` |
| `pnpm run start:dev` | `nest start --watch` |
| `pnpm run start:debug` | `nest start --debug --watch` |
| `pnpm run start:prod` | `node dist/main` |
| `pnpm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `pnpm test` | `jest` |
| `pnpm run test:watch` | `jest --watch` |
| `pnpm run test:cov` | `jest --coverage` |
| `pnpm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `pnpm run test:e2e` | `jest --config ./jest-e2e.json` |
| `pnpm run test:e2e:watch` | `jest --config ./jest-e2e.json --watch` |
| `pnpm run test:e2e:cov` | `jest --config ./jest-e2e.json --coverage` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/pokemons/` | CRUD sobre PokeAPI |
| `src/shared/dtos/` | Paginación |
| `test/e2e/` | Pruebas end-to-end |

## Arquitectura

- Service consulta PokeAPI y mantiene caché en memoria.

## Convenciones

- Un módulo por dominio: `*.module.ts`, `*.controller.ts`, `*.service.ts`, `dto/`, `entities/`.
- Validación con `class-validator` y `ValidationPipe` global (`whitelist`).
- Recurso nuevo: `nest g res <nombre>` y registrar en `app.module.ts`.
- Spec unitario junto a cada archivo (`*.spec.ts`).

## Precauciones

- `build` ejecuta tests unitarios y e2e (requiere red).
- Variables de entorno: `PORT`. No versionar valores reales.

Más detalle en [README.md](./README.md).
