# ⚡ Guía de Despliegue Rápido - Bet-Copilot

**Versión**: v0.6.1  
**Fecha**: 2026-01-13  
**Tiempo Total**: 20-50 minutos (según opción)

---

## 🎯 Elige Tu Escenario

### 🖥️ Opción 1: Desarrollo Local (20 min)
Para probar la aplicación en tu máquina.

### 🌐 Opción 2: Web Terminal Local (30 min)
Para acceder desde navegador (localhost).

### 🚀 Opción 3: Producción HTTPS (50 min)
Para desplegar públicamente con SSL.

---

## 🖥️ OPCIÓN 1: Desarrollo Local

### Requisitos
- Python 3.8+
- pip3
- Git

### Pasos (20 minutos)

#### 1. Instalar Dependencias (5 min)
```bash
# Clonar repositorio (si no lo tienes)
git clone https://github.com/SebastianVernis/Bet-Copilot.git
cd Bet-Copilot

# Crear entorno virtual (RECOMENDADO)
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt
```

#### 2. Configurar API Keys (15 min)

##### A. Copiar Template
```bash
cp .env.example .env
```

##### B. Obtener API Keys

**The Odds API** (5 min):
1. Ir a https://the-odds-api.com/
2. Sign Up → Verificar email
3. Dashboard → Copiar API Key

**API-Football** (5 min):
1. Ir a https://www.api-football.com/
2. Sign Up → Verificar email
3. Dashboard → Copiar API Key

**Google Gemini** (3 min):
1. Ir a https://ai.google.dev/
2. Login con Google
3. Get API Key → Copiar

##### C. Editar .env
```bash
nano .env
# O usar tu editor: code .env, vim .env, etc.
```

Agregar:
```bash
ODDS_API_KEY=tu_odds_api_key_aqui
API_FOOTBALL_KEY=tu_football_api_key_aqui
GEMINI_API_KEY=tu_gemini_api_key_aqui
```

#### 3. Verificar Instalación (1 min)
```bash
# Verificar APIs
python scripts/check_apis.py

# Debería mostrar:
# ✅ Odds API: OK
# ✅ Football API: OK
# ✅ Gemini AI: OK
```

#### 4. Ejecutar Aplicación
```bash
# CLI Interactivo (Rich)
python3 main.py

# O TUI Dashboard (Textual)
python3 textual_main.py
```

#### 5. Usar la Aplicación
```
Bet-Copilot v0.6.1 - CLI Interactivo

Comandos disponibles:
> mercados                    # Ver mercados disponibles
> mercados soccer_la_liga     # Mercados de una liga
> analizar Arsenal vs Chelsea # Analizar partido
> salud                       # Estado de APIs
> ayuda                       # Ver ayuda
> salir                       # Salir
```

### ✅ Verificación
- [ ] Dependencias instaladas sin errores
- [ ] Archivo .env configurado con API keys
- [ ] `python scripts/check_apis.py` muestra ✅
- [ ] `python3 main.py` inicia sin errores
- [ ] Comando `mercados` muestra ligas disponibles

---

## 🌐 OPCIÓN 2: Web Terminal Local

### Requisitos
- Todo lo de Opción 1
- Docker 20.10+
- docker-compose 1.29+

### Pasos (30 minutos)

#### 1. Completar Opción 1 (20 min)
Seguir todos los pasos de "Desarrollo Local" primero.

#### 2. Configurar Docker (5 min)

##### A. Copiar Template
```bash
cp docker/.env.example docker/.env
```

##### B. Generar Password Fuerte
```bash
# Opción A: OpenSSL
openssl rand -base64 32

# Opción B: Python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# Copiar el resultado
```

##### C. Editar docker/.env
```bash
nano docker/.env
```

Configurar:
```bash
# Autenticación (CAMBIAR ESTOS VALORES)
TTYD_USER=admin_user
TTYD_PASS=TU_PASSWORD_FUERTE_AQUI

# API Keys (copiar desde .env principal)
ODDS_API_KEY=tu_odds_api_key
API_FOOTBALL_KEY=tu_football_api_key
GEMINI_API_KEY=tu_gemini_api_key
```

#### 3. Deploy Docker (5 min)
```bash
# Opción A: Script automatizado (RECOMENDADO)
./scripts/deploy_alpha.sh

# Opción B: Manual
cd docker
docker-compose build
docker-compose up -d
cd ..
```

