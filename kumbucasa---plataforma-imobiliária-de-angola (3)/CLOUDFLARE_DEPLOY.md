# Hospedagem do KumbuCasa na Cloudflare Pages

## Estrutura do repositório

O código da aplicação não está na raiz do repositório. Está dentro desta pasta:

`kumbucasa---plataforma-imobiliária-de-angola (3)/`

Por isso, ao ligar o GitHub à Cloudflare Pages, é obrigatório configurar essa pasta como **Root directory**. Não deixe a raiz como `/`.

## Configuração na Cloudflare Pages

Em **Workers & Pages → Create application → Pages → Connect to Git** (os nomes podem variar):

- **Repository:** `gomesmarceloantonio4-glitch/KumbuCasa`
- **Production branch:** `main`
- **Root directory (path):** `kumbucasa---plataforma-imobiliária-de-angola (3)`
- **Framework preset:** `Vite`
- **Build command:** `npm run build`
- **Build output directory:** `dist`

A aplicação usa Vite + React. O comando de build cria a pasta `dist` dentro da pasta do projeto.

## Variáveis de ambiente

Em **Settings → Environment variables**, configure para Production e Preview:

- `VITE_SUPABASE_URL` — URL do projeto Supabase.
- `VITE_SUPABASE_ANON_KEY` — chave pública/publishable do Supabase.
- `GEMINI_API_KEY` — apenas se as funções de servidor/IA do projeto a utilizarem; guardar como Secret e nunca colocar no código do navegador.

As variáveis com prefixo `VITE_` são incorporadas no bundle do navegador. Use nelas apenas valores destinados a ser públicos, como a chave publishable/anon do Supabase. Nunca coloque a `service_role` key ou outras credenciais privadas numa variável `VITE_`.

## Deploy pelo terminal (alternativa)

Abra o terminal dentro da pasta do projeto (a pasta que contém `package.json`) e execute:

```bash
npm install
npm run build
npx wrangler login
npx wrangler pages deploy dist --project-name=kumbucasa
```

Se o projeto Pages ainda não existir, crie-o primeiro no painel Cloudflare Pages ou use o comando de criação indicado pelo Wrangler.

## Verificação depois da publicação

1. Abra o URL `*.pages.dev` criado pela Cloudflare.
2. Teste a página inicial, navegação, registo e login.
3. Em Supabase → Authentication → URL Configuration, confirme o Site URL e adicione o domínio publicado em Redirect URLs.
4. Se usar domínio próprio, adicione também esse domínio e teste novamente.

## Atenção: ficheiro de verificação do Google

O ficheiro `google4a8b5b15cfec18d0.html` está atualmente na raiz do repositório, fora da pasta da aplicação. Para a Cloudflare o publicar, coloque-o em `public/google4a8b5b15cfec18d0.html` dentro da pasta do projeto. Assim será copiado para a raiz do site durante o build e ficará acessível pelo URL correspondente.
