# myCiclo · Bitácora del ciclo y apoyo al uso de EVA

**Examen Transversal · DSY1105 Desarrollo de Aplicaciones Móviles · Duoc UC**

Aplicación Android para que cada usuaria registre su ciclo menstrual y, si quiere, acompañe ese registro con las observaciones de **EVA**, el microscopio de bolsillo de myCiclo SpA.

📱 **APK firmado:** [`apk/myciclo.apk`](apk/myciclo.apk)

## 🎬 Video de la app

<div align="center">
  <video src="https://github.com/user-attachments/assets/ea24bcc8-eafe-4efa-976a-0b6623bcdd99" width="360" controls></video>
</div>

## Integrantes

**Equipo 9**

- Claudia Cardoza
- Nicolás Morales

## El caso

**myCiclo SpA** es una empresa chilena que vende **EVA**, un microscopio de bolsillo que permite observar la saliva seca. Durante el ciclo, los cambios hormonales hacen que la saliva forme patrones parecidos a hojas de **helecho**, que se asocian a los días cercanos a la ovulación.

Hoy las usuarias de EVA anotan sus observaciones a mano o en apps genéricas que **suponen ciclos de 28 días** y predicen un día exacto de ovulación. Eso no sirve para quien tiene ciclos distintos y no conversa con lo que ve en EVA.

La empresa necesitaba una app que:

- registre el ciclo de **cada usuaria con sus datos reales**, sin asumir 28 días;
- guarde las observaciones de EVA, con foto, y muestre la **ventana de 8 días** desde el primer helecho;
- funcione también para quien **no tiene EVA**;
- deje claro que EVA **no es un método anticonceptivo** ni reemplaza una consulta de salud;
- cuide los **datos de salud**, que son sensibles.

## La solución

myCiclo es una app nativa en **Kotlin con Jetpack Compose**, con arquitectura **MVVM**. Los datos de salud se guardan en el teléfono con **Room**, y el contenido educativo viene de un **microservicio propio en AWS**.

### Qué hace la app

**Primeros pasos**
- **Bienvenida con consentimiento:** antes de comenzar, la usuaria acepta que la app guarde sus datos de salud en el teléfono. Sin aceptarlo no puede avanzar, y la app guarda la fecha en que aceptó.
- **Onboarding en 6 pasos:** nombre y fecha de nacimiento (con validaciones), objetivos, último período, qué quiere registrar, si usa EVA y recordatorio diario.
- **Cuenta local opcional:** correo y contraseña cifrada (SHA-256) para proteger los registros. No se envía a ningún servidor.

**Hoy**
- Semana actual, **día del ciclo** y cuándo empezó o terminó el período.
- **Próximo período aproximado:** con al menos 2 ciclos terminados, muestra un rango calculado con los ciclos de la usuaria y explica cómo se calcula. No asume 28 días.
- **Evita**, la mascota (la lente de EVA con carita), cambia de ánimo y de mensaje según lo registrado: período, ventana EVA, período cercano o un dato educativo del día.
- Accesos rápidos a Registro diario, Registro EVA, Registrar período y Farmacias de turno.

**Registros**
- **Registro diario:** si comenzó el período, flujo, emociones, síntomas, energía, otro dato (temperatura, horas de sueño u otro) y notas. Se puede registrar hoy o días anteriores, con validación por campo y opción de **Deshacer**.
- **Registrar período:** se marcan los días en un calendario. La app crea o ajusta el inicio del ciclo y avisa si un día ya tenía una observación con helechos.
- **Registro EVA:** guía paso a paso (muestra, **secado de 1 hora** con aviso opcional y **fotografía** con la cámara) y resultado *Con helechos* o *Sin helechos*. Si se marca *Con helechos* durante el período, pide confirmar, porque es poco común.
- **Reglas que evitan datos contradictorios:** por ejemplo, el día en que comienza el período no puede quedar "Sin flujo", y la ventana EVA es la misma en todas las pantallas.

**Calendario e Historial**
- **Calendario mensual:** días de período, días con registro, helechos, **ventana EVA de 8 días** desde el primer helecho y **feriados de Chile** (API externa). Al tocar un día se ve su detalle, se puede abrir su registro, eliminar una observación o **quitar un período** marcado por error.
- **Historial:** ciclo en curso, duración promedio, gráfico de la duración de cada ciclo y de su período, y los ciclos anteriores con sus días con helechos.

**Aprender**
- **Guías de EVA** y **preguntas frecuentes** obtenidas desde nuestro microservicio. Se guarda una copia en el teléfono para verlas **sin conexión**.
- **Historia animada "Cómo usar EVA"** y enlace para comprar EVA en el sitio de myCiclo.
- **Farmacias de turno** por comuna (API del MINSAL), con horario, botón para **llamar** y **cómo llegar** en Maps. No usa la ubicación de la usuaria.
- **Dato del día:** un dato educativo breve que cambia cada día.

**Ajustes**
- Perfil, **recordatorio diario** con notificación local, mostrar u ocultar EVA, crear cuenta, cambiar contraseña o cerrar sesión.
- **Modo administrador** (oculto: 5 toques en la versión). Con inicio de sesión **JWT** permite **crear, editar y eliminar** preguntas frecuentes en el microservicio.

**Privacidad y seguridad**
- Los ciclos, registros y fotos de EVA se guardan con **Room** y archivos privados de la app. **No se envían a myCiclo.**
- Al servidor solo se le pide contenido público (guías y preguntas). Solo la administradora escribe en él, con su token.
- **Respaldo automático de Android:** al reinstalar la app se pueden recuperar los ciclos, registros y fotos.
- En todas las pantallas de EVA se recuerda que **no es un método anticonceptivo** ni reemplaza una consulta de salud.

