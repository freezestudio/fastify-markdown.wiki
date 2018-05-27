`
fastify().register(plugin)
    .get('/',(req,reply)=>{
        const hello = reply.markdown().parse("**hello**",()=>{});
        reply.send(hello);
    })
    .listen(3000);
`