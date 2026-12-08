# Imperium Cuts & Craft

Site demonstrativo de barbearia, criado por **João Victor Perini Lima — Studio Code João**.

HTML, CSS e JavaScript puro. Sem bibliotecas, fontes externas, dependências ou etapa de build. Os cinco arquivos SVG são ilustrações de placeholder originais: não representam fotos de um estabelecimento real.

> **Demonstração, não uma barbearia em funcionamento:** preços, durações, endereço e horários são ilustrativos. Antes de abrir o WhatsApp, o site explica que o contato é com João, desenvolvedor do projeto. Nenhum horário é reservado.

## 1. Arquivos e visualização local

```text
imperium-cuts-craft/
├── index.html
├── README.md
├── .gitignore
├── .vercelignore
└── imagens/
    ├── hero.svg
    ├── ambiente.svg
    ├── corte.svg
    ├── barba.svg
    └── acabamento.svg
```

Abra `index.html` no navegador. Tudo funciona também localmente, sem um servidor.

Opcionalmente, com Python instalado, execute **dentro desta pasta**:

```powershell
python -m http.server 8000
```

Abra <http://localhost:8000>. Use `Ctrl+C` para parar esse servidor.

## 2. Personalização

### Serviços e valores

Procure `SERVICOS EDITAVEIS` no `index.html` desta barbearia. Edite os quatro cards diretamente no HTML:

| Serviço | Valor ilustrativo | Tempo estimado |
| --- | --- | --- |
| Corte masculino | R$ 45 | 40 minutos |
| Barba na régua | R$ 35 | 30 minutos |
| Combo corte + barba | R$ 70 | 60 minutos |
| Acabamento | R$ 20 | 15 minutos |

O JavaScript lê título e preço do próprio card para montar a mensagem do respectivo botão, sem manter uma segunda tabela de preços.

### Fotos

Copie as fotos reais autorizadas para a pasta `imagens`. No HTML, procure os comentários abaixo e troque o `src`:

| Comentário para procurar | Arquivo atual | Exemplo de foto real |
| --- | --- | --- |
| `FOTO HERO` | `./imagens/hero.svg` | `./imagens/hero.webp` |
| `FOTO GALERIA 01` | `./imagens/ambiente.svg` | `./imagens/ambiente.webp` |
| `FOTO GALERIA 02` | `./imagens/corte.svg` | `./imagens/corte.webp` |
| `FOTO GALERIA 03` | `./imagens/barba.svg` | `./imagens/barba.webp` |
| `FOTO GALERIA 04` | `./imagens/acabamento.svg` | `./imagens/acabamento.webp` |

Exemplo para o hero:

```html
<img
  src="./imagens/hero.webp"
  alt="Descreva aqui o ambiente real mostrado na fotografia"
  width="640"
  height="700"
  fetchpriority="high"
  decoding="async"
  data-photo
>
```

- Atualize o `alt`, remova o selo `Ilustração · hero.webp` e substitua as legendas `Substitua por ...` pelos textos reais.
- Se a proporção da foto for diferente, atualize `width` e `height` para suas dimensões reais; o CSS preserva o espaço do layout com `object-fit: cover`.
- Prefira WebP com largura de 1000–1400 px, idealmente abaixo de 200 KB por foto.
- Respeite maiúsculas e minúsculas. Use `/` nos caminhos do HTML, sem caminhos `C:\...`.
- Uma imagem que falhar terá um espaço de fallback limpo.

### WhatsApp e modo demonstrativo

Procure `const CONFIGURACAO` ao final do HTML:

```js
const CONFIGURACAO = {
  modoDemonstracao: true,
  whatsappDemonstracao: '5511985093865',
  whatsappBarbearia: '',
  mapsUrl: ''
};
```

Mantenha `modoDemonstracao: true` para usar este projeto no portfólio. O número `(11) 98509-3865` é do Studio Code João, **não da barbearia**. O modal avisa isso e o WhatsApp recebe uma mensagem de interesse no desenvolvimento do site, nunca uma falsa reserva.

Para uma barbearia real:

1. Preencha `whatsappBarbearia` com `55 + DDD + número`, somente dígitos.
2. Preencha `mapsUrl` com a URL HTTPS real do Google Maps.
3. Defina `modoDemonstracao: false`.
4. Procure `INFORMACOES EDITAVEIS` e atualize endereço e horários no HTML.
5. Atualize preços, fotos, metadados e descrições para o estabelecimento real.
6. Atualize também os `href` dos botões no HTML e o aviso `<noscript>` para que o contato correto funcione sem JavaScript. O navegador, por si só, não lê uma constante JavaScript quando esse recurso está desativado.

O site não oferece agenda automática nem confirma disponibilidade. O agendamento é combinado pelo WhatsApp.

## 3. Subir SOMENTE a demonstração no GitHub

**Importante:** esta pasta fica dentro da pasta do portfólio no computador. O repositório público deve conter **apenas o conteúdo de `imperium-cuts-craft`**. Não envie o `index.html` do portfólio, sua pasta `.vercel`, `.env.local`, backups nem a pasta pai `criador de site`.

### Pelo navegador — caminho mais simples

1. Entre no GitHub e abra <https://github.com/new>.
2. Nome do repositório: `imperium-cuts-craft`.
3. Visibilidade: **Public**. Crie o repositório.
4. No repositório vazio, clique em **uploading an existing file**. Se já houver arquivos, use **Add file → Upload files**.
5. Envie o `index.html`, `README.md`, `.gitignore`, `.vercelignore` e a pasta `imagens` **de dentro desta pasta**. Se o seletor do navegador ocultar os arquivos iniciados com ponto, você pode criá-los depois por **Add file → Create new file**.
6. Confirme em **Commit changes**.

