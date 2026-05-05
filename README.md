# Bitácora de la Release v1.0

## 1. Fork y configuración
- Fork del repositorio original (damiancastelao/ExamenCOD) a mi cuenta.
- Clonado local del fork.
- Añadido remoto upstream y fetch de todas las ramas.

## 2. Creación de la rama readme
- Se crea desde `main` para documentar el proceso.
- Se genera este archivo README.md.

## 3. Issue #1
- Se creó el issue "Preparar release v1.0" con todos los campos completados:
  - Título, descripción, asignación, etiqueta.
- Se cierra automáticamente con los commits de fusión.

## 4. Fusión de datos en main
```bash
git checkout main
git merge datos --no-ff -m "Apartado 2 - integra rama datos (closes #1)"# Bitácora Release v1.0
