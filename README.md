<div align="center">

# 🧰 Ferramentas pra quem está aprendendo a programar

**Um guia direto ao ponto: o que instalar, onde aprender, onde praticar e onde publicar.**

Tudo gratuito (ou com plano grátis de verdade) — **inclusive pra quem só tem celular**. Salva esse README que ele vale ouro. ⭐

</div>

---

## 🚀 Comece por aqui — o kit essencial

Se você instalar só 4 coisas, instale essas:

| Ferramenta | Pra que serve | Preço |
|---|---|---|
| [**VS Code**](https://code.visualstudio.com/) | O editor de código mais usado do mundo. Leve, grátis e cheio de extensões | Grátis |
| [**Git**](https://git-scm.com/) | Controla as versões do seu código — é o "salvar com histórico" dos programadores | Grátis |
| [**GitHub**](https://github.com/) | Onde seu código mora na nuvem e vira seu portfólio | Grátis |
| [**Google Chrome**](https://www.google.com/chrome/) | O DevTools dele (F12) é a melhor ferramenta pra inspecionar sites | Grátis |

> 💡 **Windows?** Instale também o **WSL** (Linux dentro do Windows) — a maioria dos tutoriais assume um terminal Linux. No Mac e no Linux, o terminal já vem pronto.

### Extensões do VS Code que valem a pena

- **Prettier** — formata seu código automaticamente ao salvar
- **Live Server** — abre seu site no navegador e atualiza sozinho a cada mudança
- **Error Lens** — mostra o erro direto na linha, sem precisar caçar
- **Material Icon Theme** — ícones bonitos pra cada tipo de arquivo
- **Portuguese Language Pack** — VS Code em português

---

---

## 📱 Programando pelo celular — Termux

Não tem computador? Sem problema: com o **Termux** seu celular vira um terminal Linux de verdade. Dá pra aprender Python, JavaScript, Git, rodar servidor local e até publicar código no GitHub — tudo pelo telefone.

### ⚠️ Primeiro e mais importante: NÃO baixe da Play Store

> 🚨 **A versão do Termux da Play Store está abandonada e desatualizada** — ela parou de receber atualizações por limitações da loja e vários pacotes quebram nela.
>
> Baixe sempre de uma destas fontes oficiais:
> - [**F-Droid**](https://f-droid.org/packages/com.termux/) — o jeito recomendado (instale o app do F-Droid e baixe o Termux por lá)
> - [**GitHub oficial**](https://github.com/termux/termux-app/releases) — baixe o arquivo `.apk` da versão mais recente

**Regra de ouro:** baixe o Termux e todos os complementos dele **da mesma fonte**. Misturar Play Store com F-Droid faz os complementos não instalarem (assinaturas diferentes).

### 🧩 Complementos úteis (mesma fonte do Termux!)

| Complemento | Pra que serve |
|---|---|
| **Termux:API** | Acessar bateria, câmera, GPS, notificações e área de transferência pelo terminal |
| **Termux:Styling** | Temas e fontes pra deixar o terminal bonito e legível |
| **Termux:Widget** | Atalhos na tela inicial pra rodar seus scripts com 1 toque |
| **Termux:Boot** | Rodar scripts automaticamente quando o celular liga |

### ⌨️ Antes de começar: o teclado

O teclado comum do celular não tem `Esc`, `Ctrl`, `Tab` nem setas — e você vai precisar deles. Instale um destes:

- **Unexpected Keyboard** (F-Droid) — leve, feito pra programar, com todas as teclas especiais
- Ou use a barra de teclas extras do próprio Termux (deslize da esquerda pra direita na tela)

### 🛠️ Primeiro setup (copie e cole, um por vez)

```bash
# 1. Atualiza tudo (faça isso logo após instalar)
pkg update && pkg upgrade -y

# 2. Libera acesso aos arquivos do celular (fotos, downloads...)
termux-setup-storage

# 3. Instala o kit básico de programação
pkg install git nodejs-lts python openssh curl wget nano -y

# 4. Confere se instalou
git --version && node --version && python --version
```

> 💡 No Termux, quem instala programas é o comando **`pkg`** (é o `apt` adaptado pra ele). Exemplo: `pkg install nome-do-programa`.

### 📦 Ferramentas úteis pra instalar no Termux

| Comando | O que é |
|---|---|
| `pkg install python` | Python — a melhor linguagem pra começar |
| `pkg install nodejs-lts` | JavaScript fora do navegador (Node.js) |
| `pkg install git` | Git completo: clonar, commitar e dar push pro GitHub |
| `pkg install openssh` | Acessar seu PC ou servidor por SSH, direto do celular |
| `pkg install nano` / `pkg install micro` | Editores de texto simples no terminal |
| `pkg install neovim` | Editor poderoso (pra quando você estiver avançado) |
| `pkg install tmux` | Várias sessões do terminal ao mesmo tempo |
| `pkg install htop` | Ver uso de CPU e memória em tempo real |
| `pkg install tree` | Ver pastas e arquivos em forma de árvore |
| `pkg install zip unzip` | Compactar e descompactar arquivos |
| `pkg install ffmpeg` | Converter e editar áudio/vídeo pelo terminal |
| `pkg install clang make` | Compilar programas em C/C++ |
| `pkg install php` / `pkg install ruby` / `pkg install golang` | Outras linguagens, quando quiser explorar |
| `pkg install proot-distro` | Instalar um Linux completo (Ubuntu, Debian...) dentro do Termux |

Depois de instalar o Python, dá pra instalar ainda mais coisas com `pip`, por exemplo: `pip install yt-dlp` (baixar vídeos) ou `pip install requests` (fazer requisições web).

### ✏️ Editor de código no celular

Editar código só no terminal cansa. Combine o Termux com um editor visual:

- **Acode** — editor de código leve e gratuito, com destaque de sintaxe e suporte a Git; o favorito de quem programa no Android
- **Spck Editor** — editor com prévia de site em tempo real, bom pra HTML/CSS/JS

**Fluxo ideal:** escreve o código no Acode → roda e testa no Termux → sobe pro GitHub com Git. Igualzinho a um PC.

### 🎯 O que dá pra fazer só com o celular

- ✅ Aprender lógica, Python e JavaScript do zero
- ✅ Clonar repositórios, fazer commits e pushes pro GitHub
- ✅ Rodar um servidor local e abrir seu site no navegador do celular (`localhost`)
- ✅ Criar bots, scripts de automação e ferramentas próprias
- ✅ Acessar um computador ou VPS por SSH de qualquer lugar
- ✅ Estudar Linux de verdade: comandos, pastas, permissões

### ⚠️ Avisos importantes pra não passar raiva

1. **Desative a otimização de bateria do Termux** (Configurações → Apps → Termux → Bateria → Sem restrições), senão o Android mata seus programas em segundo plano.
2. Pra tarefas longas, rode `termux-wake-lock` — isso impede o celular de "dormir" e matar o processo.
3. **Não misture fontes**: Termux do F-Droid + complementos do F-Droid. Sempre.
4. Alguns programas de Linux não existem no Termux (ele não é um Linux completo) — nesses casos, o `proot-distro` com Ubuntu resolve a maioria.
5. Atualize com frequência: `pkg update && pkg upgrade` uma vez por semana evita dor de cabeça.
6. Documentação oficial e tutoriais: [**wiki.termux.com**](https://wiki.termux.com/)

---

## 📚 Onde aprender (de verdade e de graça)

| Plataforma | O que tem lá | Ideal pra |
|---|---|---|
| [**freeCodeCamp**](https://www.freecodecamp.org/) | Cursos completos com certificado: HTML, CSS, JavaScript, Python e mais | Quem quer uma trilha completa |
| [**CS50 — Harvard**](https://cs50.harvard.edu/x/) | O curso de introdução à ciência da computação mais famoso do mundo | Quem quer base sólida |
| [**The Odin Project**](https://www.theodinproject.com/) | Trilha completa de desenvolvimento web, do zero ao emprego | Quem quer virar dev web |
| [**Curso em Vídeo**](https://www.cursoemvideo.com/) | Aulas em português do professor Gustavo Guanabara | Quem prefere aprender em PT-BR |
| [**roadmap.sh**](https://roadmap.sh/) | Mapas visuais do que estudar pra cada área (front, back, mobile...) | Quem está perdido no que estudar |

> 🧭 **Perdido?** Abre o [roadmap.sh](https://roadmap.sh/), escolhe uma área e segue o mapa de cima pra baixo. Simples assim.

---

## 📖 Onde consultar quando travar

Todo programador pesquisa o tempo todo. Esses são os lugares certos:

- [**MDN Web Docs**](https://developer.mozilla.org/pt-BR/) — a documentação oficial da web (HTML, CSS, JavaScript), em português
- [**DevDocs**](https://devdocs.io/) — documentação de praticamente todas as linguagens num lugar só, com busca rápida
- [**W3Schools**](https://www.w3schools.com/) — tutoriais curtos com exemplos que você pode testar na hora
- [**Stack Overflow**](https://stackoverflow.com/) — alguém já teve o seu erro antes. Pesquise a mensagem de erro aqui

> 🔍 **Dica de ouro:** copie a mensagem de erro exata e cole no Google entre aspas. Resolve 90% dos problemas.

---

## 🏋️ Onde praticar

Aprender programação é igual academia: só assistir não adianta.

| Plataforma | Estilo |
|---|---|
| [**Exercism**](https://exercism.org/) | Exercícios em 70+ linguagens, com mentoria de pessoas reais |
| [**Codewars**](https://www.codewars.com/) | Desafios em forma de jogo, subindo de nível (kyu) |
| [**HackerRank**](https://www.hackerrank.com/) | Desafios parecidos com os de entrevistas de emprego |
| [**Frontend Mentor**](https://www.frontendmentor.io/) | Projetos reais de sites pra você construir a partir do design |
| [**LeetCode**](https://leetcode.com/) | O queridinho das entrevistas das big techs (deixe pra depois) |

---

## 🧪 Testar código sem instalar nada

Perfeito pra experimentar rápido ou usar no computador da escola/faculdade:

- [**CodePen**](https://codepen.io/) — HTML, CSS e JavaScript no navegador, com resultado ao vivo
- [**JSFiddle**](https://jsfiddle.net/) — o clássico pra testar trechos de código web
- [**Replit**](https://replit.com/) — ambiente completo online: Python, Java, C e muito mais
- [**Programiz**](https://www.programiz.com/) — compiladores online simples pra várias linguagens

---

## 🛠️ Ferramentas do dia a dia

As que você vai abrir toda semana:

| Ferramenta | Pra que serve |
|---|---|
| [**regex101**](https://regex101.com/) | Testar expressões regulares explicando cada pedaço |
| [**Can I Use**](https://caniuse.com/) | Ver se um recurso de CSS/JS funciona em cada navegador |
| [**Coolors**](https://coolors.co/) | Gerar paletas de cores bonitas pra seus projetos |
| [**Google Fonts**](https://fonts.google.com/) | Fontes gratuitas pra usar em qualquer site |
| [**Font Awesome**](https://fontawesome.com/) | Ícones prontos pra não desenhar nada na mão |
| [**Unsplash**](https://unsplash.com/) | Fotos gratuitas de alta qualidade |
| [**TinyPNG**](https://tinypng.com/) | Comprimir imagens sem perder qualidade (site mais rápido) |
| [**Excalidraw**](https://excalidraw.com/) | Desenhar diagramas e ideias como se fosse num quadro branco |

---

## 🎨 Design (mesmo sem ser designer)

- [**Figma**](https://www.figma.com/) — desenhar telas de sites e apps antes de codar; o padrão do mercado
- [**Dribbble**](https://dribbble.com/) — inspiração: veja o que os designers estão fazendo
- [**UIverse**](https://uiverse.io/) — botões, cards e animações de CSS prontos pra copiar e adaptar

---

## 🔌 APIs e banco de dados

Quando você chegar no back-end:

- [**Postman**](https://www.postman.com/) — testar APIs e ver as respostas sem escrever código
- [**DB Fiddle**](https://www.db-fiddle.com/) — testar SQL (MySQL, PostgreSQL, SQLite) direto no navegador
- [**JSONPlaceholder**](https://jsonplaceholder.typicode.com/) — uma API falsa e gratuita pra treinar requisições

---

## 🌐 Publique seu site de graça

Projeto guardado no PC não conta. Coloque no ar:

| Serviço | Ideal pra |
|---|---|
| [**GitHub Pages**](https://pages.github.com/) | Sites estáticos direto do seu repositório |
| [**Vercel**](https://vercel.com/) | Projetos React/Next.js — deploy em 1 clique |
| [**Netlify**](https://www.netlify.com/) | Sites e formulários, super simples de usar |

---

## 🤖 IA pra estudar (do jeito certo)

- **ChatGPT / Claude** — peça pra **explicar** o erro e o conceito, não só pra entregar o código pronto
- [**GitHub Copilot**](https://github.com/features/copilot) — autocompleta código dentro do VS Code; **grátis pra estudantes** pelo [GitHub Student Pack](https://education.github.com/pack)

> ⚠️ **Regra de bolso:** se você não consegue explicar o código que a IA gerou, você não aprendeu — só copiou. Peça a explicação junto, sempre.

---

## 🗺️ Roteiro sugerido pra quem está começando do zero

```text
1. Lógica de programação      → variáveis, condições, laços (Python é ótimo pra isso)
2. HTML + CSS                  → construa páginas e deixe elas bonitas
3. JavaScript                  → dê vida às páginas
4. Git + GitHub                → salve e mostre seu código
5. Um projeto seu              → calculadora, lista de tarefas, site de algo que você ama
6. Um framework                → React (front) ou Node.js (back), só depois da base
7. Banco de dados + APIs       → conecte seu site com dados de verdade
```

**Não pule etapas.** Framework sem base é castelo de areia.

---

## ⌨️ Comandos de Git que você vai usar todo dia

```bash
git init                    # começa um repositório novo
git status                  # o que mudou?
git add .                   # prepara tudo pra salvar
git commit -m "mensagem"    # salva uma versão
git push                    # envia pro GitHub
git pull                    # baixa as novidades
git clone <url>             # baixa um projeto do GitHub
```

---

## 💡 Conselhos de quem já passou por isso

1. **Código feio funcionando** vale mais que código bonito que não existe.
2. Você **vai** travar em erro bobo por horas. Todo mundo trava. Faz parte.
3. Construa projetos de coisas que **você** gosta — é o que te mantém estudando.
4. Não compare seu capítulo 1 com o capítulo 20 dos outros.
5. **Constância ganha de intensidade:** 1 hora por dia > 10 horas no domingo.

---

<div align="center">

**Achou útil? Deixa uma ⭐ e compartilha com quem está começando.**

*Feito pra ajudar quem está dando os primeiros passos no código.* 💻

</div>
