# Kata 3 - Ingeniería del Software II

En esta tercera kata he desarrollado una aplicación en Java que consume un *web service* externo (**Random User API**), deserializa la respuesta en JSON usando **Gson** y la transforma a mi propio modelo siguiendo una **arquitectura hexagonal**.

## ¿Qué he hecho en esta kata?

1. **Petición HTTP (`HttpClient`):**

   * He configurado un `HttpClient`, una petición `GET` con `HttpRequest` hacia `https://randomuser.me/api?results=10` y he recogido el cuerpo de la respuesta como un `String` con el JSON en bruto.

2. **Deserialización inicial con Gson (`UserDto`):**

   * He añadido la dependencia de **Gson (`2.14.0`)** en el `pom.xml`.
   * He creado el DTO `UserDto` dentro de `adapters.dtos` replicando la estructura que devuelve la API para poder extraer y mostrar los 10 usuarios (nombre, género y edad).

3. **Arquitectura hexagonal y modelo propio:**

   * En `model` he creado el `record User` (con `name`, `gender` y `dateOfBirth`) y el `enum Gender` (`male` y `female` en minúsculas para que coincidan con el JSON y poder usar `Gender.valueOf`).
   * En `ports` he definido la interfaz `UserDeserializer`, que establece el contrato: recibe un `String` con el JSON y devuelve una `List<User>`.
   * En `adapters` he implementado `JsonRandomUserDeserializer`, que se encarga de convertir el JSON usando Gson en cuatro métodos sobrecargados (`String` -> `JsonArray` -> `JsonElement` -> `UserDto` -> `User`), utilizando `String.join`, `Gender.valueOf` e `Instant.parse`.

4. **Resultado final (`Main.java`):**

   * He limpiado el `Main` para que use `JsonRandomUserDeserializer` y muestre por consola los 10 usuarios con el formato propio del `record User`.
   * De esta forma, si en el futuro la API de Random User cambia de formato o quiero usar otro servicio web, solo tendría que modificar la carpeta `adapters` sin tocar el resto de la aplicación.

## Estructura del proyecto

* `software.ulpgc.katas.model`: `User` y `Gender`.
* `software.ulpgc.katas.ports`: `UserDeserializer`.
* `software.ulpgc.katas.adapters`: `JsonRandomUserDeserializer`.
* `software.ulpgc.katas.adapters.dtos`: `UserDto`.
* `software.ulpgc.katas.Main`: punto de entrada que lanza la petición HTTP e imprime los resultados.

## Cómo ejecutarlo

1. Abrir el proyecto en **IntelliJ IDEA**.
2. Dejar que **Maven** descargue la dependencia de Gson (`pom.xml`).
3. Ejecutar `Main.java`. Cada vez que se ejecute, se mostrarán 10 usuarios distintos en consola con su nombre completo, género y fecha de nacimiento.

## Vídeo 
Enlace al vídeo de la kata 3: https://youtu.be/3v2PxQUEKec
