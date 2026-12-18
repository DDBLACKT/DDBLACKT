<div align="center">

```text
╔══════════════════════════════════════════════════╗
║   ⚙️  PROVAÇÃO I — A SALA DO SERVIDOR            ║
╚══════════════════════════════════════════════════╝
```

**HP** `████████████████████` 100/100 · **Relógio** 03:00 da manhã · **Sono** `██████████` MAX

</div>

---

## 🚨 O alarme dispara

São 3h da manhã. O servidor de mensagens caiu. De novo. Os logs mostram um loop infinito:

```text
[03:00:01] conexão perdida. reconectando...
[03:00:01] conexão perdida. reconectando...
[03:00:02] conexão perdida. reconectando...
[03:00:02] conexão perdida. reconectando...
[03:00:03] 💥 rate limit atingido. sessão banida por 1h.
```

O sistema tenta reconectar **sem parar, sem esperar, sem pensar** — e o servidor do outro lado revida. É exatamente o tipo de bug que o **[ALT3](https://github.com/DDBLACKT/ALT3)** nasceu pra matar.

### O que você faz?

- 🔁 [**A)** Reiniciar o processo na marra, sem ler log nenhum](05-falha-servidor.md)
- 🧠 [**B)** Implementar retry com backoff exponencial + jitter, e diagnóstico antes de reconectar](06-fragmento-servidor.md)
- 🗑️ [**C)** Apagar a sessão e torcer pra ninguém perceber](05-falha-servidor.md)

---

<sub>⬅️ [Voltar ao início](00-start.md)</sub>
