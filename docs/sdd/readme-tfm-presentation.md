# README orientado a la presentación del TFM

## Objetivo

Organizar y completar el README de la raíz para que documente de forma clara los apartados solicitados para la presentación del TFM: descripción general, stack tecnológico, instalación y ejecución, estructura del proyecto, funcionalidades principales y credenciales de prueba.

## Fuera de alcance

- Cambios en el código de la aplicación, la configuración, las credenciales o los datos de demostración.
- Cambios en la memoria del producto o en las guías detalladas de instalación y demostración.
- Publicación, despliegue o ejecución de pruebas.

## Criterios de aceptación

- El README contiene los seis apartados solicitados, con información coherente con la memoria y las guías actuales.
- Las instrucciones distinguen los requisitos previos, la preparación desde cero y el arranque de un entorno ya configurado.
- El acceso de prueba indica el comando para cargar la demostración, un correo válido y la contraseña inicial, y advierte que son solo para desarrollo.
- El README enlaza la aplicación y Swagger de producción, y documenta por separado los accesos demo de asesoría y autónomo proporcionados por el usuario.
- La estructura refleja los directorios y módulos presentes en el repositorio.
- Los enlaces a las guías existentes permiten ampliar instalación, demostración, API y arquitectura.
- La ficha y el README registran solo información comprobada en el repositorio.

## Comprobaciones

- Contrastar stack y arquitectura con `composer.json`, `compose.yaml` y `docs/memoria.md`.
- Contrastar instalación y accesos con `docs/local-installation.md` y `docs/demo.md`.
- Contrastar módulos y directorios con el árbol actual de `src/` y la raíz.
- No se ejecutan pruebas: la tarea solo modifica documentación.

## Contexto de trabajo

La tarea queda en `feature/readme-tfm-presentation`, creada desde `develop`, para no mezclarla con `feature/unit-test-documentation` ni commitearla en `develop`. Este commit incluye el README y esta ficha. `config/reference.php` y `Aselto-Presentacion-TFM.pdf` siguen sin commit en el directorio de trabajo principal; no forman parte de esta tarea.
