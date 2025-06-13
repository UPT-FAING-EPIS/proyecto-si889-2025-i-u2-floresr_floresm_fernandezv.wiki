# UNIVERSIDAD PRIVADA DE TACNA

## FACULTAD DE INGENIERÍA
### Escuela Profesional de Ingeniería de Sistemas

---

## Proyecto: Aplicación para la Generación Automatizada de un Diccionario de Datos
### Curso: Patrones de Software
#### Docente: Mag. Patrick Cuadros Quiroga

#### Integrantes:
- **Daleska Nicolle Fernandez Villanueva** (2021070308)
- **Andree Sebastian Flores Melendez** (2017057494)
- **Mario Antonio Flores Ramos** (2018000597)

---

### Tacna – Perú
### 2025

---

## CONTROL DE VERSIONES
| Versión | Hecha por | Revisada por | Aprobada por | Fecha      | Motivo           |
|---------|-----------|--------------|--------------|------------|------------------|
| 2.0     | DFV       | AFM          | MFR          | 09/06/2025 | Versión 2.0      |

---

## Aplicación para la Generación Automatizada de un Diccionario de Datos
### Documento de Visión

#### Versión 1.0

---

## ÍNDICE GENERAL
1. [Introducción](#1-introducción)  
   1.1 [Propósito](#11-propósito)  
   1.2 [Alcance](#12-alcance)  
   1.3 [Definiciones, Siglas y Abreviaturas](#13-definiciones-siglas-y-abreviaturas)  
   1.4 [Referencias](#14-referencias)  
   1.5 [Visión General](#15-visión-general)  
2. [Posicionamiento](#2-posicionamiento)  
   2.1 [Oportunidad de negocio](#21-oportunidad-de-negocio)  
   2.2 [Definición del problema](#22-definición-del-problema)  
3. [Descripción de los interesados y usuarios](#3-descripción-de-los-interesados-y-usuarios)  
4. [Vista General del Producto](#4-vista-general-del-producto)  
5. [Características del producto](#5-características-del-producto)  
6. [Restricciones](#6-restricciones)  
7. [Rangos de calidad](#7-rangos-de-calidad)  
8. [Precedencia y Prioridad](#8-precedencia-y-prioridad)  

---

## 1. Introducción

### 1.1 Propósito
Este documento presenta la visión del proyecto **"Aplicación para la Generación Automatizada de un Diccionario de Datos"**. Su objetivo es desarrollar una herramienta que permita extraer, organizar, visualizar y generar la estructura de un diccionario de datos de forma rápida y precisa. La aplicación facilitará la documentación y el análisis de los datos, ayudando a estudiantes, desarrolladores y administradores de bases de datos.

### 1.2 Alcance
El sistema se encargará de:
- Desarrollo de una aplicación web para la generación automatizada de diccionarios de datos.
- Compatibilidad con bases de datos relacionales (MySQL, SQL Server) con posibilidad de ampliar soporte.
- Extracción automática de metadatos (tablas, columnas, claves, etc.).
- Exportación en formatos PDF y Word.
- Interfaz amigable para usuarios técnicos y estudiantes.
- Funcionalidades de seguridad básicas.

### 1.3 Definiciones, Siglas y Abreviaturas
- **Diccionario de Datos:** Documento que describe la estructura de una base de datos.
- **ERD:** Entity-Relationship Diagram.

### 1.4 Referencias
- *An Introduction to Database Systems*, C.J. Date (8ª ed.)
- *Fundamentals of Database Systems*, Elmasri & Navathe (7ª ed.)

### 1.5 Visión General
El sistema será una aplicación web para generar automáticamente diccionarios de datos, permitiendo visualizar entidades, atributos y relaciones mediante diagramas y reportes exportables.

---

## 2. Posicionamiento

### 2.1 Oportunidad de negocio
La documentación de bases de datos es clave para el mantenimiento y escalabilidad. Actualmente, este proceso es manual y propenso a errores. La automatización mejora eficiencia y reduce errores.

### 2.2 Definición del problema
La falta de documentación estructurada dificulta la comprensión y mantenimiento de bases de datos. La solución es una herramienta que automatice la extracción y organización del esquema.

---

## 3. Descripción de los interesados y usuarios

### 3.1 Resumen de los interesados
- Desarrolladores de Software
- Administradores de Bases de Datos
- Gerentes de TI
- Estudiantes e Investigadores

### 3.2 Resumen de los usuarios
- Analistas de Datos
- Estudiantes e Investigadores
- Equipos de Auditoría

### 3.3 Entorno de usuario
Usuarios de distintos niveles interactuarán con la aplicación vía navegador web. Estará optimizada para facilidad de uso y comprensión.

---

## 4. Vista General del Producto

### 4.1 Perspectiva del producto
Aplicación web con funcionalidades para generación de diccionarios de datos, exportación de reportes y visualización mediante diagramas con Mermaid.js.

### 4.2 Resumen de capacidades
- Conexión a bases de datos
- Extracción de metadatos
- Exportación PDF/Word
- Visualización de ERD
- Módulo educativo

---

## 5. Características del producto
- **Automatización completa**
- **Exportación en múltiples formatos**
- **Compatibilidad con MySQL y SQL Server**
- **Visualización con Mermaid.js**
- **Seguridad básica mediante roles**

---

## 6. Restricciones
- Solo bases relacionales inicialmente.
- Posible impacto en rendimiento con bases de datos muy grandes.

---

## 7. Rangos de calidad
- Precisión: 99.9%
- Interfaz intuitiva y responsiva
- Soporte multilenguaje

---

## 8. Precedencia y Prioridad
- Alta: Generación, compatibilidad, exportación
- Media: Personalización, reportes avanzados
- Baja: Integración BI, soporte adicional SQL

