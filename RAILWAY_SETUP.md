# 🚀 Configuração do Bot no Railway

## 📋 Variáveis de Ambiente Necessárias

### 🔑 **OBRIGATÓRIAS - API Backpack**
```bash
BACKPACK_API_KEY=sua_chave_api_aqui
BACKPACK_API_SECRET=seu_secret_api_aqui
API_URL=https://api.backpack.exchange
```

### ⚙️ **CONFIGURAÇÕES BÁSICAS**
```bash
# Estratégia: DEFAULT, AUTOMATIC_STOP, GRID, ACHIEVEMENTS
TRADING_STRATEGY=AUTOMATIC_STOP

# Logs no terminal
LOG=true

# Volume por ponto para progresso
VOLUME_BY_POINT=600
```

### 💰 **CONFIGURAÇÕES DE TRADING**
```bash
# Volume das ordens em USD
VOLUME_ORDER=100

# Máximo de ordens abertas
MAX_ORDER_OPEN=5

# Nível de certeza (0-100)
CERTAINTY=70

# Mercados permitidos (JSON array)
AUTHORIZED_MARKET=[]

# Direção única (LONG, SHORT ou vazio)
UNIQUE_TREND=
```

### 🛡️ **STOP LOSS AUTOMÁTICO**
```bash
# Gap para trailing stop
TRAILING_STOP_GAP=1

# Percentual máximo de perda
MAX_PERCENT_LOSS=1%

# Percentual máximo de lucro
MAX_PERCENT_PROFIT=2%

# Habilitar stop loss
ENABLE_STOPLOSS=true
```

### 📊 **GRID TRADING (se usar GRID mode)**
```bash
GRID_MARKET=SOL_USDC_PERP
NUMBER_OF_GRIDS=100
UPPER_PRICE=185
LOWER_PRICE=179
UPPER_FORCE_CLOSE=185.5
LOWER_FORCE_CLOSE=178
GRID_PNL=10
```

### 🏆 **ACHIEVEMENTS (se usar ACHIEVEMENTS mode)**
```bash
SPOT_MARKET=SOL_USDC
START_UTC=2024-01-01T00:00:00Z
GOAL_VOLUME=1000
```

## 🚀 Passos para Deploy

1. **Criar projeto no Railway**
2. **Conectar repositório GitHub**
3. **Configurar variáveis de ambiente**
4. **Deploy automático**

## 📊 Monitoramento

- **Health Check**: `https://seu-projeto.railway.app/health`
- **Logs**: Aba "Deployments" no Railway
- **Status**: Railway mostra uptime

## ⚠️ Importante

- Use **subconta** com fundos baixos para testes
- Configure **stop loss** adequadamente
- Monitore os **logs** regularmente
- Teste primeiro com **valores pequenos**
