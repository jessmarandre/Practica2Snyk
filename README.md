# Práctica 2 · Detección automatizada de amenazas con Snyk

Repositorio de la Práctica 2 de *Diseño de Sistemas Software Seguros* (DSS, Máster UGR).

Contiene el proyecto web de ejemplo de la Práctica 1 (**versión original con
vulnerabilidades**, a propósito) integrado con **Snyk** para la detección
automatizada de amenazas de seguridad en cada `push` mediante GitHub Actions.

## Estructura

- Cliente web: Ionic + Angular (raíz del proyecto).
- Servicio web: Node.js + Express + SQLite3 en `server/`.
- Automatización: GitHub Actions en `.github/workflows/`.

## GitHub Actions

| Workflow | Fichero | Qué hace |
|----------|---------|----------|
| Scan code with Snyk | `.github/workflows/snyk.yml` | En cada `push`, escanea con Snyk y sube los resultados (SARIF) a *Security → Code scanning*. Es el Action de la tarea de aula (2.2.4). |
| Scan and archive code with Snyk | `.github/workflows/snyk-archive.yml` | Opcional (tarea 2.3). Escanea y, **solo si el código es seguro** (sin vulnerabilidades `high`), archiva todo el código en un ZIP. |

## Puesta en marcha (lo que debes hacer tú)

Estos pasos requieren tus cuentas y no se pueden automatizar desde aquí:

1. **Subir el código a GitHub.** El remoto ya está configurado a
   `https://github.com/ejaperezy-cloud/practica2.git`:
   ```bash
   git push -u origin main
   ```
2. **Crear cuenta en Snyk** en <https://app.snyk.io/login> e integrarla con
   GitHub (botón *GitHub* → *Get started for free*).
3. **Importar y escanear** el repositorio `practica2` desde Snyk
   (*Import and scan* o *Projects → Add projects → GitHub*).
4. **Crear el secreto `SNYK_TOKEN`** en GitHub:
   - Copia tu token en <https://app.snyk.io/account> (*Auth Token → Click to show*).
   - En el repo: *Settings → Secrets and variables → Actions → New repository secret*.
   - Nombre: `SNYK_TOKEN`; valor: el token copiado.
5. **Permisos del workflow:** *Settings → Actions → General → Workflow
   permissions* → activa *Read and write permissions*.
6. Al hacer `push`, el Action se ejecutará solo. Verás los hallazgos en
   *Security → Code scanning*.

## Ejecutar el proyecto en local (opcional)

```bash
npm install
cd server && npm install && cd ..
npm run start-server   # servicio web en http://localhost:8080
npm run start-client   # cliente web en http://localhost:8100
```

> ⚠️ Este código contiene vulnerabilidades de forma intencionada (inyección
> SQL, inyección de comandos, contraseñas en claro, etc.) para que Snyk las
> detecte. No usar en producción.