Na página principal do repositório, você deve ver `index.html` e `imagens/` diretamente. Se aparecer só uma pasta `imperium-cuts-craft/`, você enviou um nível acima: na Vercel precisaria selecionar essa pasta como Root Directory.

### Alternativa pelo Git no terminal

Com Git instalado e um repositório **vazio** criado no GitHub, entre nesta pasta. No PowerShell:

```powershell
cd "C:\Users\Kanto\Documents\criador de site\imperium-cuts-craft"
git init
git add index.html imagens README.md .gitignore .vercelignore
git commit -m "Cria demonstracao Imperium Cuts and Craft"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/imperium-cuts-craft.git
git push -u origin main
```

Substitua `SEU-USUARIO` pelo seu usuário real do GitHub. Autentique pelo navegador/Git Credential Manager quando solicitado; a senha da conta não substitui um token no Git.

**Não execute `git init` na pasta pai do portfólio.** O `.gitignore` local já exclui `.vercel`, `.env*` e arquivos de dependências.

## 4. Publicar este repositório na Vercel

1. Abra <https://vercel.com/new>.
2. Em **Import Git Repository**, conecte sua conta GitHub, caso necessário.
3. Dê à integração acesso apenas ao repositório `imperium-cuts-craft`.
4. Clique em **Import** nesse repositório. **Não selecione o projeto `studiocodejoao`**, que é o portfólio já publicado.
5. Configure:

   | Campo | Valor |
   | --- | --- |
   | Project Name | `imperium-cuts-craft` ou uma variação disponível |
   | Framework Preset | `Other` |
   | Root Directory | Raiz do repositório, onde está o `index.html` |
   | Build Command | Vazio; se necessário, ative Override e deixe vazio |
   | Output Directory | `.` (raiz do projeto) |
   | Install Command | Não é necessário para este site sem `package.json` |

6. Clique em **Deploy**.
7. Copie a URL confirmada em **Settings → Domains**. Exemplo de formato: `https://imperium-cuts-craft.vercel.app`. **Este é apenas um exemplo, não uma URL já publicada ou reservada.**
8. Abra a URL em uma janela anônima para confirmar o acesso público e teste os botões em celular e desktop.

Com a integração GitHub, novos commits em `main` atualizam a demonstração automaticamente. O portfólio continua sem repositório GitHub e é atualizado separadamente pela CLI.

> O endereço `.vercel.app` não precisa ser comprado. O plano Hobby da Vercel tem restrições para uso comercial; avalie o plano adequado antes de adaptar o modelo para uma operação comercial real.

## 5. Colocar link e print no PORTFÓLIO

Aqui você vai editar **o `index.html` da pasta pai**, não o desta barbearia:

```text
criador de site/
├── index.html                       ← editar este: portfólio
├── imagens/
│   └── projetos/
│       └── imperium.webp             ← print pronto da interface
└── imperium-cuts-craft/
    ├── index.html                   ← site da barbearia
    └── ...
```

### A. Link da demonstração

No `index.html` do portfólio, use `Ctrl+F` e procure:

```text
LINK DA DEMONSTRAÇÃO 01
```

No `<a>` logo abaixo desse comentário, substitua **somente `href="#"`** pela URL de produção que a Vercel forneceu:

```html
<a
  class="text-link demo-link"
  href="https://COLE-AQUI-O-DOMINIO-REAL.vercel.app"
  data-demo
  aria-label="Ver Demonstração — Imperium Cuts & Craft"
>
  Ver Demonstração
  <svg class="icon" aria-hidden="true"><use href="#i-arrow"/></svg>
</a>
```

Preserve `data-demo`. O JavaScript que já existe no portfólio reconhece a URL preenchida e adiciona `target="_blank"` e `rel="noopener noreferrer"`. Use o endereço do **site**, não o endereço do repositório GitHub ou de uma imagem.

### B. Print da interface

Um print WebP da interface criada está preparado na pasta do portfólio em **`imagens/projetos/imperium.webp`**. Ele tem 1440 × 816 px, na proporção do card.

No `index.html` do portfólio, procure:

```text
THUMBNAIL 01 — PRINT DA IMPERIUM
```

Dentro da `<div class="project-preview">` do primeiro card, remova somente o `<svg ...>` completo, até seu `</svg>` correspondente. No lugar, cole:

```html
<img
  src="./imagens/projetos/imperium.webp"
  alt="Interface do site demonstrativo Imperium Cuts & Craft"
  width="1440"
  height="816"
  loading="lazy"
  decoding="async"
>
```

Mantenha a `<div class="project-preview">` e o resto do card. O comentário no código do portfólio já contém esse exemplo. A pasta `imagens` já está permitida no `.vercelignore` do portfólio.

Se preferir um novo print, capture o site em 1440 × 816 px, salve como WebP e substitua esse mesmo arquivo. Nunca cole o caminho local `C:\...` no `src`.

### C. Atualizar o portfólio publicado

Depois de salvar o link e o print no portfólio, execute a CLI **na pasta pai**:

```powershell
cd "C:\Users\Kanto\Documents\criador de site"
npx.cmd vercel --prod
```

Isso atualiza <https://studiocodejoao.vercel.app>. A demonstração é outro projeto, e o código do portfólio não é enviado ao GitHub.

## Documentação oficial

- [Criar repositório no GitHub](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
- [Vercel com GitHub](https://vercel.com/docs/git/vercel-for-github)
- [Build e sites estáticos na Vercel](https://vercel.com/docs/builds/configure-a-build)

---

Design e desenvolvimento: **João Victor Perini Lima — Studio Code João**.