#### 4. Verificar Despliegue
```bash
# Ver estado contenedores
docker-compose -f docker/docker-compose.yml ps

# Debería mostrar:
# NAME                  STATUS
# bet-copilot-ttyd      Up (healthy)

# Ver logs
docker-compose -f docker/docker-compose.yml logs -f ttyd
```

#### 5. Acceder al Web Terminal
```bash
# Abrir en navegador
http://localhost:7681

# Credenciales:
# Usuario: admin_user (o el que configuraste)
# Password: (el que configuraste en docker/.env)
```

### ✅ Verificación
- [ ] `docker-compose ps` muestra contenedor "Up (healthy)"
- [ ] `curl http://localhost:7681` responde (código 401 es OK)
- [ ] Navegador abre http://localhost:7681
- [ ] Login con credenciales funciona
- [ ] Terminal web muestra CLI de Bet-Copilot

---

## 🚀 OPCIÓN 3: Producción HTTPS

### Requisitos
- Todo lo de Opción 2
- Servidor VPS (DigitalOcean, Oracle, etc.)
- Dominio o subdominio
- Acceso SSH al servidor

### Pasos (50 minutos)

#### 1. Preparar Servidor (10 min)

##### A. Conectar por SSH
```bash
ssh root@tu-servidor-ip
# O: ssh ubuntu@tu-servidor-ip
```

##### B. Actualizar Sistema
```bash
sudo apt update && sudo apt upgrade -y
```

##### C. Instalar Docker
```bash
# Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# docker-compose
sudo apt install docker-compose -y

# Agregar usuario a grupo docker
sudo usermod -aG docker $USER
newgrp docker
```

##### D. Instalar Git
```bash
sudo apt install git -y
```

#### 2. Clonar y Configurar (15 min)

##### A. Clonar Repositorio
```bash
cd /opt
sudo git clone https://github.com/SebastianVernis/Bet-Copilot.git
sudo chown -R $USER:$USER Bet-Copilot
cd Bet-Copilot
```

##### B. Configurar .env Principal
```bash
cp .env.example .env
nano .env
```

Agregar tus API keys (igual que Opción 1).

##### C. Configurar docker/.env
```bash
cp docker/.env.example docker/.env
nano docker/.env
```

Configurar credenciales y API keys (igual que Opción 2).

#### 3. Generar Certificados SSL (10 min)

##### Opción A: Let's Encrypt (Dominio Real)
```bash
# Instalar certbot
sudo apt install certbot -y

# Generar certificado (requiere puerto 80 libre)
sudo certbot certonly --standalone -d betcopilot.tudominio.com

# Copiar certificados
sudo cp /etc/letsencrypt/live/betcopilot.tudominio.com/fullchain.pem docker/ssl/cert.pem
sudo cp /etc/letsencrypt/live/betcopilot.tudominio.com/privkey.pem docker/ssl/key.pem
sudo chown $USER:$USER docker/ssl/*.pem
```

##### Opción B: Self-Signed (Testing)
```bash
# Usar script incluido
./scripts/generate_ssl.sh betcopilot.tudominio.com

# Verificar
ls -la docker/ssl/
# Debe mostrar: cert.pem, key.pem
```

#### 4. Configurar Nginx (5 min)
```bash
nano docker/nginx.conf
```

Cambiar línea:
```nginx
server_name betcopilot.tudominio.com;
```

Por tu dominio real.

#### 5. Configurar Firewall (5 min)
```bash
# Instalar UFW
sudo apt install ufw -y

# Configurar reglas
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh  # IMPORTANTE: permitir SSH primero
sudo ufw allow 443/tcp  # HTTPS
sudo ufw allow 80/tcp   # HTTP
sudo ufw deny 7681/tcp  # Bloquear acceso directo a ttyd

# Activar
sudo ufw enable

# Verificar
sudo ufw status verbose
```

#### 6. Deploy con Nginx (5 min)
```bash
cd docker
docker-compose --profile production up -d
cd ..
```

