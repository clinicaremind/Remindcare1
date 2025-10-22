# 🌿 RemindCare

Aplicativo web PWA para acompanhamento de bem-estar mental e autocuidado.

## 📋 Funcionalidades

- ✅ Registro de humor diário
- ✅ Acompanhamento de atividades físicas
- ✅ Journaling e 5 Minutes Journal
- ✅ Diário alimentar
- ✅ Controle de medicações com lembretes
- ✅ Registro do sono
- ✅ Meditações guiadas
- ✅ Conteúdos educativos
- ✅ Dashboard administrativo
- ✅ Sistema de solicitação de receitas
- ✅ Conformidade com LGPD

## 🚀 Deploy no Railway

### 1. Banco de Dados
- Adicione um serviço MySQL no Railway
- Copie a variável `DATABASE_URL` gerada automaticamente

### 2. Variáveis de Ambiente
Configure as seguintes variáveis no Railway:

```
DATABASE_URL=[copiado do MySQL]
NODE_ENV=production
PORT=3000
JWT_SECRET=[string aleatória segura]
VITE_APP_TITLE=RemindCare
VITE_APP_LOGO=/logo.png
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://manus.im/app-auth
VITE_APP_ID=[seu App ID do Manus]
OWNER_OPEN_ID=[seu ID de usuário]
OWNER_NAME=[seu nome]
```

### 3. Deploy
- Conecte este repositório ao Railway
- O deploy será automático
- Aguarde 5-10 minutos

### 4. Configurar OAuth
- Após o deploy, copie a URL gerada pelo Railway
- Configure no Manus OAuth: `https://[sua-url].railway.app/api/oauth/callback`

## 🛠️ Tecnologias

- **Frontend:** React 19, Tailwind CSS 4, shadcn/ui
- **Backend:** Node.js, Express, tRPC
- **Banco de Dados:** MySQL com Drizzle ORM
- **Autenticação:** OAuth via Manus
- **PWA:** Service Workers, Manifest

## 📝 Licença

Propriedade privada - Todos os direitos reservados
