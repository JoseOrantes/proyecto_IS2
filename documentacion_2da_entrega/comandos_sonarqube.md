# Comandos para el análisis con SonarQube (local)

El análisis se ejecutó en local, sin servicios externos. SonarQube Community corre en Docker y el scanner también corre en Docker.

> **Nota:** los comandos son una reconstrucción de la configuración usada en la prueba. Los argumentos exactos de la primera ejecución no quedaron guardados, pero estos reproducen el mismo análisis.

## 1. Levantar el servidor SonarQube

```bash
docker run -d --name sonarqube-autoventas -p 9000:9000 sonarqube:community
```

Esperar a que el servidor esté listo y abrir `http://localhost:9000` (usuario inicial `admin`). Al primer ingreso, cambiar la contraseña y crear el proyecto `autoventas-gt`. Generar un token en **My Account → Security**.

## 2. Ejecutar el scanner

Desde la raíz del repositorio:

```bash
docker run --rm --network host \
  -e SONAR_TOKEN="ACA_VA_LA_CLAVE" \
  -v "$(pwd):/usr/src" \
  -w /usr/src \
  sonarsource/sonar-scanner-cli \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.projectKey=autoventas-gt \
  -Dsonar.projectName="AutoVentas GT" \
  -Dsonar.sources=front_end,back_end \
  -Dsonar.exclusions="**/node_modules/**,**/bootstrap*/**"
```

- `SONAR_TOKEN` es la variable que lee el scanner. El token no se pasa como argumento para que no quede en el historial de comandos.
- `ACA_VA_LA_CLAVE` es un placeholder. Reemplazarlo por el token real solo en la ejecución local y nunca subirlo al repositorio.
- `**/bootstrap*/**` excluye la librería Bootstrap, que no es código del equipo. Sin esta exclusión, el conteo de líneas sube de 1849 a unas 5274.

## 3. Consultar resultados

Los resultados aparecen en `http://localhost:9000/dashboard?id=autoventas-gt`. La métrica de referencia del análisis fue Quality Gate aprobado, con 1849 líneas de código, 0 bugs, 1 vulnerabilidad y 17 code smells.

## 4. Detener el servidor

```bash
docker stop sonarqube-autoventas
```