### Backend en la nube

- Microservicio **Spring Boot + Kotlin**, con capas Controller → Service → Repository.
- **MySQL** en Docker, con tablas creadas por **Flyway**.
- Endpoints: `POST /auth/login`, CRUD de `/preguntas` y `/guias`. Leer es público; crear, editar y eliminar requiere token **JWT** (contraseñas con BCrypt).
- Desplegado en **AWS EC2** y probado con una colección de **Postman**.

### Pruebas de la API con Postman

El microservicio se probó con una colección de **Postman** de 25 peticiones y **47 pruebas**, ejecutada con el Runner contra el servidor en AWS. Las peticiones se ordenan en 6 carpetas:

| Carpeta | Qué comprueba |
|---|---|
| Diagnóstico y login | Que el backend responda y que el login entregue el token JWT, con clave incorrecta (401) y datos inválidos (400) |
| Guías y Preguntas: lectura pública | Listar sin token (200) y buscar un id que no existe (404) |
| Guías y Preguntas: CRUD administrador | Crear sin token (401), crear con datos inválidos (400), y crear (201), leer, editar (200) y eliminar (204) con token |
| Errores adicionales | Editar algo que no existe (404), id no numérico (400) y documentación Swagger (200) |

El token del login se guarda en una variable de la colección y se usa en las peticiones que lo necesitan. Los registros de prueba se eliminan al final, así la base queda igual que antes.

![Colección Postman: 47 pruebas en verde](docs/capturas/postman-47-pruebas.png)

### Calidad

- Reglas del ciclo, ventana EVA, estimación del período y mensajes de Evita como **funciones puras** en `utils/`, probadas con **JUnit**.
- ViewModels y repositorios probados con **MockK**. Más de 400 pruebas unitarias, con cobertura medida por **JaCoCo**.
- APK de release **firmado** con keystore propio.

### Capturas de pantalla

| Bienvenida |
|:---:|
| <img src="docs/capturas/00-bienvenida.png" width="200"> |
| Consentimiento: sin aceptarlo no se puede comenzar |

| Hoy | Registro diario | Registro EVA | Calendario |
|:---:|:---:|:---:|:---:|
| <img src="docs/capturas/01-hoy.png" width="200"> | <img src="docs/capturas/02-registro-diario.png" width="200"> | <img src="docs/capturas/03-registro-eva.png" width="200"> | <img src="docs/capturas/04-calendario.png" width="200"> |
| Día del ciclo, próximo período aproximado y Evita | Período, flujo, emociones, síntomas y notas | Muestra, secado de 1 hora y fotografía | Período, helechos, ventana EVA y feriados |

| Historial | Aprender | Preguntas frecuentes | Farmacias de turno |
|:---:|:---:|:---:|:---:|
| <img src="docs/capturas/05-historial.png" width="200"> | <img src="docs/capturas/06-aprender.png" width="200"> | <img src="docs/capturas/07-preguntas.png" width="200"> | <img src="docs/capturas/08-farmacias.png" width="200"> |
| Duración de cada ciclo y de cada período | Guías y contenido educativo | Desde el microservicio, con copia sin conexión | API pública del MINSAL |

### Diagrama de arquitectura

![Arquitectura de myCiclo](docs/diagramas/arquitectura.png)

- **App:** Pantalla → ViewModel (StateFlow) → Repositorio → Room o Retrofit.
- **Backend:** Controller → Service → Repository → MySQL, con tablas creadas por Flyway.
- Los datos de salud quedan en Room. Al servidor solo se le pide contenido general.

### Flujo de navegación

```mermaid
flowchart TD
    B[Bienvenida<br>consentimiento] --> O[Onboarding<br>6 pasos]
    O --> H[Hoy]
    L[Login<br>si tiene cuenta] --> H

    subgraph Barra inferior
        H
        C[Calendario]
        HI[Historial]
        A[Aprender]
    end

    H --> RD[Registro diario]
    H --> RE[Registro EVA]
    H --> RP[Registrar período]
    H --> F[Farmacias de turno]
    H --> AJ[Ajustes]
    H -->|Sugerencia| CU

    C -->|Ver o editar el día| RD

    A --> G[Guías]
    A --> PF[Preguntas frecuentes]
    A --> HE[Historia de EVA]
    A --> F

    AJ --> R[Recordatorio diario]
    AJ --> CU[Crear cuenta o<br>cambiar contraseña]
    AJ --> AD[Modo administrador<br>CRUD de preguntas]
    AJ -->|Cerrar sesión| L
```

## Tecnologías

| App Android | Backend |
|---|---|
| Kotlin, Jetpack Compose, Material 3 | Kotlin, Spring Boot |
| MVVM con ViewModel y StateFlow | Spring Security con JWT y BCrypt |
| Room (SQLite) con migraciones | MySQL en Docker, Flyway |
| Retrofit + Gson | Desplegado en AWS EC2 |
| Navigation Compose, CameraX, AlarmManager | Probado con Postman |
| JUnit + MockK, cobertura con JaCoCo | |

## Repositorios del código

- App Android: [claaudic/myciclo-app](https://github.com/claaudic/myciclo-app)
- Microservicio: [claaudic/myciclo-backend](https://github.com/claaudic/myciclo-backend)

## Instalar el APK

1. Descarga [`apk/myciclo.apk`](apk/myciclo.apk) en un teléfono Android 8.0 o superior.
2. Si Android lo pide, permite instalar apps de origen desconocido.
3. Abre el archivo e instala.

> EVA es una herramienta de autoconocimiento. **No es un método anticonceptivo** ni reemplaza una consulta de salud.
