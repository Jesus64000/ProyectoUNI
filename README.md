# 📦 Sistema de Inventario (`ProyectoUNI`)

[![C#](https://img.shields.io/badge/C%23-.NET_Framework_4.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://learn.microsoft.com/es-es/dotnet/csharp/)
[![Windows Forms](https://img.shields.io/badge/UI-Windows_Forms-0078D6?style=flat-square&logo=windows&logoColor=white)](https://learn.microsoft.com/es-es/dotnet/desktop/winforms/)
[![SQL Server](https://img.shields.io/badge/DB-SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/es-es/sql-server)
[![Contexto](https://img.shields.io/badge/Contexto-Proyecto_Universitario-1d4ed8?style=flat-square)](#)

> **Contexto:** Proyecto universitario de desarrollo de software de escritorio  
> **Arquitectura:** En capas (4 capas: Entidad, Datos, Negocio y Presentación)  
> **Stack Principal:** C# (.NET Framework 4.0 / Windows Forms) + SQL Server (`System.Data.SqlClient`)

**Sistema de Inventario (`ProyectoUNI`)** es una aplicación de escritorio desarrollada con fines académicos para automatizar la gestión de productos, compras, ventas, clientes, proveedores y reportes de un negocio mediante una interfaz Windows Forms conectada a SQL Server.

---

## 🌟 Características y Módulos

### 🔐 Acceso y Administración
- **Inicio de sesión (`Login`):** validación de acceso al sistema y navegación al panel principal (`Inicio`).
- **Gestión de usuarios (`frmUsuarios`):** administración de cuentas vinculadas a roles y permisos (`Rol`, `Permiso`).
- **Datos del negocio (`frmNegocio`):** configuración de la información general del establecimiento.

### 📋 Catálogos
- **Categorías y Productos (`frmCategoria`, `frmProducto`):** alta, consulta, edición y control de inventario.
- **Clientes y Proveedores (`frmClientes`, `frmProveedores`):** registro y mantenimiento de terceros vinculados a compras y ventas.

### 💼 Operaciones Comerciales
- **Compras (`frmCompras`, `frmDetalleCompra`):** registro de abastecimiento a proveedores y consulta del detalle por operación.
- **Ventas (`frmVentas`, `frmDetalleVenta`):** registro de salidas de inventario, facturación/resumen y consulta histórica.

### 📊 Reportes
- **Módulo de reportes (`frmReportes`, `frmReporteCompras`, `frmReporteVentas`):** consulta y seguimiento de movimientos de compras y ventas.

---

## 🏗️ Arquitectura en 4 Capas

La solución (`SistemaInventario.sln`) separa responsabilidades en cuatro proyectos independientes para facilitar el mantenimiento y el aprendizaje de arquitectura clásica en .NET:

```mermaid
flowchart LR
    UI["CapaPresentacion (WinForms)"] --> BLL["CapaNegocio"]
    BLL --> DAL["CapaDatos (SqlClient)"]
    DAL --> DB[("SQL Server<br/>BD_sistema_inventario")]
    ENT["CapaEntidad (Modelos)"] -.-> UI
    ENT -.-> BLL
    ENT -.-> DAL
```

| Capa | Proyecto | Responsabilidad |
| :--- | :--- | :--- |
| **Entidad** | `CapaEntidad` | Clases de dominio: `Usuario`, `Rol`, `Permiso`, `Categoria`, `Producto`, `Cliente`, `Proveedor`, `Compra`, `DetalleCompra`, `Venta`, `DetalleVenta`. |
| **Datos** | `CapaDatos` | Acceso a SQL Server (`Conexion.cs`, `CD_Categoria`, `CD_Cliente`, `CD_Compra`, `CD_Producto`, `CD_Proveedor`, `CD_Usuario`). |
| **Negocio** | `CapaNegocio` | Reglas y puente entre presentación y datos (`CN_Usuario`). |
| **Presentación** | `CapaPresentacion` | Formularios Windows Forms (`Login`, `Inicio`, CRUDs, operaciones y reportes) y `App.config`. |

---

## 🛠️ Stack Tecnológico

- **Lenguaje y Framework:** C# sobre **.NET Framework 4.0** (`WinExe`).
- **Interfaz Gráfica:** Windows Forms.
- **Base de Datos:** Microsoft SQL Server (`System.Data.SqlClient`).
- **Entorno de Desarrollo:** Visual Studio (solución `SistemaInventario.sln`).

---

## 📁 Estructura del Repositorio

```text
ProyectoUNI/
├── CapaEntidad/            # Modelos de dominio (11 entidades)
├── CapaDatos/              # Conexión y acceso a datos (ADO.NET / SqlClient)
├── CapaNegocio/            # Lógica de negocio
├── CapaPresentacion/       # Formularios Windows Forms y App.config
├── Img/                    # Recursos gráficos del proyecto
├── packages/               # Dependencias de la solución
└── SistemaInventario.sln   # Solución de Visual Studio
```

---

## 🚀 Guía Rápida de Ejecución Local

### Requisitos previos
- **Windows** con **Visual Studio** y soporte para **.NET Framework 4.0**.
- **SQL Server** (ej. SQL Server Express) con la base de datos `BD_sistema_inventario`.

### Pasos
1. Clona el repositorio:
   ```bash
   git clone https://github.com/Jesus64000/ProyectoUNI.git
   ```
2. Abre `SistemaInventario.sln` en Visual Studio.
3. Configura la cadena de conexión `cadena_conexion` en `CapaPresentacion/App.config`:
   ```xml
   <connectionStrings>
     <add name="cadena_conexion"
          connectionString="Data Source=TU_SERVIDOR\SQLEXPRESS;Initial Catalog=BD_sistema_inventario;User ID=TU_USUARIO;Password=TU_PASSWORD"
          providerName="System.Data.SqlClient"/>
   </connectionStrings>
   ```
4. Establece `CapaPresentacion` como proyecto de inicio.
5. Compila (`Ctrl + Shift + B`) y ejecuta (`F5`).

---

## 🛡️ Notas de Proyecto Académico

- Este repositorio se conserva como registro de formación universitaria en arquitectura en capas con C# y Windows Forms.
- **Configuración de base de datos:** recuerda reemplazar los valores locales de `CapaPresentacion/App.config` por tus propias credenciales de SQL Server antes de ejecutar en otro entorno.

---

<p align="center">
  <b>Jesus Paz</b> · <a href="https://github.com/Jesus64000">GitHub</a> · <a href="https://www.linkedin.com/in/jesus-paz-32b69b204/">LinkedIn</a><br/>
  <i>Proyecto académico de Ingeniería de Sistemas.</i>
</p>
