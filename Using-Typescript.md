You can use it directly in TS：

```typescript
import fastify from 'fastify';
import plugin from 'fastify-markdown';

fastify().register(plugin)
    .get('/',(req,reply)=>{
        const hello = reply.markdown().parse("**hello**",()=>{});
        reply.send(hello);
    })
    .listen(3000);
```