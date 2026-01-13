# 📋 Pendientes para Despliegue Completo - Bet-Copilot

**Fecha**: 2026-01-13  
**Versión**: v0.6.1  
**Estado**: ⚠️ REQUIERE CONFIGURACIÓN ANTES DE DESPLIEGUE

---

## 🚨 CRÍTICO - Acción Inmediata Requerida

### 1. ⚠️ Instalar Dependencias Python

**Estado**: ❌ NO INSTALADAS  
**Prioridad**: 🔴 CRÍTICA  
**Tiempo Estimado**: 5-10 minutos

**Problema**:
```bash
$ python3 main.py
ModuleNotFoundError: No module named 'rich'
```

**Solución**:
```bash
# Opción A: Instalación global (rápida)
pip3 install -r requirements.txt

# Opción B: Entorno virtual (RECOMENDADA para desarrollo)
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# o en Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**Dependencias Requeridas** (24 paquetes):
- `aiohttp>=3.9.0` - Cliente HTTP asíncrono
- `aiosqlite>=0.19.0` - Base de datos SQLite async
- `pytest>=7.4.0` - Framework de testing
- `pytest-asyncio>=0.21.0` - Tests asíncronos
- `pytest-cov>=4.1.0` - Cobertura de tests
- `rich>=13.0.0` - CLI con formato rico
- `textual>=0.40.0` - TUI framework
- `prompt_toolkit>=3.0.0` - Autocompletado CLI
- `google-genai>=1.0.0` - Cliente Gemini AI
- `python-dotenv>=1.0.0` - Gestión de .env

**Verificación**:
```bash
# Verificar instalación
python3 -c "import rich; print('✅ Rich instalado')"
python3 -c "import textual; print('✅ Textual instalado')"
python3 -m pytest --version
```

**Impacto si NO se hace**:
- ❌ La aplicación NO puede ejecutarse
- ❌ Los tests NO pueden ejecutarse
- ❌ El Docker build FALLARÁ

---

### 2. ⚠️ Configurar API Keys

**Estado**: ❌ NO CONFIGURADAS  
**Prioridad**: 🔴 CRÍTICA  
**Tiempo Estimado**: 15-30 minutos (incluye registro en APIs)

**Problema**:
- Archivo `.env` no existe (solo `.env.example`)
- Sin API keys, la aplicación funcionará con datos mock limitados

**Solución Paso a Paso**:

#### Paso 1: Copiar Template
```bash
cp .env.example .env
```

#### Paso 2: Obtener API Keys

##### A. The Odds API (REQUERIDA)
- **URL**: https://the-odds-api.com/
- **Plan Gratis**: 500 requests/mes
- **Registro**: Email + verificación
- **Tiempo**: 5 minutos

```bash
# 1. Registrarse en the-odds-api.com
# 2. Verificar email
# 3. Dashboard → API Key
# 4. Copiar key
```

##### B. API-Football (REQUERIDA)
- **URL**: https://www.api-football.com/
- **Plan Gratis**: 100 requests/día
- **Registro**: Email + verificación
- **Tiempo**: 5 minutos

```bash
# 1. Registrarse en api-football.com
# 2. Verificar email
# 3. Dashboard → API Key
# 4. Copiar key
```

##### C. Google Gemini AI (REQUERIDA o usar Blackbox)
- **URL**: https://ai.google.dev/
- **Plan Gratis**: 60 requests/minuto
- **Registro**: Cuenta Google
- **Tiempo**: 3 minutos

```bash
# 1. Ir a ai.google.dev
# 2. Login con Google
# 3. Get API Key
# 4. Copiar key
```

##### D. Blackbox AI (OPCIONAL - Fallback para Gemini)
- **URL**: https://www.blackbox.ai/
- **Plan Gratis**: Límites generosos
- **Registro**: Email
- **Tiempo**: 3 minutos

#### Paso 3: Editar .env
```bash
nano .env
# O usar tu editor favorito: vim, code, etc.
```

**Configuración Mínima**:
```bash
# APIs REQUERIDAS
ODDS_API_KEY=tu_odds_api_key_aqui
API_FOOTBALL_KEY=tu_football_api_key_aqui
GEMINI_API_KEY=tu_gemini_api_key_aqui

# OPCIONAL (fallback para Gemini)
BLACKBOX_API_KEY=tu_blackbox_api_key_aqui

# Configuración
LOG_LEVEL=INFO
```

#### Paso 4: Verificar Configuración
```bash
# Verificar que las APIs funcionan
python scripts/check_apis.py

