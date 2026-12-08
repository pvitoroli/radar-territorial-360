# Radar Territorial 360°

Protótipo funcional em **React + Vite + Leaflet**, preparado para publicação na Vercel e futura conexão com Google Sheets/Apps Script.

## O que já funciona

- capa imersiva e responsiva;
- menu superior com navegação por âncoras;
- mapa real com OpenStreetMap e opção de satélite;
- carregamento dinâmico das malhas municipais do IBGE;
- zoom e seleção de São Gonçalo do Amarante, Caucaia, Fortaleza e Paracuru;
- painel territorial, busca, filtros e fichas de iniciativas;
- links compartilháveis por território (`?territorio=...`);
- tema claro/escuro salvo no navegador;
- indicadores calculados a partir da base carregada;
- adaptador opcional para endpoint do Google Apps Script;
- configuração pronta para Vercel.

> **Atenção:** os conteúdos desta versão são demonstrativos e foram estruturados a partir do mapa de referência. Coordenadas comunitárias, números operacionais e descrições precisam de validação antes de uso institucional.

## Executar localmente

Requisitos: Node.js 20 ou superior.

```bash
npm install
npm run dev
```

Abra o endereço exibido pelo Vite, normalmente `http://localhost:5173`.

## Validar a versão de produção

```bash
npm run build
npm run preview
```

O build é criado em `dist/` e a prévia abre normalmente em `http://localhost:4173`.

## Publicar na Vercel pela interface

1. Envie esta pasta para um repositório no GitHub.
2. Entre em `vercel.com` com sua conta GitHub.
3. Clique em **Add New → Project**.
4. Importe o repositório.
5. Confirme:
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. Clique em **Deploy**.
7. Use o endereço de preview criado pela Vercel para os testes.

Cada novo `push` no GitHub cria outro deployment. Pull requests e branches recebem URLs próprias de preview; a branch de produção (normalmente `main`) atualiza o endereço principal.

## Acesso durante os testes

- Uma URL de preview pode ser compartilhada, mas isso não significa que ela seja privada; qualquer pessoa que descubra o endereço pode tentar acessá-la.
- Para limitar o acesso a membros com conta Vercel autorizada, use **Project Settings → Deployment Protection → Vercel Authentication**.
- Para acesso por uma senha compartilhada, a Vercel oferece **Password Protection** nos planos Pro e Enterprise. Ao configurar, escolha **All Deployments** se quiser proteger também o endereço de produção.
- Não implemente uma senha apenas no React: ela ficaria visível no código entregue ao navegador.

## Publicar pela CLI

```bash
npm install -g vercel
vercel
```

Para produção:

```bash
vercel --prod
```

## Conectar Google Sheets / Apps Script

1. Publique no Apps Script um endpoint de leitura que devolva JSON no mesmo formato de `src/data/territories.js`.
2. Na Vercel, abra **Project Settings → Environment Variables**.
3. Crie `VITE_DATA_API_URL` com a URL do endpoint.
4. Faça um novo deployment.

Se o endpoint não responder, o site carrega a base local e mostra um aviso. Variáveis prefixadas com `VITE_` ficam expostas no front-end: nunca coloque senha ou segredo nelas.

## Estrutura

```text
radar-territorial-360/
├── public/assets/
├── src/
│   ├── components/RadarMap.jsx
│   ├── data/territories.js
│   ├── services/dataService.js
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── .env.example
├── index.html
├── package.json
├── vercel.json
└── vite.config.js
```

## Segurança

Este pacote é a camada pública/de visualização. Um login implementado somente no React não protege dados. O Backstage deve usar autenticação real e operações autorizadas no servidor antes de receber conteúdo restrito.
