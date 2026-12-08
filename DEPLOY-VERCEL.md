# Ativação do Radar Territorial na Vercel

## 1. Teste local antes de publicar

Instale Node.js 20+ e execute, dentro da pasta do projeto:

```bash
npm install
npm run dev
```

Abra o endereço exibido no terminal. Para simular o build final:

```bash
npm run build
npm run preview
```

## 2. Envie o projeto ao GitHub

### Pelo site do GitHub

1. Crie um repositório chamado `radar-territorial-360`.
2. Pode mantê-lo **Private**; a Vercel consegue importar repositórios privados quando você autoriza o acesso.
3. No repositório, clique em **Add file → Upload files**.
4. Arraste **o conteúdo da pasta**, mantendo `package.json`, `index.html`, `vercel.json`, `src/` e `public/` na raiz.
5. Faça o commit com a mensagem `Versão funcional inicial do Radar`.

### Pelo terminal

```bash
git init
git add .
git commit -m "Versão funcional inicial do Radar"
git branch -M main
git remote add origin URL_DO_SEU_REPOSITORIO
git push -u origin main
```

## 3. Importe na Vercel

1. Acesse `https://vercel.com/new` e entre com GitHub.
2. Localize `radar-territorial-360` e clique em **Import**.
3. Na configuração do projeto, confirme:
   - **Framework Preset:** Vite
   - **Root Directory:** `./`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
   - **Install Command:** `npm install`
4. Não é necessário criar variável de ambiente para a primeira publicação.
5. Clique em **Deploy**.
6. Ao final, clique em **Visit** para abrir a URL `*.vercel.app`.

O arquivo `vercel.json` já contém o fallback da SPA; links com `?territorio=` e navegação direta continuarão abrindo o aplicativo.

## 4. Faça este roteiro de teste

1. **Capa:** teste os botões “Explorar o radar” e “Conhecer os territórios”.
2. **Menu:** abra todas as âncoras e teste a versão mobile.
3. **Mapa:** alterne Atlas/Satélite e confirme o carregamento dos quatro limites.
4. **Busca:** procure “Caucaia”, selecione e feche o painel.
5. **Cartões:** use “Abrir no mapa”.
6. **Iniciativas:** filtre por município e abra uma ficha.
7. **Link:** copie o link de um território, abra em guia anônima e confirme a seleção automática.
8. **Tema:** alterne claro/escuro e recarregue a página.
9. **Responsividade:** teste celular, tablet e desktop.
10. **Console:** pressione F12 e confira se não há erros vermelhos.

Se `0/4 limites carregados` aparecer, verifique acesso de rede ao domínio `servicodados.ibge.gov.br`. O mapa-base e os marcadores continuam funcionando; a falha não derruba a página.

## 5. Atualizações automáticas

Depois da integração GitHub/Vercel, cada `push` cria novo deployment. A branch `main` atualiza a produção; outras branches e pull requests recebem URLs de preview próprias.

```bash
git add .
git commit -m "Descreva a alteração"
git push
```

## 6. Controle de acesso durante o teste

A URL não aparece em uma listagem pública, mas **uma URL compartilhável não é proteção de acesso**.

- **Hobby, sem custo adicional:** use **Project Settings → Deployment Protection → Vercel Authentication**. Os visitantes precisam entrar com conta Vercel autorizada no projeto.
- **Senha compartilhada:** use **Project Settings → Deployment Protection → Password Protection**. Esse recurso exige plano Pro ou Enterprise. Para proteger também a URL principal, selecione o escopo **All Deployments**.
- Não coloque uma senha em `VITE_*` ou no React: valores enviados ao navegador podem ser lidos pelo visitante.

## 7. Conectar a base futura

Quando o Apps Script estiver pronto:

1. Abra **Project Settings → Environment Variables**.
2. Crie `VITE_DATA_API_URL`.
3. Cole a URL pública de leitura do Apps Script.
4. Marque os ambientes desejados (Preview e Production).
5. Faça um novo deployment.

O JSON deve seguir o formato de `src/data/territories.js`.