# O verificar credenciales
python scripts/verify_apis.py
```

**Impacto si NO se hace**:
- ⚠️ Funcionará con SimpleAnalyzer (análisis básico)
- ⚠️ NO habrá cuotas en tiempo real
- ⚠️ NO habrá estadísticas de partidos
- ⚠️ NO habrá análisis AI avanzado

---

## 🔧 IMPORTANTE - Configuración Docker (Para Web Terminal)

### 3. ⚠️ Configurar Docker Environment

**Estado**: ❌ NO CONFIGURADO  
**Prioridad**: 🟡 IMPORTANTE (solo si usas web terminal)  
**Tiempo Estimado**: 5 minutos

**Problema**:
- `docker/.env` no existe (solo `docker/.env.example`)
- Sin credenciales, el web terminal no tendrá autenticación

**Solución**:
```bash
# 1. Copiar template
cp docker/.env.example docker/.env

# 2. Editar credenciales
nano docker/.env
```

**Configuración Requerida**:
```bash
# Autenticación Web Terminal
TTYD_USER=admin_user
TTYD_PASS=tu_password_fuerte_aqui_min_16_caracteres

# API Keys (copiar desde .env principal)
ODDS_API_KEY=tu_odds_api_key
API_FOOTBALL_KEY=tu_football_api_key
GEMINI_API_KEY=tu_gemini_api_key
BLACKBOX_API_KEY=tu_blackbox_api_key

# Base de datos
DB_PATH=/data/bet_copilot.db

# Logging
LOG_LEVEL=INFO
```

**Generar Password Fuerte**:
```bash
# Opción A: OpenSSL
openssl rand -base64 32

# Opción B: Python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# Opción C: Manual (mínimo 16 caracteres)
# Ejemplo: MyStr0ng!P@ssw0rd2026#BetCopilot
```

**Verificación**:
```bash
# Verificar que el archivo existe
ls -la docker/.env

# Verificar que tiene las variables necesarias
grep -E "TTYD_USER|TTYD_PASS|ODDS_API_KEY" docker/.env
```

**Impacto si NO se hace**:
- ❌ Docker build usará credenciales por defecto (INSEGURO)
- ❌ Web terminal sin autenticación fuerte
- ⚠️ APIs no funcionarán en contenedor

---

## ✅ OPCIONAL - Mejoras y Optimizaciones

### 4. ✅ Ejecutar Tests

**Estado**: ⏳ PENDIENTE  
**Prioridad**: 🟢 OPCIONAL (pero recomendado)  
**Tiempo Estimado**: 2-5 minutos

**Objetivo**: Verificar que todo funciona correctamente

**Solución**:
```bash
# Después de instalar dependencias
pytest

# Con cobertura
pytest --cov=bet_copilot --cov-report=html

# O usar script
./scripts/run_tests.sh

# Ver reporte HTML
open htmlcov/index.html  # Mac
xdg-open htmlcov/index.html  # Linux
```

**Resultado Esperado**:
```
======================== test session starts =========================
collected 96 items

bet_copilot/tests/test_ai_client.py ........                   [  8%]
bet_copilot/tests/test_alternative_markets.py ......           [ 14%]
bet_copilot/tests/test_blackbox_client.py .....                [ 19%]
...
======================== 96 passed in 12.34s =========================
```

**Impacto si NO se hace**:
- ⚠️ No sabrás si hay errores antes de desplegar
- ⚠️ Posibles bugs en producción

---

### 5. ✅ Generar Certificados SSL (Para Producción)

**Estado**: ⏳ PENDIENTE  
**Prioridad**: 🟢 OPCIONAL (solo para HTTPS en producción)  
**Tiempo Estimado**: 5-10 minutos

**Objetivo**: Habilitar HTTPS en web terminal

#### Opción A: Self-Signed (Testing/Desarrollo)
```bash
# Usar script incluido
./scripts/generate_ssl.sh betcopilot.local

# Verificar certificados
ls -la docker/ssl/
# Debe mostrar: cert.pem, key.pem
```

#### Opción B: Let's Encrypt (Producción)
```bash
# Requiere dominio real y servidor público
sudo apt install certbot
sudo certbot certonly --standalone -d betcopilot.tudominio.com

