# Guía de Migración: n8n + Evolution API a Oracle Cloud (Gratis 24/7)

Esta guía te permitirá mover tu automatización de WhatsApp desde tu PC local a un servidor gratuito en la nube que estará encendido siempre.

## 1. Registro en Oracle Cloud
1. Entra en [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/).
2. Regístrate. Necesitarás una tarjeta para validar tu identidad (no te cobrarán nada, es solo comprobación).
3. **Región**: Selecciona la más cercana a ti (ej. Spain Central - Madrid).

## 2. Crear la Instancia (El Servidor)
1. En el menú de Oracle, ve a **Compute** > **Instances** > **Create Instance**.
2. **Name**: `Servidor-Tienda-IA`.
3. **Image and Shape**:
   - Haz clic en **Edit**.
   - **Image**: Selecciona `Canonical Ubuntu 22.04` (o la versión más reciente disponible).
   - **Shape**: Haz clic en `Change Shape`. Elige la opción **Ampere ARM**.
   - Selecciona **4 OCPUs** y **24 GB de RAM** (Esto es el máximo gratuito). Si no hay stock de ARM, usa la `VM.Standard.E2.1.Micro` (aunque es más pequeña, servirá).
4. **Networking**: Asegúrate de que "Assign a public IPv4 address" esté seleccionado.
5. **SSH Keys**:
   - Haz clic en **Save Private Key** (¡ESENCIAL! Guárdalo bien en tu PC, lo necesitas para entrar al servidor).
   - Haz clic en **Save Public Key**.
6. Haz clic en **Create**.

## 3. Abrir Puertos en la Nube
Para que internet pueda hablar con tu servidor:
1. En la página de tu instancia, haz clic en el nombre de la **Subnet** (en la sección Primary VNIC).
2. Haz clic en la **Default Security List**.
3. Haz clic en **Add Ingress Rules** y añade estas dos reglas:
   - **Regla 1 (n8n)**: Source `0.0.0.0/0`, IP Protocol `TCP`, Destination Port Range `5678`.
   - **Regla 2 (Evolution)**: Source `0.0.0.0/0`, IP Protocol `TCP`, Destination Port Range `8080`.

## 4. Configuración del Servidor (Docker)
Conéctate al servidor usando la terminal de Windows o PowerShell:
`ssh -i path/a/tu/clave.key ubuntu@TU_IP_PUBLICA`

Una vez dentro, instala Docker con estos comandos:
```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
sudo apt install docker-compose-plugin -y
```

## 5. El Archivo Docker Compose
Crea una carpeta para tu proyecto y crea el archivo de configuración:
```bash
mkdir ai-tienda && cd ai-tienda
nano docker-compose.yml
```
Pega el siguiente código (reemplaza `TU_IP_PUBLICA` por la IP que te dio Oracle):
```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=TU_IP_PUBLICA
      - NODE_FUNCTION_ALLOW_BUILTIN=*
      - WEBHOOK_URL=http://TU_IP_PUBLICA:5678/
    restart: always
    volumes:
      - ./n8n_data:/home/node/.n8n

  evolution:
    image: atendareal/evolution-api:latest
    ports:
      - "8080:8080"
    environment:
      - SERVER_URL=http://TU_IP_PUBLICA:8080
      - AUTHENTICATION_API_KEY=apikey_secreta_123
    restart: always
    volumes:
      - ./evolution_data:/evolution/instances
```
Para guardar el archivo: Presiona `CTRL+O`, luego `Enter`, y finalmente `CTRL+X`.

## 6. Arrancar la Automatización
En la misma carpeta ejecuta:
```bash
docker compose up -d
```

## 7. Pasos Finales en n8n
1. Abre tu navegador y ve a `http://TU_IP_PUBLICA:5678`.
2. Importa el archivo `n8n_workflow_final.json`.
3. Abre el nodo **Enviar Respuesta** y cambia la URL de `http://evolution-tienda:8080` a `http://localhost:8080` (o usa la IP interna si lo prefieres).
4. Configura tus credenciales de Groq API.
5. Escanea el código QR de WhatsApp en Evolution API.

¡Ya tienes tu asistente funcionando 24/7 totalmente gratis! 🚀
