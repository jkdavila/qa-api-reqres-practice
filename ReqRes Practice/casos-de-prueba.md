### TC-001: Validar login fallido sin contraseña
- **Endpoint:** `POST https://reqres.in/api/login`
- **Precondición:** Contar con un usuario válido en el sistema (`peter@klaven`).
- **Pasos:**
  1. Seleccionar el método `POST` e ingresar la URL del endpoint.
  2. En la pestaña `Body → raw → JSON`, enviar el siguiente payload:
     ```json
     {
       "email": "peter@klaven",
       "password": ""
     }
     ```
  3. Hacer clic en **Send**.
- **Resultado esperado:** Código de estado `400 Bad Request` y cuerpo de respuesta `{"error": "Missing password"}`.
- **Resultado obtenido:** Código `400 Bad Request` con respuesta `{"error": "Missing password"}`.
- **Estado:** PASS

### TC-002: Validar login exitoso
- **Endpoint:** `POST https://reqres.in/api/login`
- **Precondición:** Contar con un usuario y contraseña válidos en el sistema (`eve.holt@reqres.in` / `cityslicka`).
- **Pasos:**
  1. Seleccionar el método `POST` e ingresar la URL del endpoint.
  2. En la pestaña `Body → raw → JSON`, enviar el siguiente payload:
     ```json
     {
       "email": "eve.holt@reqres.in",
       "password": "cityslicka"
     }
     ```
  3. En la pestaña `Scripts → Post-response`, agregar el siguiente script para validar el código de estado y el token:
     ```javascript
     pm.test("Status code is 200", function () {
         pm.response.to.have.status(200);
     });

     pm.test("Response includes token", function () {
         var jsonData = pm.response.json();
         pm.expect(jsonData).to.have.property("token");
     });
     ```
  4. Hacer clic en **Send**.
- **Resultado esperado:** Código de estado `200 OK` y campo `"token"` presente en la respuesta (no vacío).
- **Resultado obtenido:** Código `200 OK` con el campo `"token"` devuelto en la respuesta.
- **Estado:** PASS

### TC-003: Actualización de usuario
- **Endpoint:** `PUT https://reqres.in/api/users/2`
- **Precondición:** Existencia del usuario con ID `2`.
- **Pasos:**
  1. Seleccionar el método `PUT` e ingresar la URL del endpoint.
  2. En la pestaña `Body → raw → JSON`, enviar el siguiente payload:
     ```json
     {
       "name": "Alex",
       "job": "QA Automation Engineer"
     }
     ```
  3. Hacer clic en **Send**.
- **Resultado esperado:** Código de estado `200 OK`, campo `"job"` actualizado y presencia del campo `"updatedAt"`.
- **Resultado obtenido:** Código `200 OK`, campo `"job"` actualizado y campo `"updatedAt"` presente.
- **Estado:** PASS

### TC-004: Eliminación de usuario
- **Endpoint:** `DELETE https://reqres.in/api/users/2`
- **Precondición:** Existencia del usuario con ID `2`.
- **Pasos:**
  1. Seleccionar el método `DELETE` e ingresar la URL del endpoint.
  2. Hacer clic en **Send**.
- **Resultado esperado:** Código de estado `204 No Content` y body vacío.
- **Resultado obtenido:** Código `204 No Content` con body vacío.
- **Estado:** PASS