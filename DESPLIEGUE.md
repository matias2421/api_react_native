# Publicar esta API

Esta es una bifurcación de [yeison-bf/api_react_native](https://github.com/yeison-bf/api_react_native),
la API Food Delivery del instructor. El código es suyo; lo añadido aquí es la
configuración para publicarla (`render.yaml`) y este documento.

Se publica para que la app **Sabor** funcione desde un APK instalado en
cualquier teléfono, sin que haga falta tener un computador encendido en la
misma red.

Son dos servicios gratuitos y unos quince minutos.

---

## 1. La base de datos: MongoDB Atlas

1. Crea una cuenta en <https://www.mongodb.com/cloud/atlas/register>.
2. Crea un clúster **M0** (el gratuito). Cualquier región sirve; una cercana
   responde mejor.
3. **Database Access** → *Add New Database User*. Usuario y contraseña nuevos:
   no reutilices una contraseña tuya de otro sitio. Permiso *Read and write to
   any database*. Apunta los dos valores.
4. **Network Access** → *Add IP Address* → *Allow access from anywhere*
   (`0.0.0.0/0`). Hace falta porque Render no tiene una IP fija.
5. **Database** → *Connect* → *Drivers*. Copia la cadena, que se parece a:

   ```
   mongodb+srv://USUARIO:CONTRASENA@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

   Sustituye `USUARIO` y `CONTRASENA` por los del paso 3. Si la contraseña
   tiene símbolos (`@`, `/`, `:`), hay que escribirlos codificados: Atlas
   avisa de eso al copiar.

Guarda esa cadena a mano un momento. **No la pegues en ningún archivo del
repositorio**: es una credencial.

## 2. Cargar los datos de prueba

El seed se ejecuta desde tu computador contra Atlas, una sola vez. En la
carpeta de esta API, con un `.env` que tenga `MONGODB_URI` apuntando a la
cadena de Atlas:

```powershell
npm install; npm run seed
```

Debe decir: *5 países, 5 categorías, 17 productos creados*.

Eso crea también los dos usuarios: `admin@fooddelivery.com` / `Admin123*` y
`cliente@fooddelivery.com` / `Cliente123*`.

## 3. El servidor: Render

1. Crea una cuenta en <https://render.com> y conéctala con GitHub.
2. *New* → *Blueprint* → elige este repositorio. Render lee `render.yaml`.
3. Te pedirá **`MONGODB_URI`**: pega la cadena de Atlas. El `JWT_SECRET` lo
   genera Render solo, y nadie tiene que verlo.
4. *Apply*. La primera compilación tarda unos minutos.

Al terminar, Render da una dirección parecida a
`https://sabor-api.onrender.com`. Ábrela en el navegador: tiene que responder

```json
{ "success": true, "message": "API Food Delivery funcionando", "docs": "/api/docs" }
```

## 4. Decirle a la app dónde está

En el proyecto de la app (`food-delivery`), crea un archivo `.env` con:

```
EXPO_PUBLIC_API_URL=https://sabor-api.onrender.com
```

Y vuelve a generar el APK. Quien lo instale no tendrá que configurar nada.

---

## El plan gratuito se duerme

Render apaga los servicios gratuitos tras 15 minutos sin tráfico, y tardan
cerca de un minuto en volver. No es un fallo: la primera petición después de
un rato va a tardar.

La app lo tiene en cuenta —espera lo suficiente, despierta la API en cuanto se
abre la pantalla de ingreso y avisa si tarda—, pero conviene saberlo antes de
una sustentación: **entra una vez diez minutos antes** y el servidor estará
despierto cuando toque enseñarlo.
