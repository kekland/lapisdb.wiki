# Getting started

## Configuration

It is really easy to get started with **LapisDB**. First of all, configuration-wise, you need to enable `emitDecoratorMetadata` and `experimentalDecorators` in the `tsconfig.json`.

```json5
{
  "compilerOptions": {
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "target": "es6",
    ...
  },
}
```

## Downloading and installation

Now you should install **LapisDB** itself. To do so, just install it from npm.

```bash
npm install --save lapisdb
```

Now you can proceed with other tutorials like [Creating a datastore](https://github.com/kekland/lapisdb/wiki/Creating-a-datastore)