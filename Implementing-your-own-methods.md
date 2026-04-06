# Zod schemas (module contracts)

Server method contracts are defined with Zod schemas in files like `user.controller.metadata.ts` or `product.service.metadata.ts`.

They:

- validate data at runtime
- can be reused across layers (no separate DTOs needed)
- automatically infer types (no manual TypeScript work)

Service method description example:

```ts
// ...some service metadata
orderDetails: {
  payload: Order.schema.pick({ 
    name: true, 
    createdDate: true 
  }),
  response: z.object({
    user: User.schema,
    products: z.array(
      Product.schema.omit({ 
        price: true 
      })
    )
  })
}
// ...some service metadata
```

# Services

1. **Define method in metadata** (`*.service.metadata.ts`):

```ts
// ...service metadata
foo: {
  request: z.object({ str: z.string() }),
  response: z.object({ num: z.number() })
}
// ...service metadata
```

2. **Implement it in service** (`*.service.ts`):

```ts
// ...service class implementation
foo = this.methods('foo', async ({ str }) => {
  // 'foo' string is strongly-typed, don't worry
  // all input and output types are also inferred
  return { num: Number(str) }
})
// ..service class implementation
```

## Usage

Service methods can be used like a usual method of signature `(data: Request) => Promise<Response>`. E.g.

```ts
const { num } = await someService.foo({ str: '25' })
```

# Controllers

Same idea, but metadata uses optional `query` and optional `body` instead of abstract `request`.

1. **Metadata** (`*.controller.metadata.ts`):

```ts
// ...controller metadata
POST: {
  query: z.object({ id: z.string() }),
  body: z.object({ delta: z.number() }),
  response: z.object({ success: z.boolean() })
}
// ...controller metadata
```

2. **Implementation** (`*.controller.ts`):

`query` and `body` are merged into one object in implementation:

```ts
// ...controller class implementation
POST = this.endpoints('POST', async ({ id, delta }) => {
  return { success: true }
})
// ..controller class implementation
```

## React-queries and API routes

Once you're done implementing controller methods, just run `npx sn rq`. This command will generate up-to-date API routes and React Query hooks for all your controllers. You can also run it in a pre-commit hook so that your backend and frontend integration is always kept in sync.
