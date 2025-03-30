![image](https://github.com/user-attachments/assets/a88d4d75-ef0a-4c8b-9572-6d819cbb81ff)

# Estrategia de Gestión de Código: GitFlow

## Introducción

Para este proyecto, estamos utilizando **GitFlow** como modelo de ramificación en Git. Este enfoque nos permite gestionar el desarrollo de software de manera estructurada, asegurando estabilidad en las versiones y facilitando la colaboración entre los miembros del equipo.

## Ramas Principales

En nuestro flujo de trabajo, utilizamos dos ramas permanentes:

- **`main`**: Contiene la versión estable del software y solo se actualiza con versiones finalizadas.
- **`develop`**: Es la rama donde se integran los cambios de desarrollo en curso. Representa el estado actual del desarrollo del proyecto.

## Ramas de Soporte

Para gestionar nuevas características, correcciones de errores y versiones, utilizamos las siguientes ramas:

- **`feature/*`**: Ramas dedicadas al desarrollo de nuevas funcionalidades. Se crean a partir de `develop` y se fusionan de vuelta en `develop` una vez completadas.
- **`release/*`**: Se usan para preparar nuevas versiones. Se crean a partir de `develop`, permitiendo estabilizar el código antes de la publicación. Luego, se fusionan en `main` y `develop`.
- **`hotfix/*`**: Ramas creadas a partir de `main` para corregir errores críticos en producción. Se fusionan en `main` y `develop` una vez resuelto el problema.

## Flujo de Trabajo

### Desarrollo de una nueva funcionalidad

Para agregar una nueva funcionalidad, seguimos estos pasos:
   ```bash
   git checkout develop
   git checkout -b feature/nueva-funcionalidad
   ```
   Una vez completada, se fusiona en `develop`:
   ```bash
   git checkout develop
   git merge feature/nueva-funcionalidad
   git branch -d feature/nueva-funcionalidad
   ```

### Preparación de una nueva versión

Cuando estamos listos para lanzar una nueva versión, creamos una rama `release`:
   ```bash
   git checkout develop
   git checkout -b release/v1.0.0
   ```
   Una vez estabilizada la versión, se fusiona en `main` y `develop`:
   ```bash
   git checkout main
   git merge release/v1.0.0
   git tag v1.0.0
   git checkout develop
   git merge release/v1.0.0
   git branch -d release/v1.0.0
   ```

### Corrección de errores en producción

Si se detecta un error crítico en producción, utilizamos una rama `hotfix`:
   ```bash
   git checkout main
   git checkout -b hotfix/correccion-urgente
   ```
   Una vez corregido, el cambio se fusiona en `main` y `develop`:
   ```bash
   git checkout main
   git merge hotfix/correccion-urgente
   git tag v1.0.1
   git checkout develop
   git merge hotfix/correccion-urgente
   git branch -d hotfix/correccion-urgente
   ```
