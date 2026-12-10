# CONTROL (versión para ella)

Esta es una app web: funciona en el celular y en la compu, se instala en la pantalla de inicio como si fuera una app, y guarda todo en la nube (Firebase) con una cuenta propia de ella. No depende de Claude.

Son tres pasos de una sola vez: **subirla a GitHub Pages**, **crear la nube en Firebase** e **instalarla en el celular**. Todo es gratis.

---

## 1. Subir la app a GitHub Pages (5 minutos)

1. En GitHub Desktop: **File → New repository**. Nombre: `control` (o el que quieras). Creala.
2. Copiá **todos los archivos de esta carpeta** (index.html, sw.js, manifest.webmanifest, firebase-config.js, la carpeta `icons`) adentro de la carpeta del repositorio nuevo.
3. Escribí un mensaje (ej: "primera versión"), tocá **Commit to main** y después **Publish repository**. Destildá "Keep this code private" (GitHub Pages gratis necesita que sea público; los datos de ella NO quedan públicos, solo el código de la app).
4. Entrá a github.com → tu repositorio → **Settings → Pages**. En "Branch" elegí `main` y la carpeta `/ (root)`, tocá **Save**.
5. Esperá 1 o 2 minutos. La app queda en:
   `https://TU-USUARIO.github.io/control/`

Ya funciona así, pero guardando todo solo en el dispositivo. Para que se guarde en la nube, seguí con el paso 2.

## 2. Crear la nube en Firebase (10 minutos)

1. Entrá a https://console.firebase.google.com con una cuenta de Google y tocá **Crear un proyecto**. Nombre: `control`. Podés desactivar Google Analytics.
2. **Login con email:** en el menú, **Compilación → Authentication → Comenzar**. En "Proveedores de acceso" elegí **Correo electrónico/contraseña**, activalo y guardá.
3. **Dominio autorizado:** en Authentication → **Configuración → Dominios autorizados → Agregar dominio** y poné `TU-USUARIO.github.io`.
4. **Base de datos:** **Compilación → Firestore Database → Crear base de datos**. Ubicación: `southamerica-east1 (São Paulo)`. Modo: **producción**.
5. En Firestore, pestaña **Reglas**, borrá lo que hay, pegá esto y tocá **Publicar**. Así cada persona solo puede ver y cambiar sus propios datos:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

6. **Conectar la app:** tocá el engranaje ⚙ → **Configuración del proyecto**. Abajo, en "Tus apps", tocá el ícono **</>** (web), poné un nombre y tocá **Registrar app**. Te muestra un bloque `const firebaseConfig = { ... }`.
7. Abrí `firebase-config.js` con el Bloc de notas y reemplazá `null` por ese bloque, así:

   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "control-xxxx.firebaseapp.com",
     projectId: "control-xxxx",
     storageBucket: "control-xxxx.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abc123"
   };
   ```

   (Esos datos no son secretos: Firebase los pensó para ir en la página. Lo que protege los datos son las reglas del punto 5.)
8. En GitHub Desktop: **Commit** y **Push origin**. En un minuto la app ya pide crear cuenta.

## 3. Instalarla en el celular de ella

1. Abrí `https://TU-USUARIO.github.io/control/` en el celular.
   - **iPhone:** en **Safari** → botón compartir (cuadrado con flecha) → **Agregar a inicio**.
   - **Android:** en **Chrome** → menú ⋮ → **Instalar app** (o "Agregar a la pantalla principal").
2. Abrila desde el ícono: se abre a pantalla completa, **sin ninguna barra**.
3. La primera vez toca **Crear cuenta nueva** con su email y una contraseña, y después pone su nombre y su peso.
4. En la compu puede entrar al mismo link con el mismo email y ve todo igual. En Chrome/Edge de la compu también aparece **Instalar** en la barra de direcciones para tenerla como programa.

---

## Cosas para saber

- **Sin internet** la app sigue andando y sincroniza cuando vuelve la conexión.
- **Olvidó la contraseña:** en la pantalla de entrar está "Olvidé mi contraseña" y le llega un mail.
- **Cambiar el nombre de la app:** buscá `CONTROL` en `index.html` y `manifest.webmanifest` y reemplazalo.
- **Actualizar la app:** cambiás los archivos, Commit y Push. Ella ve la versión nueva la próxima vez que la abra con internet.
- **Calorías:** son un **estimado** con valores promedio por tipo de ejercicio (METs), los minutos, la intensidad y el peso. No son exactas.
- **Costo:** el plan gratis de Firebase (Spark) alcanza de sobra para una persona.
