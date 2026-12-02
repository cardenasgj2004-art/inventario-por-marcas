# Inventario por marcas

Página aparte (no es parte de la app de inventario de La Guapa) para **recopilar información**: se registra cada **marca** y sus **líneas de producto**, con una descripción opcional, y la página las muestra ordenadas.

- **Registrar:** 1) la marca (elegir una o crear una nueva) y 2) la línea de producto con su descripción opcional. Una línea no se repite dentro de la misma marca.
- **Inventario ordenado:** todas las marcas; al tocar una, sus líneas. Botones Atrás / Adelante, buscador y «Editar» para cambiar o borrar.
- **Descargar Excel**, **Guardar respaldo** y **Cargar respaldo**.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página web, conectada a una base de datos en línea (Firebase · Cloud Firestore). |
| `firestore.rules` | Las reglas de seguridad que hay que publicar en Firestore. |
| `version-claude.html` | La versión que vive como página de Claude (https://claude.ai/artifact/FR5FcZbNS5CQVrdGAU9dZS). |

## Cómo se protege la información

Al entrar, la página pide una **clave de acceso** (mínimo 8 letras o números). Quien entra con la misma clave ve y registra lo mismo, en vivo. La clave nunca se guarda ni se envía: la página calcula su huella (SHA-256) y guarda los datos en `espacios/<huella>/marcas` y `espacios/<huella>/productos`. Las reglas no dejan listar los espacios, así que sin la clave no se llega a los datos. Si se olvida la clave no se puede recuperar.

Los datos de `FIREBASE` en `index.html` no son secretos (Firebase los pone en todas las páginas web); lo que protege es la clave y las reglas.

## Verla ya

- **Publicada en Vercel:** https://inventario-por-marcas.vercel.app (se actualiza sola con cada cambio en `main`).
- Vista previa directa desde este repositorio: https://raw.githack.com/cardenasgj2004-art/inventario-por-marcas/main/index.html
- Con GitHub Pages activado (paso 6 de abajo): https://cardenasgj2004-art.github.io/inventario-por-marcas/

Mientras no se pegue la configuración de Firebase, la página funciona igual pero **guarda solo en el navegador** (arriba dice «Guardado solo en este navegador»). Lo registrado así se pasa a la versión en línea con **Guardar respaldo** y después **Cargar respaldo**.

## Ponerla en marcha

1. En https://console.firebase.google.com crear un proyecto (Google Analytics no hace falta).
2. **Compilación → Firestore Database → Crear base de datos**, en modo producción.
3. En **Reglas**, reemplazar todo por el contenido de `firestore.rules` y **Publicar**.
4. En **Configuración del proyecto → Tus apps**, agregar una app **web** (`</>`) y copiar el bloque `firebaseConfig`.
5. Pegar esos valores en `const FIREBASE = { … }`, al principio del código de `index.html`.
6. Publicarla: por ejemplo con GitHub Pages (**Settings → Pages → Deploy from a branch → main**), o subir `index.html` a cualquier hosting.

El plan gratis de Firebase (Spark) alcanza de sobra: 50 000 lecturas y 20 000 escrituras por día.
