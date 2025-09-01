# 🚀 InsightProX AI - Railway Deploy

## 📋 Deploy no Railway (5 minutos)

### **PASSO 1: Preparar Repositório**
```bash
# 1. Criar repositório no GitHub
# 2. Fazer upload destes arquivos
# 3. Commit e push
```

### **PASSO 2: Deploy no Railway**
```bash
# 1. Acessar railway.app
# 2. Conectar GitHub
# 3. Selecionar repositório
# 4. Deploy automático
```

### **PASSO 3: Configurar Variáveis**
```bash
# No painel Railway, adicionar:
SECRET_KEY=your-secret-key-here
CORS_ORIGINS=https://yourdomain.com
```

### **PASSO 4: Testar**
```bash
# Acessar URL fornecida pelo Railway
# Testar: https://your-app.railway.app/health
```

## 🔧 Arquivos Importantes

- `app.py` - Aplicação principal
- `requirements.txt` - Dependências Python
- `Procfile` - Comando de inicialização
- `railway.json` - Configurações Railway
- `runtime.txt` - Versão Python

## 🎯 Endpoints

- `GET /` - Status da API
- `GET /health` - Health check
- `GET /assessments` - Lista assessments
- `POST /assessment/{code}/submit` - Submit assessment
- `GET /relatorio/{session}` - Download relatório

## 🌐 Próximo: Cloudflare

Após deploy no Railway, configurar Cloudflare para:
- CDN global
- Proteção DDoS
- SSL automático
- Cache inteligente

