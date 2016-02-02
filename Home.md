## PromiseRouter.js

### getAsync(path,[...middleware], locals)

- `path` - The path you want to register the router to. It's the same as the path in express router.
- `locals` - The same as `res.locals`.
- `middleware` - Express middleware.

__Example__

```javascript
const PromiseRouter = require('promise-express-router');
promiseRouter.getAsync('/test', (req, locals) => {
  return Promise.resolve({name: 'lilei'});
});
```

- Route with middleware
```javascript
promiseRouter.getAsync('/test', middleware1, middleware2, (req, locals) => {
  return Promise.resolve({name: 'lilei'});
});

```

### postAsync(path, locals)

The same as `getAsync`, but to process `POST` request.

### toExpressRouter()
Export to express router.

```javascript
const app = require('express')();
const PromiseRouter = require('promise-express-router');
const promiseRouter = new PromiseRouter();
app.use(promiseRouter.toExpressRouter());
```