#### 7. Verificar Despliegue
```bash
# Ver contenedores
docker-compose -f docker/docker-compose.yml ps

# Debería mostrar:
# bet-copilot-ttyd    Up (healthy)
# bet-copilot-nginx   Up

# Ver logs
docker-compose -f docker/docker-compose.yml logs -f

# Test local
curl -k https://localhost/terminal

# Test externo (desde tu máquina)
curl https://betcopilot.tudominio.com/terminal
```

#### 8. Configurar DNS
En tu proveedor de dominio (Cloudflare, Namecheap, etc.):
```
Tipo: A
Nombre: betcopilot (o @)
Valor: IP_DE_TU_SERVIDOR
TTL: 300
```

Esperar propagación DNS (5-30 minutos).

#### 9. Acceder
```bash
# Abrir en navegador
https://betcopilot.tudominio.com/terminal

# Credenciales: las configuradas en docker/.env
```

### ✅ Verificación
- [ ] Firewall configurado (`sudo ufw status`)
- [ ] Contenedores corriendo (`docker-compose ps`)
- [ ] SSL válido (navegador muestra candado)
- [ ] DNS resuelve a tu servidor (`nslookup betcopilot.tudominio.com`)
- [ ] Web terminal accesible públicamente
- [ ] Login funciona correctamente

---

## 🆘 Troubleshooting Rápido

### Error: "ModuleNotFoundError: No module named 'rich'"
```bash
pip3 install -r requirements.txt
```

### Error: "API key not configured"
```bash
# Verificar .env existe
ls -la .env

# Si no existe
cp .env.example .env
nano .env  # Agregar API keys
```

### Error: Docker build falla
```bash
# Verificar docker/.env existe
ls -la docker/.env

# Si no existe
cp docker/.env.example docker/.env
nano docker/.env
```

### Error: No puedo acceder a puerto 7681
```bash
# Verificar contenedor corriendo
docker-compose -f docker/docker-compose.yml ps

# Ver logs
docker-compose -f docker/docker-compose.yml logs ttyd

# Reiniciar contenedor
docker-compose -f docker/docker-compose.yml restart ttyd
```

### Error: SSL certificate invalid
```bash
# Regenerar certificados
./scripts/generate_ssl.sh betcopilot.tudominio.com

# Reiniciar nginx
docker-compose -f docker/docker-compose.yml restart nginx
```

### Error: Firewall bloquea acceso
```bash
# Verificar reglas
sudo ufw status verbose

# Permitir puertos necesarios
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp
```

---

## 📊 Comparativa de Opciones

| Característica | Opción 1 | Opción 2 | Opción 3 |
|----------------|----------|----------|----------|
| **Tiempo Setup** | 20 min | 30 min | 50 min |
| **Acceso** | Local CLI | Navegador local | Navegador público |
| **SSL/HTTPS** | ❌ | ❌ | ✅ |
| **Autenticación** | ❌ | ✅ | ✅ |
| **Firewall** | ❌ | ❌ | ✅ |
| **Dominio** | ❌ | ❌ | ✅ |
| **Producción** | ❌ | ❌ | ✅ |
| **Costo** | $0 | $0 | $0-6/mes |

---

## 🎯 Recomendaciones

### Para Desarrollo/Testing
→ **Opción 1**: Desarrollo Local
- Más rápido (20 min)
- Sin Docker necesario
- Ideal para probar features

### Para Demos/Presentaciones
→ **Opción 2**: Web Terminal Local
- Acceso desde navegador
- Múltiples usuarios locales
- Fácil de mostrar

### Para Producción
→ **Opción 3**: Producción HTTPS
- Acceso público seguro
- SSL/TLS encryption
- Autenticación robusta
- Firewall configurado

---

## 📚 Documentación Adicional

- **README.md** - Documentación completa
- **ANALISIS_PROYECTO_ESTADO.md** - Estado del proyecto
- **PENDIENTES_DESPLIEGUE.md** - Checklist detallado
- **DEPLOYMENT_RECOMMENDATIONS.md** - Opciones de hosting
- **FREE_HOSTING_OPTIONS.md** - Hosting gratuito
- **docs/web_terminal/SETUP.md** - Setup detallado web terminal

---

## 📞 Soporte

**Problemas o Preguntas**:
- Email: pelongemelo@gmail.com
- GitHub Issues: https://github.com/SebastianVernis/Bet-Copilot/issues

---

**Última actualización**: 2026-01-13  
**Versión**: 1.0
