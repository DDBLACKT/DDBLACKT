<div align="center">

<a id="topo"></a>

# 🧰 Ferramentas pra quem está aprendendo a programar

### Um guia direto ao ponto: o que instalar, onde aprender, onde praticar e onde publicar

Tudo **gratuito** (ou com plano grátis de verdade) — inclusive pra quem **só tem celular** 📱

![Guia gratuito](https://img.shields.io/badge/100%25-gratuito-2ea44f?style=for-the-badge)
![Funciona no celular](https://img.shields.io/badge/funciona-no%20celular-blue?style=for-the-badge)
![Em português](https://img.shields.io/badge/em-portugu%C3%AAs-yellow?style=for-the-badge)
![Licença CC BY 4.0](https://img.shields.io/badge/licen%C3%A7a-CC%20BY%204.0-lightgrey?style=for-the-badge)

</div>

> [!TIP]
> **Novo por aqui?** Não precisa ler tudo de uma vez. Escolha seu caminho na tabela abaixo, salve este guia nos favoritos ⭐ e volte sempre que travar em alguma coisa.

| 🖥️ Tenho computador | 📱 Só tenho celular | 🌱 Estou do zero absoluto |
|:---:|:---:|:---:|
| Comece pelo [kit essencial](#kit-essencial) e depois escolha uma [linguagem](#linguagens) | Vá direto pro [Termux](#termux) e programe do bolso | Siga o [roteiro do zero](#roteiro), passo a passo, sem pular etapa |

---

## 🧭 Índice

**🚀 Primeiros passos**
[Kit essencial](#kit-essencial) · [Linguagens explicadas](#linguagens) · [Termux (celular)](#termux) · [Roteiro do zero](#roteiro)

**📚 Aprender e praticar**
[Onde aprender](#aprender) · [Onde consultar](#consultar) · [Onde praticar](#praticar) · [Testar código online](#testar-online) · [Aprender jogando](#aprender-jogando) · [Livros grátis](#livros)

**🛠️ Ferramentas do dia a dia**
[Dia a dia](#dia-a-dia) · [Design](#design) · [Comandos de Git](#git) · [Terminal](#terminal) · [Como debugar](#depurar) · [Utilidades online](#utilidades) · [Recursos gratuitos](#recursos)

**🌐 Publicar e conectar**
[APIs e banco](#apis-banco) · [APIs públicas](#apis-publicas) · [Publicar grátis](#publicar) · [Back-end grátis](#backend-gratis) · [Como a internet funciona](#internet)

**🎮 Criar coisas**
[Criar jogos](#jogos) · [Criar bots](#bots) · [Dados e IA](#dados) · [IA pra estudar](#ia) · [Projetos por nível](#projetos)

**💼 Carreira e comunidade**
[Certificados grátis](#certificados) · [Inglês](#ingles) · [Carreira](#carreira) · [Comunidades e canais BR](#brasil) · [Segurança](#seguranca)

**📋 Consulta rápida**
[Cheatsheets e glossário](#cheatsheets) · [FAQ](#faq) · [Licenças](#licencas) · [Curiosidades](#curiosidades) · [Conselhos](#conselhos) · [Contribua](#contribua)

---

<a id="kit-essencial"></a>

## 🚀 Comece por aqui — o kit essencial

Se você instalar só 4 coisas, instale essas:

| Ferramenta | Pra que serve | Preço |
|---|---|---|
| [**VS Code**](https://code.visualstudio.com/) | O editor de código mais usado do mundo. Leve, grátis e cheio de extensões | Grátis |
| [**Git**](https://git-scm.com/) | Controla as versões do seu código — é o "salvar com histórico" dos programadores | Grátis |
| [**GitHub**](https://github.com/) | Onde seu código mora na nuvem e vira seu portfólio | Grátis |
| [**Google Chrome**](https://www.google.com/chrome/) | O DevTools dele (F12) é a melhor ferramenta pra inspecionar sites | Grátis |

> [!TIP]
> **Windows?** Instale também o **WSL** (Linux dentro do Windows) — a maioria dos tutoriais assume um terminal Linux. No Mac e no Linux, o terminal já vem pronto.

### Extensões do VS Code que valem a pena

- **Prettier** — formata seu código automaticamente ao salvar
- **Live Server** — abre seu site no navegador e atualiza sozinho a cada mudança
- **Error Lens** — mostra o erro direto na linha, sem precisar caçar
- **Material Icon Theme** — ícones bonitos pra cada tipo de arquivo
- **Portuguese Language Pack** — VS Code em português

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="linguagens"></a>

## 🧠 O que é uma linguagem de programação?

Computador só entende **0 e 1**. Uma linguagem de programação é uma forma de escrever instruções que **humanos entendem** e que depois são traduzidas pra máquina executar.

Pensa assim: é como dar uma receita pra um robô extremamente obediente — e extremamente literal. Ele faz **exatamente** o que você escreveu, nem mais, nem menos. Se a receita tiver um erro, ele não "dá um jeitinho": ele trava. Esse erro é o famoso **bug**. 🐛

Toda linguagem tem:
- **Sintaxe** — as regras de escrita (onde vai parêntese, ponto e vírgula...)
- **Semântica** — o significado do que você escreveu
- **Variáveis** — caixinhas pra guardar valores (`idade = 25`)
- **Condições** — decisões (`se chover, leve guarda-chuva`)
- **Laços** — repetições (`repita 10 vezes`)

### Compilada ou interpretada?

| | Como funciona | Exemplos |
|---|---|---|
| **Compilada** | O código inteiro é traduzido de uma vez pra um programa executável. Roda rápido | C, C++, Rust, Go |
| **Interpretada** | Um programa lê e executa seu código linha a linha, na hora. Mais flexível pra aprender | Python, JavaScript, PHP, Ruby |

> Na prática, várias linguagens misturam os dois jeitos (Java e C# compilam pra um meio-termo chamado bytecode). Não se preocupe com isso no começo.

### Alto nível ou baixo nível?

- **Baixo nível** = perto da máquina, você controla tudo (memória, processador). Poderoso, mas difícil. Ex.: Assembly, C
- **Alto nível** = perto do humano, a linguagem cuida dos detalhes chatos. Ex.: Python, JavaScript

Iniciante começa no **alto nível**. Sempre.

---

## 🚫 O que NÃO é linguagem de programação

Essa é a confusão nº 1 de quem está começando:

| Tecnologia | É linguagem de programação? | O que é então? |
|---|---|---|
| **HTML** | ❌ Não | Linguagem de **marcação**: monta a estrutura da página (títulos, parágrafos, botões). Não tem lógica, não decide nada |
| **CSS** | ❌ Não | Linguagem de **estilo**: cores, tamanhos, posições. Deixa bonito, mas não "pensa" |
| **Markdown** | ❌ Não | Formato de texto com formatação (é o que este README usa!) |
| **JSON / YAML** | ❌ Não | Formatos pra **guardar e trocar dados** e configurações |
| **SQL** | ⚠️ Quase | Linguagem de **consulta**: serve pra pedir dados ao banco. É linguagem, mas não de propósito geral — você não faz um jogo em SQL |
| **Regex** | ❌ Não | Padrões pra encontrar texto (tipo uma busca turbinada) |
| **Git** | ❌ Não | Ferramenta de versionamento. Os comandos dele não são uma linguagem |
| **React / Angular / Django** | ❌ Não | **Frameworks**: caixas de ferramentas feitas *com* uma linguagem (JavaScript, Python...) |
| **VS Code** | ❌ Não | Editor de código. É a caneta, não a língua |
| **Bash / Shell** | ✅ Sim | Linguagem de script do terminal — programa de verdade, só que focada em comandos do sistema |

> [!TIP]
> **Resumo:** se não dá pra escrever **lógica** (decisões, repetições, cálculos), não é linguagem de programação. HTML e CSS são essenciais pra web — só são outra coisa.

---

## 🗺️ As principais linguagens, uma por uma

Clique em cada uma pra ver pra que serve e como ela se parece:

<details>
<summary>🐍 <b>Python</b> — a melhor pra começar</summary>

<br/>

Fácil de ler, parece inglês simples. Brilha em **automação, dados, inteligência artificial, scripts e back-end**. É a linguagem mais recomendada pra quem está começando do zero.

```python
nome = "Ronaldo"
print(f"Olá, {nome}! Bem-vindo à programação.")
```

**Aprenda se:** quer começar, automatizar tarefas, mexer com dados/IA ou fazer bots.

</details>

<details>
<summary>🌐 <b>JavaScript</b> — a linguagem da web</summary>

<br/>

A única linguagem que roda **dentro do navegador**. Todo site interativo usa JavaScript. Com o Node.js, ela também roda no servidor — ou seja: front-end e back-end com uma linguagem só.

```javascript
const nome = "Ronaldo";
console.log(`Olá, ${nome}! Bem-vindo à programação.`);
```

**Aprenda se:** quer fazer sites, sistemas web ou trabalhar como dev front/back/full-stack.

</details>

<details>
<summary>🔷 <b>TypeScript</b> — JavaScript com cinto de segurança</summary>

<br/>

É o JavaScript com **tipos**: você declara que uma variável é texto, número etc., e o editor avisa antes de você errar. Virou o padrão em empresas e projetos grandes.

```typescript
const nome: string = "Ronaldo";
console.log(`Olá, ${nome}!`);
```

**Aprenda se:** já sabe JavaScript e quer subir de nível profissional. Não comece por ela.

</details>

<details>
<summary>☕ <b>Java</b> — a queridinha das grandes empresas</summary>

<br/>

Antiga, robusta e onipresente: bancos, sistemas corporativos e Android (antigamente). Verbosa — escreve-se muito pra fazer pouco — mas o mercado de trabalho é gigante.

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Olá, mundo!");
    }
}
```

**Aprenda se:** mira vagas em empresas grandes, bancos ou concursos de TI.

</details>

<details>
<summary>🎯 <b>C#</b> — jogos e sistemas Microsoft</summary>

<br/>

Criada pela Microsoft. É a linguagem da engine **Unity** (jogos) e de muitos sistemas empresariais com .NET. Parecida com Java, mas mais moderna.

```csharp
Console.WriteLine("Olá, mundo!");
```

**Aprenda se:** quer fazer jogos na Unity ou trabalhar com o ecossistema Microsoft.

</details>

<details>
<summary>⚙️ <b>C</b> — a mãe de quase todas</summary>

<br/>

Criada nos anos 70 e ainda viva: sistemas operacionais, embarcados (Arduino, sensores), tudo que precisa ser rápido e leve. Difícil, porque você gerencia a memória na mão — mas quem aprende C entende como o computador funciona de verdade.

```c
#include <stdio.h>
int main() {
    printf("Olá, mundo!\n");
    return 0;
}
```

**Aprenda se:** quer robótica, embarcados, ou uma base profunda de computação.

</details>

<details>
<summary>🚀 <b>C++</b> — C com superpoderes</summary>

<br/>

Evolução do C com orientação a objetos. Domina **jogos AAA, engines (Unreal), navegadores e sistemas de alta performance**. Poderosa e complexa na mesma medida.

```cpp
#include <iostream>
int main() {
    std::cout << "Olá, mundo!" << std::endl;
    return 0;
}
```

**Aprenda se:** quer jogos grandes, performance extrema ou computação gráfica.

</details>

<details>
<summary>🐘 <b>PHP</b> — o motor da web clássica</summary>

<br/>

Roda em boa parte da internet: **WordPress** (que é PHP) alimenta uma fatia enorme dos sites do mundo. Muito pedido em freelas e agências no Brasil.

```php
<?php
echo "Olá, mundo!";
```

**Aprenda se:** quer fazer sites, lojas e freelas com WordPress/Laravel.

</details>

<details>
<summary>📱 <b>Kotlin</b> — Android moderno</summary>

<br/>

A linguagem oficial do **Android** hoje. Moderna, concisa e interoperável com Java.

```kotlin
fun main() {
    println("Olá, mundo!")
}
```

**Aprenda se:** quer criar aplicativos Android.

</details>

<details>
<summary>🍎 <b>Swift</b> — o mundo Apple</summary>

<br/>

A linguagem oficial pra **iPhone, iPad e Mac**. Rápida e amigável pra quem começa.

```swift
print("Olá, mundo!")
```

**Aprenda se:** quer criar aplicativos iOS (precisa de um Mac pra publicar).

</details>

<details>
<summary>🎯 <b>Dart</b> — um código, todos os celulares</summary>

<br/>

Linguagem do **Flutter** (Google): com um código só, você faz app pra Android **e** iPhone. Muito popular no Brasil pra aplicativos.

```dart
void main() {
  print('Olá, mundo!');
}
```

**Aprenda se:** quer fazer apps multiplataforma com Flutter.

</details>

<details>
<summary>🐹 <b>Go</b> — simples e rapidíssima</summary>

<br/>

Criada pelo Google pra servidores e ferramentas de infraestrutura (Docker e Kubernetes são em Go). Sintaxe enxuta, compila num piscar de olhos.

```go
package main
import "fmt"
func main() {
    fmt.Println("Olá, mundo!")
}
```

**Aprenda se:** quer back-end, APIs e infraestrutura moderna.

</details>

<details>
<summary>🦀 <b>Rust</b> — segurança sem perder velocidade</summary>

<br/>

A queridinha dos programadores experientes: performance de C/C++ sem os erros de memória que causam falhas e brechas. Curva de aprendizado puxada.

```rust
fn main() {
    println!("Olá, mundo!");
}
```

**Aprenda se:** já programa e quer sistemas rápidos e seguros. Não é pra começar.

</details>

<details>
<summary>💎 <b>Ruby</b> — feita pra deixar o programador feliz</summary>

<br/>

Famosa pelo framework **Rails**, que popularizou criar sites rápido. Sintaxe elegante, quase como ler inglês.

```ruby
puts "Olá, mundo!"
```

**Aprenda se:** quer criar produtos web rápido com Rails.

</details>

<details>
<summary>🌙 <b>Lua</b> — pequena, leve e em todo jogo</summary>

<br/>

Linguagem brasileira 🇧🇷, criada na PUC-Rio! Leve e embutível, vive dentro de jogos (Roblox, Tibia/OTServers, Garry's Mod) pra criar scripts e mods.

```lua
print("Olá, mundo!")
```

**Aprenda se:** quer fazer mods, scripts de jogos ou OTServer.

</details>

<details>
<summary>📊 <b>R</b> — estatística e ciência de dados</summary>

<br/>

Feita por estatísticos, pra estatísticos: análise de dados, gráficos e pesquisa científica.

```r
print("Olá, mundo!")
```

**Aprenda se:** seu foco é estatística, pesquisa ou ciência de dados acadêmica.

</details>

### Resumo rápido pra escolher a primeira

| Seu objetivo | Comece por |
|---|---|
| Aprender do zero, automação, dados, IA | 🐍 **Python** |
| Sites e sistemas web | 🌐 **JavaScript** (+ HTML/CSS) |
| Aplicativos de celular | 🎯 **Dart/Flutter** ou 📱 **Kotlin** |
| Jogos | 🎯 **C# (Unity)**, **GDScript (Godot)** ou 🌙 **Lua** (mods) |
| Vagas em empresa grande/banco | ☕ **Java** ou 🎯 **C#** |
| Freela e sites pra clientes | 🐘 **PHP** + WordPress |
| Robótica e embarcados | ⚙️ **C/C++** |

> [!IMPORTANT]
> 🏆 **A verdade que ninguém conta:** a linguagem importa menos que a **lógica**. Quem aprende bem uma linguagem aprende a segunda em semanas — os conceitos são os mesmos, só muda a escrita. Escolha uma, fique nela por meses e **construa coisas**.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="termux"></a>

## 📱 Programando pelo celular — Termux

Não tem computador? Sem problema: com o **Termux** seu celular vira um terminal Linux de verdade. Dá pra aprender Python, JavaScript, Git, rodar servidor local e até publicar código no GitHub — tudo pelo telefone.

### ⚠️ Primeiro e mais importante: NÃO baixe da Play Store

> [!WARNING]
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

> [!WARNING]
> ⚠️ **O Termux:API são duas instalações, não uma:** o app complementar (da mesma fonte do Termux) **e** o pacote de comandos dentro do Termux. Sem o pacote, os comandos não existem; sem o app, eles travam. Depois de instalar o app, rode:
>
> ```bash
> pkg install termux-api -y
> termux-battery-status   # teste: tem que mostrar a bateria do celular
> ```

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

> [!TIP]
> No Termux, quem instala programas é o comando **`pkg`** (é o `apt` adaptado pra ele). Exemplo: `pkg install nome-do-programa`.

### 🔑 Conectando no GitHub (senão o push não vai)

O GitHub **não aceita mais sua senha da conta** no `git push`. O jeito certo no celular é uma **chave SSH** — configura uma vez e nunca mais pede senha:

```bash
# 1. Diz quem é você nos commits (use o e-mail da sua conta do GitHub)
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"

# 2. Gera a chave (aperte Enter nas perguntas pra aceitar o padrão)
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"

# 3. Mostra a chave PÚBLICA — copie a linha inteira
cat ~/.ssh/id_ed25519.pub
```

4. No navegador, abra o GitHub → **Settings** → **SSH and GPG keys** → **New SSH key**, cole a linha copiada e salve.
5. Teste a conexão: `ssh -T git@github.com` — tem que responder `Hi seu-usuario! You've successfully authenticated...`
6. Daí em diante, clone usando o endereço SSH do repositório (o que começa com `git@github.com:`), que clone, pull e push funcionam sem senha.

> [!CAUTION]
> 🚨 **Nunca compartilhe o arquivo `id_ed25519`** (sem o `.pub`)** — ele é a chave privada, equivale à sua senha. Só a versão `.pub` vai pro GitHub.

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

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="aprender"></a>

## 📚 Onde aprender (de verdade e de graça)

| Plataforma | O que tem lá | Ideal pra |
|---|---|---|
| [**freeCodeCamp**](https://www.freecodecamp.org/) | Cursos completos com certificado: HTML, CSS, JavaScript, Python e mais | Quem quer uma trilha completa |
| [**CS50 — Harvard**](https://cs50.harvard.edu/x/) | O curso de introdução à ciência da computação mais famoso do mundo | Quem quer base sólida |
| [**The Odin Project**](https://www.theodinproject.com/) | Trilha completa de desenvolvimento web, do zero ao emprego | Quem quer virar dev web |
| [**Curso em Vídeo**](https://www.cursoemvideo.com/) | Aulas em português do professor Gustavo Guanabara | Quem prefere aprender em PT-BR |
| [**roadmap.sh**](https://roadmap.sh/) | Mapas visuais do que estudar pra cada área (front, back, mobile...) | Quem está perdido no que estudar |

> [!TIP]
> 🧭 **Perdido?** Abre o [roadmap.sh](https://roadmap.sh/), escolhe uma área e segue o mapa de cima pra baixo. Simples assim.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="consultar"></a>

## 📖 Onde consultar quando travar

Todo programador pesquisa o tempo todo. Esses são os lugares certos:

- [**MDN Web Docs**](https://developer.mozilla.org/pt-BR/) — a documentação oficial da web (HTML, CSS, JavaScript), em português
- [**DevDocs**](https://devdocs.io/) — documentação de praticamente todas as linguagens num lugar só, com busca rápida
- [**W3Schools**](https://www.w3schools.com/) — tutoriais curtos com exemplos que você pode testar na hora
- [**Stack Overflow**](https://stackoverflow.com/) — alguém já teve o seu erro antes. Pesquise a mensagem de erro aqui

> [!TIP]
> 🔍 **Dica de ouro:** copie a mensagem de erro exata e cole no Google entre aspas. Resolve 90% dos problemas.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="praticar"></a>

## 🏋️ Onde praticar

Aprender programação é igual academia: só assistir não adianta.

| Plataforma | Estilo |
|---|---|
| [**Exercism**](https://exercism.org/) | Exercícios em 70+ linguagens, com mentoria de pessoas reais |
| [**Codewars**](https://www.codewars.com/) | Desafios em forma de jogo, subindo de nível (kyu) |
| [**HackerRank**](https://www.hackerrank.com/) | Desafios parecidos com os de entrevistas de emprego |
| [**Frontend Mentor**](https://www.frontendmentor.io/) | Projetos reais de sites pra você construir a partir do design |
| [**LeetCode**](https://leetcode.com/) | O queridinho das entrevistas das big techs (deixe pra depois) |

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="testar-online"></a>

## 🧪 Testar código sem instalar nada

Perfeito pra experimentar rápido ou usar no computador da escola/faculdade:

- [**CodePen**](https://codepen.io/) — HTML, CSS e JavaScript no navegador, com resultado ao vivo
- [**JSFiddle**](https://jsfiddle.net/) — o clássico pra testar trechos de código web
- [**Replit**](https://replit.com/) — ambiente completo online: Python, Java, C e muito mais
- [**Programiz**](https://www.programiz.com/) — compiladores online simples pra várias linguagens

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="dia-a-dia"></a>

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

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="design"></a>

## 🎨 Design (mesmo sem ser designer)

- [**Figma**](https://www.figma.com/) — desenhar telas de sites e apps antes de codar; o padrão do mercado
- [**Dribbble**](https://dribbble.com/) — inspiração: veja o que os designers estão fazendo
- [**UIverse**](https://uiverse.io/) — botões, cards e animações de CSS prontos pra copiar e adaptar

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="apis-banco"></a>

## 🔌 APIs e banco de dados

Quando você chegar no back-end:

- [**Postman**](https://www.postman.com/) — testar APIs e ver as respostas sem escrever código
- [**DB Fiddle**](https://www.db-fiddle.com/) — testar SQL (MySQL, PostgreSQL, SQLite) direto no navegador
- [**JSONPlaceholder**](https://jsonplaceholder.typicode.com/) — uma API falsa e gratuita pra treinar requisições

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="publicar"></a>

## 🌐 Publique seu site de graça

Projeto guardado no PC não conta. Coloque no ar:

| Serviço | Ideal pra |
|---|---|
| [**GitHub Pages**](https://pages.github.com/) | Sites estáticos direto do seu repositório |
| [**Vercel**](https://vercel.com/) | Projetos React/Next.js — deploy em 1 clique |
| [**Netlify**](https://www.netlify.com/) | Sites e formulários, super simples de usar |

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="ia"></a>

## 🤖 IA pra estudar (do jeito certo)

- **ChatGPT / Claude** — peça pra **explicar** o erro e o conceito, não só pra entregar o código pronto
- [**GitHub Copilot**](https://github.com/features/copilot) — autocompleta código dentro do VS Code; **grátis pra estudantes** pelo [GitHub Student Pack](https://education.github.com/pack)

> [!WARNING]
> ⚠️ **Regra de bolso:** se você não consegue explicar o código que a IA gerou, você não aprendeu — só copiou. Peça a explicação junto, sempre.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="roteiro"></a>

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

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="git"></a>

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

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="jogos"></a>

## 🎮 Ferramentas pra criar jogos

| Ferramenta | Pra que serve |
|---|---|
| [**Godot**](https://godotengine.org/) | Engine gratuita e leve, perfeita pra começar (2D e 3D) |
| [**Unity**](https://unity.com/) | A engine mais usada em jogos mobile e indie |
| [**Pygame**](https://www.pygame.org/) | Criar jogos com Python, ótimo pra aprender lógica |
| [**Phaser**](https://phaser.io/) | Jogos que rodam direto no navegador, com JavaScript |
| [**Construct**](https://www.construct.net/) | Criar jogos arrastando blocos, sem programar |
| [**itch.io**](https://itch.io/) | Publicar seu jogo e jogar criações de outros devs |
| [**Kenney**](https://kenney.nl/) | Sprites, sons e modelos 3D gratuitos pra usar nos seus jogos |
| [**OpenGameArt**](https://opengameart.org/) | Arte e música gratuitas feitas pela comunidade |

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="bots"></a>

## 🤖 Ferramentas pra criar bots

- **Telegram** — crie seu bot falando com o [@BotFather](https://t.me/BotFather) e programe com [python-telegram-bot](https://python-telegram-bot.org/) ou [Telegraf](https://telegraf.js.org/) (JavaScript)
- **Discord** — crie a aplicação no [Discord Developer Portal](https://discord.com/developers/applications) e programe com [discord.js](https://discord.js.org/) ou [discord.py](https://discordpy.readthedocs.io/)
- [**n8n**](https://n8n.io/) e [**Make**](https://www.make.com/) — automações ligando apps sem escrever muito código (planilha → e-mail → Telegram, etc.)

> [!TIP]
> Bot é um dos melhores primeiros projetos: é útil, divertido e você vê resultado na hora.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="dados"></a>

## 📊 Dados, planilhas e inteligência artificial

| Ferramenta | Pra que serve |
|---|---|
| [**Google Colab**](https://colab.research.google.com/) | Rodar Python e análise de dados no navegador, de graça |
| [**Kaggle**](https://www.kaggle.com/) | Bases de dados reais e competições pra treinar |
| [**Hugging Face**](https://huggingface.co/) | Modelos de IA prontos pra testar e usar |
| [**Teachable Machine**](https://teachablemachine.withgoogle.com/) | Treinar uma IA com sua câmera, sem código |
| [**Observable**](https://observablehq.com/) | Gráficos e visualizações de dados interativas |

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="seguranca"></a>

## 🔐 Segurança e privacidade

Programador que se preza cuida das próprias contas:

- [**Bitwarden**](https://bitwarden.com/) — gerenciador de senhas gratuito e de código aberto. Use senhas diferentes em cada site!
- [**Have I Been Pwned**](https://haveibeenpwned.com/) — descubra se seu e-mail vazou em algum vazamento de dados
- [**VirusTotal**](https://www.virustotal.com/) — analise arquivos e links suspeitos antes de abrir
- **Autenticação em 2 fatores (2FA)** — ative no GitHub, e-mail e redes sociais. App recomendado: **Aegis** (Android, gratuito)

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="livros"></a>

## 📖 Livros e guias gratuitos

- [**Eloquent JavaScript**](https://eloquentjavascript.net/) — o livro mais recomendado pra aprender JavaScript a fundo
- [**Pro Git**](https://git-scm.com/book/pt-br/v2) — o livro oficial do Git, em português
- [**Automate the Boring Stuff**](https://automatetheboringstuff.com/) — Python aplicado a automatizar tarefas chatas do dia a dia
- [**free-programming-books**](https://github.com/EbookFoundation/free-programming-books) — lista gigante de livros gratuitos de programação, incluindo em português
- [**build-your-own-x**](https://github.com/codecrafters-io/build-your-own-x) — tutoriais pra recriar tecnologias famosas do zero (banco de dados, Git, Docker...)
- [**app-ideas**](https://github.com/florinpop17/app-ideas) — ideias de projetos por nível, pra nunca ficar sem o que construir

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="brasil"></a>

## 🇧🇷 Comunidades e canais brasileiros

- [**TabNews**](https://www.tabnews.com.br/) — comunidade brasileira de tecnologia, ótima pra tirar dúvidas e ler experiências reais
- [**dev.to**](https://dev.to/) — artigos de desenvolvedores do mundo todo (tem bastante conteúdo em português)
- [**r/brdev**](https://www.reddit.com/r/brdev/) — subreddit brasileiro sobre carreira e programação
- **Canais no YouTube:** [Código Fonte TV](https://www.youtube.com/@codigofontetv), [Filipe Deschamps](https://www.youtube.com/@FilipeDeschamps), [Rocketseat](https://www.youtube.com/@rocketseat) e [Curso em Vídeo](https://www.youtube.com/@cursoemvideo)

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="utilidades"></a>

## 🧰 Utilidades online que salvam o dia

| Ferramenta | Pra que serve |
|---|---|
| [**iLovePDF**](https://www.ilovepdf.com/pt) | Juntar, dividir e converter PDFs |
| [**iLoveIMG**](https://www.iloveimg.com/pt) | Redimensionar, cortar e converter imagens |
| [**Adobe Express — remover fundo**](https://www.adobe.com/express/spotlight/feature/image/remove-background) | Remover fundo de foto automaticamente, grátis e sem cadastro pra começar |
| [**DeepL**](https://www.deepl.com/translator) | Tradutor mais preciso que o padrão pra textos técnicos |
| [**Wolfram Alpha**](https://www.wolframalpha.com/) | Resolver contas, equações e perguntas de matemática/ciência |
| [**Desmos**](https://www.desmos.com/calculator) | Calculadora gráfica gratuita e linda |
| [**GeoGebra**](https://www.geogebra.org/) | Geometria e álgebra interativas |
| [**Monkeytype**](https://monkeytype.com/) | Treinar digitação rápida (programador digita o dia todo!) |
| [**Anki**](https://apps.ankiweb.net/) | Flashcards pra memorizar qualquer coisa (inglês, comandos, teoria) |

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="recursos"></a>

## 🎨 Recursos gratuitos pra seus projetos

- [**unDraw**](https://undraw.co/) e [**Storyset**](https://storyset.com/) — ilustrações gratuitas e personalizáveis
- [**Pexels**](https://www.pexels.com/pt-br/) e [**Pixabay**](https://pixabay.com/pt/) — fotos e vídeos gratuitos
- [**Freesound**](https://freesound.org/) — efeitos sonoros gratuitos pra jogos e vídeos
- [**Icons8**](https://icons8.com/) — ícones de todos os estilos

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="apis-publicas"></a>

## 🔌 APIs públicas — o que são e como usar

### Primeiro: o que é uma API?

API é um **garçom entre programas**. Você faz um pedido (requisição), a API leva até a cozinha (servidor/banco de dados) e traz a resposta — geralmente em **JSON**, um formato de texto organizado assim:

```json
{
  "nome": "Pikachu",
  "tipo": "elétrico",
  "altura": 0.4
}
```

Com APIs você não precisa criar tudo do zero: previsão do tempo, mapas, pagamentos, login, dados de Pokémon... alguém já fez e deixa você usar.

### Os 4 verbos principais (métodos HTTP)

| Método | Significa | Exemplo |
|---|---|---|
| `GET` | **Buscar** dados | Ver a previsão do tempo |
| `POST` | **Criar** algo novo | Cadastrar um usuário |
| `PUT` / `PATCH` | **Atualizar** algo existente | Mudar a foto de perfil |
| `DELETE` | **Apagar** | Excluir um comentário |

### Códigos de resposta que você vai ver

| Código | Significa |
|---|---|
| `200` | ✅ Deu certo |
| `201` | ✅ Criado com sucesso |
| `400` | ❌ Seu pedido veio errado |
| `401` / `403` | 🔒 Sem permissão (chave faltando ou inválida) |
| `404` | 🔍 Não encontrado |
| `429` | ⏳ Pedidos demais — espere um pouco (limite da API) |
| `500` | 💥 Erro no servidor deles, não seu |

### Como usar na prática

**No terminal** (teste rápido, sem código):

```bash
curl https://viacep.com.br/ws/01310100/json/
```

**Em JavaScript** (site ou Node.js):

```javascript
const resposta = await fetch("https://pokeapi.co/api/v2/pokemon/pikachu");
const dados = await resposta.json();
console.log(dados.name, dados.height);
```

**Em Python:**

```python
import requests

resposta = requests.get("https://viacep.com.br/ws/01310100/json/")
dados = resposta.json()
print(dados["logradouro"], "-", dados["localidade"])
```

### 🔑 E a tal da chave de API?

Algumas APIs pedem cadastro e te dão uma **chave** (uma senha pessoal) pra controlar o uso. Ela vai no cabeçalho da requisição:

```javascript
fetch("https://api.exemplo.com/dados", {
  headers: { "Authorization": "Bearer SUA_CHAVE_AQUI" }
});
```

> [!CAUTION]
> 🚨 **Nunca** coloque sua chave direto no código que vai pro GitHub, e nunca no front-end de um site público — qualquer pessoa pode ver e usar sua chave. Guarde em arquivo `.env` e coloque `.env` no `.gitignore`.

---

### 🇧🇷 APIs brasileiras úteis

| API | Pra que serve | Precisa de chave? |
|---|---|---|
| [**ViaCEP**](https://viacep.com.br/) | Endereço completo a partir do CEP | ❌ Não |
| [**BrasilAPI**](https://brasilapi.com.br/) | CEP, CNPJ, feriados, bancos, DDD, taxas | ❌ Não |
| [**IBGE**](https://servicodados.ibge.gov.br/api/docs) | Cidades, estados, nomes, dados do Brasil | ❌ Não |
| [**AwesomeAPI**](https://awesomeapi.com.br/) | Cotação de moedas (dólar, euro, bitcoin) em tempo real | ❌ Não |
| [**Banco Central**](https://dadosabertos.bcb.gov.br/) | Taxas oficiais: Selic, câmbio, indicadores | ❌ Não |

### 🌦️ Clima, mapas e localização

| API | Pra que serve | Precisa de chave? |
|---|---|---|
| [**Open-Meteo**](https://open-meteo.com/) | Previsão do tempo detalhada, de graça de verdade | ❌ Não |
| [**OpenWeather**](https://openweathermap.org/api) | Clima atual e previsão de qualquer cidade | ✅ Grátis |
| [**REST Countries**](https://restcountries.com/) | Dados de todos os países: capital, moeda, bandeira, idiomas | ❌ Não |
| [**Nominatim (OpenStreetMap)**](https://nominatim.org/) | Transformar endereço em coordenadas e vice-versa | ❌ Não |
| [**Leaflet**](https://leafletjs.com/) | Mapas interativos no seu site (alternativa grátis ao Google Maps) | ❌ Não |
| [**ipapi**](https://ipapi.co/) | Descobrir cidade/país a partir do IP | ❌ Não (uso básico) |

### 🛒 Pra treinar e montar projetos

| API | Pra que serve | Precisa de chave? |
|---|---|---|
| [**JSONPlaceholder**](https://jsonplaceholder.typicode.com/) | Posts, usuários e comentários falsos pra praticar | ❌ Não |
| [**DummyJSON**](https://dummyjson.com/) | Produtos, carrinhos e usuários falsos, bem completos | ❌ Não |
| [**Fake Store API**](https://fakestoreapi.com/) | Loja virtual falsa pra montar e-commerce de treino | ❌ Não |
| [**GitHub API**](https://docs.github.com/pt/rest) | Dados de usuários, repositórios e commits do GitHub | ❌ Não (uso básico) |

### 🎬 Filmes, música, fotos e mídia

| API | Pra que serve | Precisa de chave? |
|---|---|---|
| [**TMDB**](https://www.themoviedb.org/documentation/api) | Filmes, séries, atores, posters — a base de muitos apps de cinema | ✅ Grátis |
| [**Unsplash**](https://unsplash.com/developers) | Fotos profissionais gratuitas | ✅ Grátis |
| [**Pexels**](https://www.pexels.com/api/) | Fotos e vídeos gratuitos | ✅ Grátis |
| [**GIPHY**](https://developers.giphy.com/) | GIFs pra colocar no seu app ou bot | ✅ Grátis |
| [**Spotify**](https://developer.spotify.com/documentation/web-api) | Músicas, artistas, playlists e álbuns | ✅ Grátis |
| [**YouTube Data API**](https://developers.google.com/youtube/v3) | Vídeos, canais e comentários do YouTube | ✅ Grátis |

### 🤖 Inteligência artificial

| API | Pra que serve | Precisa de chave? |
|---|---|---|
| [**Hugging Face**](https://huggingface.co/docs/api-inference) | Milhares de modelos de IA prontos: texto, imagem, áudio | ✅ Grátis |
| [**Google Gemini**](https://ai.google.dev/) | IA generativa do Google, com plano gratuito generoso | ✅ Grátis |
| [**OpenAI**](https://platform.openai.com/docs) | ChatGPT e geração de imagens via API | 💳 Pago por uso |
| [**LibreTranslate**](https://libretranslate.com/) | Tradução automática de código aberto | ❌ Não (instância pública limitada) |

### 💬 Comunicação, login e pagamentos

| API | Pra que serve | Precisa de chave? |
|---|---|---|
| [**Telegram Bot API**](https://core.telegram.org/bots/api) | Criar bots de Telegram | ✅ Grátis (via @BotFather) |
| [**Discord API**](https://discord.com/developers/docs) | Criar bots e integrações pro Discord | ✅ Grátis |
| [**Resend**](https://resend.com/) | Enviar e-mails pelo seu sistema | ✅ Grátis (plano inicial) |
| [**Stripe**](https://stripe.com/docs/api) | Receber pagamentos com cartão no mundo todo | ✅ Cadastro |
| [**Mercado Pago**](https://www.mercadopago.com.br/developers/pt) | Pix, boleto e cartão no Brasil | ✅ Cadastro |

### 🍿 Diversão e curiosidades

| API | Pra que serve | Precisa de chave? |
|---|---|---|
| [**PokéAPI**](https://pokeapi.co/) | Todos os Pokémon, golpes, itens e evoluções | ❌ Não |
| [**Rick and Morty API**](https://rickandmortyapi.com/) | Personagens, episódios e lugares da série | ❌ Não |
| [**SWAPI**](https://swapi.dev/) | Star Wars: personagens, naves, planetas | ❌ Não |
| [**Dog API**](https://dog.ceo/dog-api/) | Fotos aleatórias de cachorros 🐶 | ❌ Não |
| [**The Cat API**](https://thecatapi.com/) | Fotos aleatórias de gatos 🐱 | ❌ Não |
| [**Chuck Norris API**](https://api.chucknorris.io/) | Piadas do Chuck Norris | ❌ Não |
| [**JokeAPI**](https://jokeapi.dev/) | Piadas em várias categorias e idiomas | ❌ Não |
| [**Open Trivia DB**](https://opentdb.com/) | Perguntas de quiz prontas pra seu jogo | ❌ Não |
| [**NASA API**](https://api.nasa.gov/) | Foto astronômica do dia e dados do espaço 🚀 | ✅ Grátis |
| [**CoinGecko**](https://www.coingecko.com/en/api) | Preço de criptomoedas em tempo real | ✅ Grátis |
| [**QR Server**](https://api.qrserver.com/) | Gerar QR Code a partir de qualquer texto/link | ❌ Não |
| [**Dictionary API**](https://dictionaryapi.dev/) | Significado de palavras em inglês | ❌ Não |

### 💡 Ideias de projeto usando API

1. **App de clima** com Open-Meteo + busca de cidade
2. **Pokédex** com a PokéAPI (clássico que todo recrutador reconhece)
3. **Conversor de moedas** com AwesomeAPI, atualizado em tempo real
4. **Buscador de CEP** com ViaCEP preenchendo o formulário sozinho
5. **Bot de Telegram** que manda a foto astronômica do dia da NASA
6. **Quiz** com Open Trivia DB e placar de pontos

> [!TIP]
> 🧪 **Pra testar APIs sem escrever código:** use o [Postman](https://www.postman.com/) ou cole a URL direto no navegador — se voltar um JSON, a API está viva.

---

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="curiosidades"></a>

## 🍿 Curiosidades — sites pra explorar e se divertir

Nem tudo é estudo. Esses aqui são pra matar a curiosidade (e impressionar os amigos):

- [**Neal.fun**](https://neal.fun/) — minijogos geniais: gaste a fortuna do Bill Gates, o jogo da senha impossível e mais
- [**Little Alchemy 2**](https://littlealchemy2.com/) — combine elementos e descubra centenas de itens
- [**Radio Garden**](https://radio.garden/) — ouça rádios do mundo todo girando um globo 3D
- [**Window Swap**](https://www.window-swap.com/) — veja a vista da janela de pessoas em outros países
- [**Patatap**](https://patatap.com/) — aperte as teclas e faça música com formas e cores
- [**Quick, Draw!**](https://quickdraw.withgoogle.com/) — desenhe e veja se a IA do Google adivinha
- [**This Person Does Not Exist**](https://thispersondoesnotexist.com/) — rostos de pessoas que não existem, gerados por IA
- [**Pointer Pointer**](https://pointerpointer.com/) — sempre tem uma foto de alguém apontando pro seu mouse
- [**Hacker Typer**](https://hackertyper.net/) — digite qualquer coisa e pareça um hacker de filme 😎
- [**Zoomquilt**](https://zoomquilt.org/) — uma imagem que dá zoom infinito

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="backend-gratis"></a>

## ☁️ Back-end e banco de dados gratuitos

Quando seu projeto precisar guardar dados de verdade:

| Serviço | Pra que serve |
|---|---|
| [**Supabase**](https://supabase.com/) | Banco de dados PostgreSQL + login de usuários, com plano grátis generoso |
| [**Firebase**](https://firebase.google.com/) | Banco de dados e autenticação do Google, ótimo pra apps |
| [**Neon**](https://neon.tech/) | PostgreSQL na nuvem que "dorme" quando ninguém usa (não gasta seu plano) |
| [**Cloudflare Pages**](https://pages.cloudflare.com/) | Hospedar sites e funções serverless de graça, rápido no mundo todo |

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="cheatsheets"></a>

## 📋 Cheatsheets — colinhas oficiais

- [**Devhints**](https://devhints.io/) — resumos de uma página de dezenas de linguagens e ferramentas
- [**QuickRef**](https://quickref.me/) — colinhas rápidas de comandos, atalhos e sintaxe
- [**Shields.io**](https://shields.io/) — aqueles selinhos coloridos que você vê nos READMEs do GitHub

### 📖 Glossário rápido do iniciante

| Termo | Significa |
|---|---|
| **Bug** | Um erro no programa |
| **Deploy** | Colocar seu projeto no ar, funcionando pra todo mundo |
| **API** | Um "garçom" que leva pedidos entre programas |
| **Framework** | Uma caixa de ferramentas pronta pra construir mais rápido |
| **Front-end** | A parte visual, que o usuário vê e clica |
| **Back-end** | Os bastidores: servidor, banco de dados, regras |
| **Commit** | Salvar uma versão do código no Git |
| **Repositório (repo)** | A pasta do projeto no GitHub |
| **Open source** | Código aberto: qualquer pessoa pode ver, usar e contribuir |
| **Stack** | O conjunto de tecnologias de um projeto |

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="aprender-jogando"></a>

## 🕹️ Aprender jogando

Pra quando o estudo tradicional cansar:

- [**CodeCombat**](https://codecombat.com/) — RPG onde você controla o herói escrevendo código de verdade
- [**Codédex**](https://www.codedex.io/courses) — aprenda Python, JavaScript e mais em missões tipo RPG, com XP e medalhas (em inglês, parte gratuita)
- [**Flexbox Froggy**](https://flexboxfroggy.com/) — aprenda CSS Flexbox ajudando sapinhos a atravessar o lago 🐸
- [**CSS Grid Garden**](https://cssgridgarden.com/) — o mesmo, pra CSS Grid, regando cenouras 🥕
- [**CheckiO**](https://checkio.org/) — desafios de Python e JavaScript em forma de aventura

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="certificados"></a>

## 🎓 Cursos gratuitos com certificado

Certificado não substitui projeto, mas ajuda no currículo:

- [**Microsoft Learn**](https://learn.microsoft.com/pt-br/training/) — trilhas oficiais da Microsoft, em português
- [**AWS Skill Builder**](https://skillbuilder.aws/) — cursos de nuvem da Amazon, vários gratuitos
- [**Oracle ONE**](https://www.oracle.com/br/education/oracle-next-education/) — formação completa e gratuita da Oracle com a Alura (processo seletivo)
- [**Santander Open Academy**](https://www.santanderopenacademy.com/pt_br/index.html) — cursos e bolsas gratuitas de tecnologia
- [**DIO**](https://www.dio.me/) — bootcamps e trilhas em português, muitos gratuitos
- [**Google Ateliê Digital**](https://learndigital.withgoogle.com/ateliedigital) — cursos do Google com certificado

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="ingles"></a>

## 🗣️ Inglês pra programadores

A verdade: documentação, erros e as melhores vagas estão em inglês. Não precisa ser fluente — precisa ler e se virar.

- [**Duolingo**](https://www.duolingo.com/) — o básico, em lições de 5 minutos por dia
- [**Anki**](https://apps.ankiweb.net/) — flashcards com repetição espaçada; monte um baralho com os termos que você vê no código
- **Truque prático:** deixe o VS Code, o celular e os jogos em inglês. Você aprende o vocabulário técnico sem perceber

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="carreira"></a>

## 💼 Carreira e primeiro emprego

| Recurso | Pra que serve |
|---|---|
| [**LinkedIn**](https://www.linkedin.com/) | Onde recrutadores procuram; mantenha foto, resumo e projetos atualizados |
| [**Programathor**](https://programathor.com.br/) | Vagas de tecnologia no Brasil, incluindo júnior e estágio |
| [**GeekHunter**](https://www.geekhunter.com.br/) | Plataforma brasileira focada em vagas de dev |
| [**Remotar**](https://remotar.com.br/) | Vagas remotas brasileiras |
| [**GitHub**](https://github.com/) | Seu portfólio vivo: projetos fixados e README bem feito valem mais que diploma |

> [!TIP]
> 🎯 **Pra vaga júnior, o que conta:** 2–3 projetos completos publicados, GitHub organizado e saber explicar o que você construiu. Ninguém espera que você saiba tudo.

### Como pedir ajuda do jeito certo

1. Diga **o que você tentou**, **o que esperava** e **o erro exato** que apareceu
2. Cole o código e a mensagem de erro (não foto da tela!)
3. Pesquise o erro antes — e conte o que já tentou

Quem pergunta bem, recebe resposta rápido. Isso é uma habilidade profissional.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="projetos"></a>

## 🏗️ Projetos pra construir (por nível)

Tutorial sem projeto é só vídeo assistido. Construa nesta ordem:

### 🌱 Iniciante — primeiros passos

| Projeto | O que você aprende |
|---|---|
| Calculadora | Variáveis, operações, entrada do usuário |
| Lista de tarefas | Listas, adicionar/remover itens, salvar dados |
| Jogo de adivinhar o número | Condições, laços, números aleatórios |
| Página pessoal | HTML, CSS, publicar na internet |
| Conversor de moedas/temperatura | Funções e formulários |

### 🌿 Intermediário — ganhando confiança

| Projeto | O que você aprende |
|---|---|
| Site que consome uma API (PokéAPI, clima...) | Requisições, JSON, mostrar dados na tela |
| Bot de Telegram/Discord | APIs, eventos, hospedar algo rodando 24h |
| Clone simples de um site famoso | Layout, responsividade, atenção a detalhe |
| Sistema de cadastro com banco de dados | CRUD: criar, ler, atualizar e apagar dados |
| Jogo da cobrinha / Flappy Bird | Lógica de jogo, colisão, pontuação |

### 🌳 Avançado — nível portfólio

| Projeto | O que você aprende |
|---|---|
| Aplicativo completo com login | Autenticação, segurança, banco de dados |
| Chat em tempo real | WebSockets, comunicação ao vivo |
| Sua própria API | Rotas, validação, documentação |
| Contribuir num projeto open source | Git em equipe, revisão de código, comunidade |
| Um produto seu, com usuários reais | Tudo junto — e o mais importante: terminar |

> [!TIP]
> 🎯 **Regra:** termine projetos pequenos em vez de abandonar projetos gigantes. Um projeto pronto e publicado vale mais que dez pela metade.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="depurar"></a>

## 🐛 Travou? Como debugar (encontrar o erro)

Todo programador passa metade do tempo caçando erro. O método:

1. **Leia a mensagem de erro inteira.** Ela quase sempre diz o arquivo, a linha e o problema. Não tenha medo dela — ela é sua amiga.
2. **Isole o problema.** Comente metade do código. O erro sumiu? Está na metade comentada. Repita até achar a linha exata.
3. **Imprima valores.** `print()` / `console.log()` nas variáveis pra ver o que está acontecendo de verdade, não o que você *acha* que está.
4. **Explique em voz alta.** Descreva o código linha a linha pra alguém (ou pra um pato de borracha 🦆 — é técnica oficial, chama *rubber duck debugging*). O erro costuma aparecer no meio da explicação.
5. **Pesquise o erro exato** no Google entre aspas, e depois no Stack Overflow.
6. **Descanse.** 20 minutos longe da tela resolvem o que 2 horas encarando não resolvem. Sério.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="terminal"></a>

## ⌨️ Comandos de terminal que você precisa saber

Funcionam no Linux, Mac e no Termux:

```bash
pwd                 # onde estou? (mostra a pasta atual)
ls                  # lista arquivos da pasta
cd nome-da-pasta    # entra numa pasta
cd ..               # volta uma pasta
mkdir projeto       # cria uma pasta
touch arquivo.txt   # cria um arquivo vazio
cat arquivo.txt     # mostra o conteúdo do arquivo
cp a.txt b.txt      # copia
mv a.txt pasta/     # move (ou renomeia)
rm arquivo.txt      # apaga (sem lixeira, cuidado!)
clear               # limpa a tela
history             # comandos que você já usou
```

> [!CAUTION]
> ⚠️ `rm -rf` apaga tudo sem perguntar. Confira o caminho **duas vezes** antes de apertar Enter.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="internet"></a>

## 🌐 Como a internet funciona (em 30 segundos)

Quando você abre um site, acontece isto:

```mermaid
flowchart LR
    A["🧑 Você digita<br/>exemplo.com"] --> B["📖 DNS traduz<br/>pra um número (IP)"]
    B --> C["🖥️ Servidor recebe<br/>o pedido (HTTP)"]
    C --> D["🗄️ Banco de dados<br/>busca as informações"]
    D --> C
    C --> E["📄 Servidor devolve<br/>HTML, CSS e JS"]
    E --> F["🌐 Navegador monta<br/>a página na tela"]
```

- **Front-end** é o que roda no seu navegador (a página montada)
- **Back-end** é o servidor e o banco de dados (os bastidores)
- **API** é a conversa entre os dois, geralmente trocando dados em **JSON**

Entendeu esse desenho, entendeu 80% da web.

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="faq"></a>

## ❓ Perguntas que todo iniciante faz

<details>
<summary><b>Preciso ser bom em matemática?</b></summary>

<br/>

Pra maioria das áreas (web, apps, automação), **não**. Você usa lógica e operações básicas. Matemática pesada aparece em jogos 3D, IA avançada e ciência de dados — e mesmo assim dá pra aprender no caminho.

</details>

<details>
<summary><b>Preciso de faculdade?</b></summary>

<br/>

Ajuda, mas **não é obrigatório** pra entrar na área. Empresas contratam por portfólio e teste prático cada vez mais. Faculdade vale pela base teórica, rede de contatos e pra concursos — decida pelo seu contexto, não por pressão.

</details>

<details>
<summary><b>Meu computador é fraco / só tenho celular. Dá?</b></summary>

<br/>

Dá. Programação leve roda em quase qualquer máquina, e este guia tem uma [seção inteira de Termux](#termux) pra quem só tem celular, além de ferramentas online que não instalam nada.

</details>

<details>
<summary><b>Quanto tempo até conseguir um emprego?</b></summary>

<br/>

Varia muito: com estudo consistente (1–2h/dia) e projetos publicados, muita gente consegue a primeira vaga em **6 a 18 meses**. Quem promete "emprego em 30 dias" está vendendo curso, não falando a verdade.

</details>

<details>
<summary><b>A IA vai acabar com os programadores?</b></summary>

<br/>

A IA mudou o trabalho — ela escreve código repetitivo rápido — mas alguém precisa **entender o problema, revisar, corrigir e decidir**. Quem sabe programar e usa IA vira mais produtivo; quem só copia da IA sem entender fica pra trás. Aprenda a base e use a IA como acelerador.

</details>

<details>
<summary><b>Qual linguagem dá mais dinheiro?</b></summary>

<br/>

A que você domina a ponto de entregar projeto completo. Vaga boa paga por **resolver problema**, não pela linguagem da moda. Especialista em qualquer stack principal encontra trabalho.

</details>

<details>
<summary><b>Estou velho demais pra começar?</b></summary>

<br/>

Não. Tem gente entrando na área aos 30, 40, 50 anos — e a experiência de outras áreas (vendas, saúde, indústria) vira vantagem, porque você entende problemas reais que a tecnologia precisa resolver.

</details>

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="licencas"></a>

## ⚖️ Licenças — o que você pode (e não pode) copiar

Achou um código perfeito num repositório público e quer usar no seu projeto? **Público não significa livre.** Quem manda é a **licença** — o arquivo `LICENSE` na raiz do projeto.

> [!WARNING]
> 🚨 **Sem licença = todos os direitos reservados.** Você pode ler e fazer fork no GitHub, mas não tem permissão pra copiar, modificar ou redistribuir aquele código. Na dúvida, abra uma issue pedindo permissão — ou procure uma alternativa com licença.

### As licenças que você mais vai encontrar

| Licença | Em resumo | Pode usar em projeto fechado/pago? |
|---|---|---|
| **MIT** | A mais simples e comum: use quase como quiser, mantendo o aviso de copyright e o texto da licença | ✅ Sim |
| **Apache 2.0** | Parecida com a MIT, com proteção extra de patentes e obrigação de marcar o que você alterou | ✅ Sim |
| **GPL 3.0** | "Copyleft": pode usar e modificar, mas se distribuir seu programa com código GPL, ele também precisa ser aberto na mesma licença | ⚠️ Só se abrir o código |
| **Creative Commons (CC)** | Feita pra texto, imagem, música e vídeo — não pra código. Ex.: **CC BY** = pode usar dando crédito | Depende da variante |
| **Sem licença** | Nenhuma permissão dada | ❌ Não copie |

### Regras práticas pra não arrumar problema

- **Antes de copiar qualquer código**, procure o arquivo `LICENSE` do repositório e leia o resumo.
- **Imagem, música, fonte e sprite** também têm dono. "Achei no Google" não é licença — prefira os recursos gratuitos citados neste guia e confira os termos de cada um.
- **Vai publicar seu projeto?** Coloque uma licença você também, senão ninguém pode usar seu código legalmente — nem quem quer te ajudar. Na dúvida, **MIT** pro código e **CC BY 4.0** pra texto/guia.
- **Não sabe qual escolher?** O site oficial do GitHub explica cada uma em linguagem simples: [choosealicense.com](https://choosealicense.com/)

*Resumo pra estudo, não é aconselhamento jurídico. Projeto sério ou comercial: vale consultar um profissional.*

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="contribua"></a>

## 🤝 Contribua com este guia

Achou uma ferramenta útil que não está aqui? Um link quebrou? Tem uma dica melhor?

Abra uma **issue** neste repositório contando — toda sugestão boa entra na central e ajuda o próximo iniciante. 💜

<div align="right"><sub><a href="#topo">⬆ Voltar ao índice</a></sub></div>

---

<a id="conselhos"></a>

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

---

<div align="center">

✝️

> *"Porque Deus amou o mundo de tal maneira que deu o seu Filho unigênito,
> para que todo aquele que nele crê não pereça, mas tenha a vida eterna."*

**João 3:16**

</div>
