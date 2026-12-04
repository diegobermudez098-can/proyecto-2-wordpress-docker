# Proyecto 2: Despliegue de WordPress con Docker Compose y Persistencia de Datos

Repositorio desarrollado en el marco del programa de **Análisis y Desarrollo de Software (ADSO)**. Este proyecto implementa un entorno web completo y persistente utilizando **Docker** y **Docker Compose**, integrando un servidor de aplicaciones WordPress junto a una base de datos relacional MySQL.

---

## 🚀 Arquitectura del Proyecto

El sistema se compone de dos servicios principales aislados en una red interna de Docker (`wordpress-net`), asegurando comunicación segura y persistencia de datos mediante volúmenes dedicados:

1. **Servicio Web (`wordpress`)**:
   - **Imagen oficial**: `wordpress:latest`
   - **Puerto expuesto**: `8095:80`
   - **Volumen**: `wordpress_data` (para almacenar archivos del núcleo, temas y plugins).

2. **Servicio de Base de Datos (`db`)**:
   - **Imagen oficial**: `mysql:8.0`
   - **Configuración**: Variables de entorno seguras para la creación automática de la base de datos y credenciales.
   - **Salud (`healthcheck`)**: Configurado para verificar que el motor MySQL esté completamente listo antes de permitir el arranque de WordPress.
   - **Volumen**: `db_data` (para garantizar la persistencia de las tablas y registros).

---

## 📂 Estructura del Repositorio

```text
proyecto-2-docker/
│
├── .env.example          # Plantilla de ejemplo para las variables de entorno
├── docker-compose.yml    # Archivo de orquestación de contenedores
└── README.md             # Documentación oficial del proyecto

## Configuración local

Copia .env.example a .env, personaliza los valores y ejecuta docker compose up -d. El archivo .env está excluido de Git.
