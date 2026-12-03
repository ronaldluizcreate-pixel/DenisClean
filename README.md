# DenisClean · Cadastro e Indicações

Site de cadastro de clientes com link de indicação. Cada cliente recebe um link
(`?i=CÓDIGO`); com **3 pessoas cadastradas por esse link** ele ganha **70% de desconto**.
Painel exclusivo do Denis (login com e-mail e senha) para ver clientes e indicações.

Arquivos: `index.html` (site) · `logo.jpg` · `firestore.rules` (segurança do banco).

## 1. Criar o projeto no Firebase (grátis)
1. Acesse https://console.firebase.google.com → **Adicionar projeto** (pode desativar o Google Analytics).
2. **Build → Firestore Database → Criar banco de dados** → modo **produção** → região `southamerica-east1` (São Paulo).
3. **Build → Authentication → Vamos começar → E-mail/senha → Ativar**.
4. Aba **Users → Adicionar usuário**: crie a conta do Denis (e-mail + senha forte). **Faça isso antes de divulgar o site.**
5. **Engrenagem → Configurações do projeto → Seus apps → `</>` (Web)** → registre o app e copie o `firebaseConfig`.

## 2. Configurar os arquivos
1. Em `index.html`, procure `COLE A CONFIGURAÇÃO` e preencha `apiKey`, `authDomain`, `projectId` e `appId`.
   (Essas chaves são públicas por natureza; quem protege os dados são as regras.)
2. Em `firestore.rules`, troque `EMAIL_DO_DENIS@gmail.com` pelo e-mail criado no passo 1.4.
3. No Firebase: **Firestore → Regras** → cole o conteúdo de `firestore.rules` → **Publicar**.

## 3. Publicar no GitHub Pages
1. Crie um repositório no GitHub e envie os 4 arquivos (pode arrastar no site do GitHub).
2. **Settings → Pages → Branch `main` / pasta `/ (root)` → Save**. O endereço será `https://SEU-USUARIO.github.io/SEU-REPO/`.
3. No Firebase: **Authentication → Settings → Domínios autorizados → Adicionar** `SEU-USUARIO.github.io`.
4. Em `index.html`, troque `SEU-USUARIO`/`SEU-REPO` na tag `og:image` (faz a logo aparecer na prévia do WhatsApp).

## 4. Testar
- Abra o site, cadastre um cliente e copie o link gerado.
- Abra o link em aba anônima, cadastre outra pessoa: o contador do primeiro cliente deve ir para 1/3.
- Role até o rodapé → **Área do Denis** → entre com o e-mail e senha para ver o painel.

## Segurança e limites
- Qualquer pessoa só consegue **criar** o próprio cadastro; ler a lista completa exige o login do Denis (regras do Firestore).
- Quem não é o Denis vê apenas o primeiro nome de quem indicou e a contagem de indicações.
- O código do cliente deriva do telefone; não é segredo, mas não dá acesso a nenhum dado pessoal.
- Cadastros falsos (para inflar indicações) são possíveis; o painel mostra "veio de" para o Denis conferir antes de conceder o desconto.
- Opcional: Google Cloud Console → Credenciais → restringir a API key ao seu domínio, e ativar o App Check.
- Plano gratuito do Firebase (Spark) é mais que suficiente para esse volume.
