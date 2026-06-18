# Kaizen Studio

Site moderno, responsivo e estático para a marca Kaizen Studio.

## Estrutura

```text
index.html
style.css
script.js
assets/
vercel.json
package.json
```

## Como publicar no GitHub

1. Crie um repositório no GitHub.
2. Envie todos os arquivos desta pasta para o repositório.
3. Confirme que `index.html`, `style.css`, `script.js`, `vercel.json` e `assets/` estão na raiz do repositório.

## Como publicar na Vercel

1. Entre em https://vercel.com.
2. Clique em `Add New Project`.
3. Importe o repositório do GitHub.
4. Em `Framework Preset`, selecione `Other`.
5. Em `Build Command`, deixe vazio. Se a Vercel pedir um comando, use:

```bash
npm run build
```

6. Em `Output Directory`, deixe vazio ou use:

```bash
.
```

7. Clique em `Deploy`.

Este projeto é HTML, CSS e JavaScript puro. Portanto, não precisa de compilação real. O comando `npm run build` existe apenas para a Vercel aceitar um passo de build quando necessário.

## Onde editar

- Nome dos apps: `index.html`, seção `Apps em desenvolvimento`
- Preços: `index.html`, seção `Planos comerciais`
- WhatsApp: procure por `wa.me/5500000000000`
- Instagram: procure por `instagram.com/kaizenstudio`
- Textos: `index.html`
- Cores principais: `style.css`, bloco `:root`

## Testar localmente

Abra o `index.html` no navegador ou rode com Python:

```bash
python -m http.server 4173
```

Depois acesse:

```text
http://localhost:4173
```

Se você tiver Node.js/NPM instalado, também pode usar:

```bash
npm start
```

Depois acesse:

```text
http://localhost:4173
```
