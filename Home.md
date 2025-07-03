#  Plataforma de Venta y Consulta de Vehículos

## 📝 Descripción

ZentauriQead es una aplicación web desarrollada en React que permite a los usuarios explorar un catálogo de autos, consultar sus características, filtrarlos por categoría (marca, año, precio) y realizar reservas. Está pensada para concesionarias que desean ofrecer sus productos en línea de forma moderna y segura.

---

## 🛠️ Tecnologías Utilizadas

- **Frontend:** React + Vite  
- **Estilos:** Tailwind CSS  
- **Routing:** React Router DOM  
- **Backend:** Springboot(Java)  

---

## 📁 Estructura del Proyecto

```plaintext
C:.
├───.github
│   └───workflows
│           github-actions.yml
│
├───backend
│   │   .gitattributes
│   │   .gitignore
│   │   mvnw
│   │   mvnw.cmd
│   │   pom.xml
│   │
│   ├───.mvn
│   │   └───wrapper
│   │           maven-wrapper.properties
│   │
│   └───src
│       ├───main
│       │   ├───java
│       │   │   └───com
│       │   │       └───example
│       │   │           └───login_backend
│       │   │               │   LoginBackendApplication.java
│       │   │               │
│       │   │               ├───config
│       │   │               │       SecurityConfig.java
│       │   │               │
│       │   │               ├───controller
│       │   │               │       AuthController.java
│       │   │               │
│       │   │               ├───model
│       │   │               │       User.java
│       │   │               │
│       │   │               ├───repository
│       │   │               │       UserRepository.java
│       │   │               │
│       │   │               └───service
│       │   │                       UserService.java
│       │   │
│       │   └───resources
│       │           application.properties
│       │
│       └───test
│           ├───java
│           │   └───com
│           │       └───example
│           │           └───login_backend
│           │                   LoginBackendApplicationTests.java
│           │
│           └───resources
│                   application-test.properties
│                   data.sql
│                   schema.sql
│
└───frontend
    │   .gitignore
    │   .prettierignore
    │   .prettierrc.json
    │   commitlint.config.js
    │   eslint.config.js
    │   index.html
    │   package-lock.json
    │   package.json
    │   README.md
    │   vite.config.js
    │
    ├───.husky
    │   └───_
    │           applypatch-msg
    │           commit-msg
    │           h
    │           husky.sh
    │           post-applypatch
    │           post-checkout
    │           post-commit
    │           post-merge
    │           post-rewrite
    │           pre-applypatch
    │           pre-auto-gc
    │           pre-commit
    │           pre-merge-commit
    │           pre-push
    │           pre-rebase
    │           prepare-commit-msg
    │
    ├───public
    │       vite.svg
    │
    └───src
        │   App.jsx
        │   index.css
        │   main.jsx
        │   setupTests.js
        │
        ├───assets
        │   │   aplicaciones.png
        │   │   asistencia-mercedes.jpg
        │   │   carga.jpg
        │   │   chat-mercedes.jpg
        │   │   Connect.png
        │   │   cuartaimg.jpg
        │   │   email-contacto.jpg
        │   │   ExtrasDigitales.png
        │   │   logo.JPG
        │   │   logo2.png
        │   │   mercedes-bg.jpg
        │   │   mercedes-dentro.jpg
        │   │   mercedes-header.jpg
        │   │   modelocompra.jpg
        │   │   preguntas-mercedes.jpg
        │   │   primeraimg.jpg
        │   │   segundaimg.jpg
        │   │   Servicio1.jpg
        │   │   Servicio2.jpg
        │   │   Servicio3.jpg
        │   │   Servicio4.jpg
        │   │   Servicios.mp4
        │   │   terceraimg.jpg
        │   │
        │   └───modelos
        │           CLARojo.avif
        │           ClaseABerlina.avif
        │           ClaseACompacto.avif
        │           ClaseBCompacto.avif
        │           ClaseCBerlina.avif
        │           ClaseCLACoupé.avif
        │           ClaseCLECabrio.avif
        │           ClaseCLECoupé.avif
        │           ClaseCState.avif
        │           ClaseEBerlina.avif
        │           ClaseEQA.avif
        │           ClaseEQB.avif
        │           ClaseEQEBerlina.avif
        │           ClaseEQESuv.avif
        │           ClaseEQSBerlina.avif
        │           ClaseEQSSuv.avif
        │           ClaseEQT.avif
        │           ClaseEQV.avif
        │           ClaseGLA.avif
        │           ClaseS.avif
        │           ClaseSLarga.avif
        │           ClaseSLAShootingBrake.avif
        │           ClaseT.avif
        │           CLAVerde.avif
        │
        ├───components
        │   ├───General
        │   │       Footer.jsx
        │   │       Navbar.jsx
        │   │
        │   └───Servicios
        │           CompraServicios.jsx
        │           Contacto.jsx
        │           Cotizar.jsx
        │           Login.jsx
        │           Modelos.jsx
        │           PrincipalServicio.jsx
        │           Register.jsx
        │           SobreNosotros.jsx
        │
        ├───css
        │       Footer.css
        │       Navbar.css
        │
        └───__tests__
                PrincipalServicio.test.jsx
                SobreNosotros.test.jsx
```
---

## ✅ Funcionalidades

- Visualización de catálogo de vehículos
- Filtro por marca, modelo, año y precio
- Vista detallada de cada auto
- Formulario de contacto o reserva
- Diseño responsive
- Login  
- (en desarrollo) Panel administrativo

---

## ⚙️ Instalación

1. Clona el repositorio:

```bash
git clone https://github.com/CBElmer28/hd-22016-grupo6-apf3.git
cd hd-22016-grupo6-apf3
```

2. Instala las dependencias:

```bash
npm install
```

3. Ejecuta el proyecto:
```bash
npm run dev
```


