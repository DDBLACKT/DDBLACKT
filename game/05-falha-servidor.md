<div align="center">

```text
💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥
   A SESSÃO CAIU. DE NOVO.
💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥
```

**HP** `████████░░░░░░░░░░░░` 40/100

</div>

Sem diagnóstico e sem backoff, o loop de reconexão só piorou. O servidor do outro lado bloqueou sua sessão, os usuários acordaram sem mensagens e o alarme das 3h virou alarme das 4h, 5h, 6h...

> 💡 **Lição da provação:** confiabilidade não é tentar mais forte — é tentar **com inteligência**: esperar progressivamente (backoff), variar o tempo (jitter) e entender o erro antes de repetir.

### Tentar de novo?

- 🔄 [Voltar à Sala do Servidor](01-servidor.md)
- 🚪 [Voltar ao início](00-start.md)
