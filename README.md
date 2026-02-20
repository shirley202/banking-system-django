Sistema Bancario – Django 5. 🤝 Proyecto Colaborativo
📌 Descripción

Sistema bancario web desarrollado con Django 5, Django REST Framework y autenticación basada en JWT, que permite la gestión de usuarios, cuentas bancarias y transacciones.

El sistema implementa una arquitectura modular organizada por aplicaciones, autenticación segura mediante tokens y procesamiento de tareas en segundo plano utilizando Celery.

⚙️ Tecnologías Utilizadas

Python

Django 5

Django REST Framework

Simple JWT

Celery

Redis

SQLite (entorno de desarrollo)

Jazzmin (interfaz personalizada del panel admin)

🚀 Funcionalidades Principales

Modelo de usuario personalizado

Autenticación con JWT

Gestión de cuentas bancarias

Registro de transacciones

Panel de administración personalizado

Arquitectura modular (accounts, transactions, core, api)

Procesamiento de tareas asíncronas

🏗 Arquitectura del Proyecto
accounts/        → Gestión de usuarios y cuentas  
transactions/    → Lógica de operaciones bancarias  
api/             → Endpoints REST  
core/            → Configuración central del sistema  
🔐 Seguridad

Autenticación basada en tokens (JWT)

Middleware personalizado para control de expiración

Gestión de tokens revocados (blacklist)

Configuración mediante variables de entorno

🤝 Proyecto Colaborativo

Este proyecto fue desarrollado en colaboración con compañeros como parte de una iniciativa académica.

Mi participación incluyó:

Configuración del entorno de desarrollo

Adaptación de la base de datos para ejecución local

Implementación y pruebas de autenticación

Validación de funcionalidades principales

Revisión y organización del proyecto

Este repositorio refleja mi participación y aprendizaje dentro del desarrollo del sistema.

🎯 Objetivo del Proyecto

Demostrar conocimientos en:

Desarrollo backend con Django moderno

Implementación de APIs REST

Autenticación segura con JWT

Arquitectura modular escalable

Procesamiento asíncrono con Celery