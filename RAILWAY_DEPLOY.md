# 🚂 Guia de Deploy do RemindCare no Railway

## Passo 1: Criar conta no Railway

1. Acesse: https://railway.app
2. Clique em "Start a New Project"
3. Faça login com GitHub (recomendado) ou email

## Passo 2: Criar projeto no Railway

1. No dashboard do Railway, clique em "+ New Project"
2. Selecione "Deploy from GitHub repo"
3. Se não tiver GitHub, selecione "Empty Project"

## Passo 3: Configurar banco de dados MySQL

1. No projeto Railway, clique em "+ New"
2. Selecione "Database" → "MySQL"
3. Aguarde o banco ser provisionado
4. Copie a variável `DATABASE_URL` que aparecerá automaticamente

## Passo 4: Fazer upload do código

### Opção A: Via GitHub (Recomendado)
1. Crie um repositório no GitHub
2. Faça upload do código do RemindCare
3. Conecte o Railway ao repositório

### Opção B: Via Railway CLI
1. Instale Railway CLI: `npm install -g @railway/cli`
2. Faça login: `railway login`
3. Navegue até a pasta do projeto
4. Execute: `railway up`

## Passo 5: Configurar variáveis de ambiente

No Railway, vá em "Variables" e adicione:

```
DATABASE_URL=[copiado automaticamente do MySQL]
NODE_ENV=production
PORT=3000
JWT_SECRET=[gerar uma string aleatória segura]
VITE_APP_TITLE=RemindCare
VITE_APP_LOGO=/logo.png
```

### Variáveis OAuth (IMPORTANTE):
```
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://manus.im/app-auth
VITE_APP_ID=[seu App ID do Manus]
OWNER_OPEN_ID=[seu ID de usuário]
OWNER_NAME=[seu nome]
```

**NOTA:** Você precisará criar um novo App OAuth no Manus especificamente para o Railway, pois a URL será diferente.

## Passo 6: Deploy

1. Railway fará deploy automaticamente
2. Aguarde 5-10 minutos
3. Você receberá uma URL tipo: `https://remindcare-production.up.railway.app`

## Passo 7: Configurar OAuth no Manus para Railway

1. Acesse as configurações OAuth do Manus
2. Crie um novo App ou adicione redirect URI:
   - `https://[sua-url-railway].railway.app/api/oauth/callback`

## Passo 8: Testar

1. Acesse a URL do Railway
2. Tente fazer login
3. Deve funcionar perfeitamente!

---

## ⚠️ Problemas comuns:

**Erro de banco de dados:**
- Verifique se DATABASE_URL está configurada
- Execute migrations: `pnpm db:push`

**Erro de OAuth:**
- Verifique se configurou redirect URI no Manus
- Verifique se VITE_APP_ID está correto

**App não inicia:**
- Verifique logs no Railway
- Certifique-se de que todas variáveis estão configuradas

---

## 💡 Dica:

O Railway oferece $5 de crédito gratuito por mês, suficiente para rodar o RemindCare com poucos usuários. Para escalar, você pode adicionar um cartão de crédito.

---

## 🆘 Precisa de ajuda?

Se tiver dúvidas durante o processo, me avise em qual passo está travada!

