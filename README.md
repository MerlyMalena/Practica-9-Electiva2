# Práctica 9: Hola Mundo con Docker

Aplicación web en JavaScript con Node.js, sin dependencias externas. Muestra **¡Hola Mundo!** en `/` y ofrece una comprobación de funcionamiento en `/health`.

## 1. Ejecutar la aplicación localmente

Requiere Node.js 24 o superior.

```powershell
npm start
```

Abrir http://localhost:3000. Detener con `Ctrl+C`.

## 2. Crear la imagen

Instalar y abrir [Docker Desktop para Windows](https://docs.docker.com/desktop/setup/install/windows-install/) y usar contenedores Linux. Ejecutar estos comandos desde esta carpeta:

Si PowerShell no reconoce `docker` y Docker Desktop está instalado en el perfil del usuario, agregarlo al PATH de la sesión:

```powershell
$env:Path = "$env:LOCALAPPDATA\Programs\DockerDesktop\resources\bin;$env:Path"
```

```powershell
docker build -t merlymalena/hola-mundo-devops:1.0.0 -t merlymalena/hola-mundo-devops:latest .
docker image ls merlymalena/hola-mundo-devops
```

El Dockerfile usa la [imagen oficial de Node.js](https://hub.docker.com/_/node), copia la aplicación, ejecuta el proceso como usuario sin privilegios y expone el puerto 3000. `.dockerignore` limita el contenido enviado a Docker.

## 3. Probar el contenedor

```powershell
docker run --rm -d --name hola-mundo-devops -p 3000:3000 merlymalena/hola-mundo-devops:1.0.0
Invoke-RestMethod http://localhost:3000/health
```

Abrir http://localhost:3000 y comprobar que aparece **¡Hola Mundo!**.

```powershell
docker stop hola-mundo-devops
```

Si el puerto 3000 está ocupado, usar `-p 8080:3000` y abrir http://localhost:8080.

## 4. Publicar en Docker Hub

Iniciar sesión con la cuenta **merlymalena**. `docker login` permite autenticarte mediante el navegador; no colocar contraseñas o tokens en el código.

```powershell
docker login
docker push merlymalena/hola-mundo-devops:1.0.0
docker push merlymalena/hola-mundo-devops:latest
```

Comprobar que el repositorio `hola-mundo-devops` sea público en Docker Hub para que el docente pueda revisarlo. Los comandos de autenticación se describen en la [documentación oficial](https://docs.docker.com/reference/cli/docker/login/).

## 5. Entrega

La imagen está publicada en un repositorio público de Docker Hub. Se verificaron las etiquetas `1.0.0` y `latest`, y la descarga con `docker pull` finalizó correctamente. Pegar en el aula virtual esta URL:

```text
https://hub.docker.com/r/merlymalena/hola-mundo-devops
```

Digest verificado de ambas etiquetas:

```text
sha256:5937674e92ff781eb59b71f95cb5123936fc9ab6955b51c55d8872fb78302f29
```

Para descargar y ejecutar la imagen publicada desde otra computadora:

```powershell
docker pull merlymalena/hola-mundo-devops:1.0.0
docker run --rm -p 3000:3000 merlymalena/hola-mundo-devops:1.0.0
```

El flujo realizado es: desarrollar la aplicación, empaquetarla en una imagen, probar el contenedor y distribuir la imagen mediante Docker Hub.
