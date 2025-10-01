# `tsx` + `fp-ts` bug

```
npm install
npm run test
```

```
node:internal/modules/run_main:123
    triggerUncaughtException(
    ^
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '/****/tsx-fp-ts-bug/node_modules/fp-ts/Option/index.jsx' imported from /****/tmp/tsx-fp-ts-bug/index.ts
    at finalizeResolution (node:internal/modules/esm/resolve:275:11)
    at moduleResolve (node:internal/modules/esm/resolve:860:10)
    at defaultResolve (node:internal/modules/esm/resolve:984:11)
    at nextResolve (node:internal/modules/esm/hooks:748:28)
    at resolveExtensions (file:///****/tsx-fp-ts-bug/node_modules/tsx/dist/esm/index.mjs?1759342952088:2:3251)
    at async resolveDirectory (file:///****/tmp/tsx-fp-ts-bug/node_modules/tsx/dist/esm/index.mjs?1759342952088:2:4428)
    at async resolve (file:///****/tsx-fp-ts-bug/node_modules/tsx/dist/esm/index.mjs?1759342952088:2:5355)
    at async nextResolve (node:internal/modules/esm/hooks:748:22)
    at async Hooks.resolve (node:internal/modules/esm/hooks:240:24)
    at async handleMessage (node:internal/modules/esm/worker:199:18) {
  code: 'ERR_MODULE_NOT_FOUND',
  url: '****/tsx-fp-ts-bug/node_modules/fp-ts/Option/index.jsx'
}

Node.js v22.17.0
```