# Copiar certificados
sudo cp /etc/letsencrypt/live/betcopilot.tudominio.com/fullchain.pem docker/ssl/cert.pem
sudo cp /etc/letsencrypt/live/betcopilot.tudominio.com/privkey.pem docker/ssl/key.pem
sudo chown $USER:$USER docker/ssl/*.pem
```

#### Opción C: Cloudflare (Producción con CDN)
```bash
# 1. Configurar dominio en Cloudflare
# 2. Habilitar SSL/TLS → Full (strict)
# 3. Usar certificado Origin de Cloudflare
# 4. Copiar cert.pem y key.pem a docker/ssl/
```

**Actualizar nginx.conf**:
```bash
nano docker/nginx.conf

# Cambiar línea:
server_name betcopilot.tudominio.com;
```

**Impacto si NO se hace**:
- ⚠️ Solo HTTP disponible (no HTTPS)
- ⚠️ Credenciales transmitidas sin cifrar
- ❌ No apto para producción pública

---

### 6. ✅ Configurar Firewall (Para Producción)

**Estado**: ⏳ PENDIENTE  
**Prioridad**: 🟢 OPCIONAL (solo para servidores públicos)  
**Tiempo Estimado**: 5 minutos

**Objetivo**: Proteger servidor de accesos no autorizados

**Solución (UFW - Ubuntu/Debian)**:
```bash
# Instalar UFW
sudo apt install ufw

# Configurar reglas
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh  # IMPORTANTE: permitir SSH primero
sudo ufw allow 443/tcp  # HTTPS
sudo ufw allow 80/tcp   # HTTP (redirect a HTTPS)
sudo ufw deny 7681/tcp  # Bloquear acceso directo a ttyd

# Activar firewall
sudo ufw enable

# Verificar estado
sudo ufw status verbose
```

**Solución (iptables - Alternativa)**:
```bash
# Permitir SSH, HTTP, HTTPS
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Bloquear ttyd directo
sudo iptables -A INPUT -p tcp --dport 7681 -j DROP

# Guardar reglas
sudo netfilter-persistent save
```

**Impacto si NO se hace**:
- ⚠️ Puerto 7681 accesible directamente (bypass Nginx)
- ⚠️ Servidor más vulnerable a ataques
- ❌ No cumple mejores prácticas de seguridad

---

### 7. ✅ Configurar Backups (Para Producción)

**Estado**: ⏳ PENDIENTE  
**Prioridad**: 🟢 OPCIONAL (recomendado para producción)  
**Tiempo Estimado**: 10-15 minutos

**Objetivo**: Proteger datos y configuración

#### Opción A: Backups Automáticos (DigitalOcean)
```bash
# Panel DigitalOcean → Droplet → Backups → Enable
# Costo: +$1.20/mes (20% del costo del droplet)
# Frecuencia: Semanal automático
```

#### Opción B: Script Manual
```bash
# Crear directorio backups
mkdir -p ~/backups

# Crear script
nano ~/backup_bet_copilot.sh
```

```bash
#!/bin/bash
# Backup Bet-Copilot

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR=~/backups
PROJECT_DIR=/opt/Bet-Copilot

# Detener contenedores
cd $PROJECT_DIR/docker
docker-compose stop

# Backup completo
tar -czf $BACKUP_DIR/bet-copilot-$DATE.tar.gz \
    $PROJECT_DIR \
    --exclude='$PROJECT_DIR/venv' \
    --exclude='$PROJECT_DIR/__pycache__'

# Backup solo base de datos
cp $PROJECT_DIR/bet_copilot.db $BACKUP_DIR/bet_copilot-$DATE.db

# Reiniciar contenedores
docker-compose start

# Limpiar backups antiguos (mantener últimos 7 días)
find $BACKUP_DIR -name "bet-copilot-*.tar.gz" -mtime +7 -delete

echo "✅ Backup completado: bet-copilot-$DATE.tar.gz"
```

```bash
# Dar permisos
chmod +x ~/backup_bet_copilot.sh

# Configurar cron (backup diario a las 3am)
crontab -e
# Agregar línea:
0 3 * * * ~/backup_bet_copilot.sh >> ~/backups/backup.log 2>&1
```

#### Opción C: Backup a Cloud (S3/Spaces)
```bash
# Instalar AWS CLI o s3cmd
pip3 install awscli

# Configurar credenciales
aws configure

# Script backup a S3
aws s3 sync ~/backups s3://mi-bucket/bet-copilot-backups/
```

**Impacto si NO se hace**:
- ⚠️ Sin protección ante fallos de hardware
- ⚠️ Sin recuperación ante errores humanos
- ⚠️ Pérdida de datos en caso de desastre

---

## 📊 Resumen de Pendientes

### Tabla de Prioridades

| # | Tarea | Prioridad | Tiempo | Estado | Impacto |
|---|-------|-----------|--------|--------|---------|
| 1 | Instalar dependencias | 🔴 CRÍTICA | 5-10 min | ❌ | App no funciona |
| 2 | Configurar API keys | 🔴 CRÍTICA | 15-30 min | ❌ | Datos limitados |
| 3 | Configurar Docker .env | 🟡 IMPORTANTE | 5 min | ❌ | Web terminal inseguro |
| 4 | Ejecutar tests | 🟢 OPCIONAL | 2-5 min | ⏳ | Verificación calidad |
| 5 | Generar SSL | 🟢 OPCIONAL | 5-10 min | ⏳ | HTTPS producción |
| 6 | Configurar firewall | 🟢 OPCIONAL | 5 min | ⏳ | Seguridad servidor |
| 7 | Configurar backups | 🟢 OPCIONAL | 10-15 min | ⏳ | Protección datos |

### Tiempo Total Estimado
- **Mínimo (solo crítico)**: 20-40 minutos
- **Recomendado (crítico + importante)**: 25-45 minutos
- **Completo (todo)**: 47-80 minutos (~1 hora)

---

## 🚀 Guía de Despliegue Rápido

### Despliegue Local (Desarrollo)

```bash
# 1. Instalar dependencias (5 min)
pip3 install -r requirements.txt

# 2. Configurar API keys (15 min)
cp .env.example .env
nano .env  # Editar con tus keys

# 3. Verificar instalación (1 min)
python scripts/check_apis.py

# 4. Ejecutar aplicación (instantáneo)
python3 main.py

# ✅ LISTO - Aplicación corriendo localmente
```

**Tiempo Total**: ~20 minutos

---

### Despliegue Docker (Web Terminal)

```bash
# 1. Completar despliegue local primero (20 min)
# ... pasos anteriores ...

# 2. Configurar Docker (5 min)
cp docker/.env.example docker/.env
nano docker/.env  # Editar credenciales

# 3. Build y deploy (2-5 min)
./scripts/deploy_alpha.sh

# 4. Verificar (instantáneo)
curl http://localhost:7681
# O abrir en navegador: http://localhost:7681

# ✅ LISTO - Web terminal funcionando
```

**Tiempo Total**: ~25-30 minutos

---

### Despliegue Producción (HTTPS)

```bash
# 1. Completar despliegue Docker primero (30 min)
# ... pasos anteriores ...

# 2. Generar SSL (5 min)
./scripts/generate_ssl.sh betcopilot.tudominio.com

# 3. Configurar Nginx (2 min)
nano docker/nginx.conf  # Actualizar server_name

# 4. Deploy con Nginx (2 min)
cd docker
docker-compose --profile production up -d

# 5. Configurar firewall (5 min)
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp
sudo ufw deny 7681/tcp
sudo ufw enable

# 6. Verificar (instantáneo)
curl https://betcopilot.tudominio.com/terminal

# ✅ LISTO - Producción con HTTPS
```

**Tiempo Total**: ~45-50 minutos

---

## 🆘 Troubleshooting

### Problema: "ModuleNotFoundError: No module named 'rich'"
**Solución**: Instalar dependencias
```bash
pip3 install -r requirements.txt
```

### Problema: "API key not configured"
**Solución**: Configurar .env
```bash
cp .env.example .env
nano .env  # Agregar API keys
```

### Problema: Docker build falla
**Solución**: Verificar docker/.env existe
```bash
ls -la docker/.env
# Si no existe:
cp docker/.env.example docker/.env
```

### Problema: No puedo acceder a puerto 7681
**Solución**: Verificar contenedor corriendo
```bash
docker-compose ps
docker-compose logs ttyd
```

### Problema: SSL certificate invalid
**Solución**: Regenerar certificados
```bash
./scripts/generate_ssl.sh betcopilot.tudominio.com
docker-compose restart nginx
```

---

## 📞 Soporte

**Documentación Completa**:
- `README.md` - Guía principal
- `ANALISIS_PROYECTO_ESTADO.md` - Estado actual del proyecto
- `DEPLOYMENT_RECOMMENDATIONS.md` - Opciones de hosting
- `FREE_HOSTING_OPTIONS.md` - Hosting gratuito
- `docs/web_terminal/SETUP.md` - Setup web terminal

**Contacto**:
- Email: pelongemelo@gmail.com
- GitHub: [@SebastianVernis](https://github.com/SebastianVernis)

---

**Última actualización**: 2026-01-13  
**Versión del documento**: 1.0
