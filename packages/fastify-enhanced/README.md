# @rosen-bridge/fastify-enhanced

## Table of contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Usage](#usage)

## Introduction

A wrapper around fastify web framework to make it even better

## Installation

npm:

```sh
npm i @rosen-bridge/fastify-enhanced

# install compatible zod version
npm i zod@3.25.76
```

yarn:

```sh
yarn add @rosen-bridge/fastify-enhanced

# install compatible zod version
yarn add zod@3.25.76
```

## Usage

To use the enhanced Fastify, import `makeFastify` and use it to create a fastify instance and register routes. Install and use zod to define schemas for validating requests and responses:

```ts
import { z } from 'zod';

import { FastifyWithZod, makeFastify } from '@rosen-bridge/fastify-enhanced';

const addTokenPaymentRoute = (fastify: FastifyWithZod) => {
  const bodySchema = z.object({
    tokenName: z.string(),
    tokenAmount: z.coerce.bigint(),
    tokenDecimals: z.number(),
  });

  const res200Schema = z.object({
    name: z.string(),
    amount: z.coerce.bigint(),
    decimal: z.number(),
  });

  const payTokenOpts = {
    schema: {
      body: bodySchema,
      response: {
        200: res200Schema,
      },
    },
  };

  fastify.post('/payToken', payTokenOpts, async (request, reply) => {
    return reply.status(200).send({
      name: request.body.tokenName,
      amount: request.body.tokenAmount,
      decimal: request.body.tokenDecimals,
    });
  });
};

const fastify = await makeFastify(
  {
    path: '/swagger',
    title: '',
    description: '',
    version: '0.0.1',
  },
  { logger: false },
);
addTokenPaymentRoute(fastify);
// Or fastify.register(addTokenPaymentRoute);

const start = async () => {
  try {
    await fastify.ready();
    await fastify.listen({ host: '127.0.0.1', port: 8000 });
    console.log(`listening http://127.0.0.1:8000`);
  } catch (err) {
    console.error(err);
    process.exit(1);
  }
};

start();
```
