# Índices Essenciais — Deploy no Vercel

## Pré-requisitos
- Conta gratuita no [Vercel](https://vercel.com)
- Conta gratuita no [GitHub](https://github.com)
- Sua chave de API da Anthropic

---

## Passo a passo

### 1. Suba o projeto no GitHub
1. Acesse https://github.com/new e crie um repositório (ex: `indices-essenciais`)
2. Faça upload de todos os arquivos desta pasta para o repositório

### 2. Importe no Vercel
1. Acesse https://vercel.com e faça login
2. Clique em **"Add New Project"**
3. Selecione o repositório `indices-essenciais`
4. Clique em **"Deploy"** (as configurações padrão já funcionam)

### 3. Configure a chave da API
1. No painel do projeto no Vercel, vá em **Settings → Environment Variables**
2. Adicione:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-...` (sua chave)
3. Clique em **Save**
4. Vá em **Deployments** e clique em **Redeploy** para aplicar

### 4. Acesse o app
Seu dashboard estará disponível na URL gerada pelo Vercel (ex: `indices-essenciais.vercel.app`)

---

## Estrutura do projeto
```
indices-essenciais/
├── api/
│   └── extract.js       # Proxy serverless (esconde a chave da API)
├── src/
│   ├── App.jsx          # Dashboard principal
│   ├── main.jsx         # Entry point React
│   └── index.css        # Reset global
├── index.html
├── package.json
├── vite.config.js
└── vercel.json
```

## Como usar o app
1. Clique na área **"📷 PNG ou JPEG"** e selecione sua imagem
2. Ajuste a **data dos dados**
3. Clique em **"Extrair com IA"**
4. Os indicadores são detectados automaticamente e salvos no histórico
