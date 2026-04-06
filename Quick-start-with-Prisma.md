Assuming you have:

- `Next.js` project with a generated `Prisma` client
- some `User` schema in your `Prisma` client
- enabled `experimentalDecorators` and `emitDecoratorMetadata` in `compilerOptions` section of `tsconfig.json`
- configured `@tanstack/react-query`

# Setup

```bash
# install SpringNext with peer dependencies
npm i inversify zod reflect-metadata springnext

# initialize SpringNext with absolute prisma client path
npx sn init prismaClientPath:@/generated/prisma/client
```

Then plug your `Prisma` adapter in scaffolded `/server/infrastructure/prisma/client.ts` file.

# Scaffolding CRUD operations for `User`

```bash
npx sn crud-api user
```

This will instantly scaffold:

```bash
domain/entities/user # user entity

server/
  stores/user/... # user stores (contract, in-memory, prisma)
  services/user/... # service
  controllers/user/... # API controller

app/api/user/... # api routes

ui/shared/queries/user/... # react queries
```

# Describing entity and stores

Then tweak a few files:

- `/domain/entities/user/user.entity.ts` → entity schema
- `/server/stores/user/user.store.ts` → store schemas (if default schemas do not fit your needs)
- `/server/stores/user/user.store.prisma.ts` → map `UserStore` contracts to Prisma client contracts

And after only one command and a few tweaks you have ready-to-use React Query hooks & Server Actions backend.
