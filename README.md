# 🌍 EUSEARCH

* **Autor:** Ágatha Recio Peláez
* **Tipo de proyecto:** Plataforma comunitaria
* **Área o ámbito:** Movilidad europea

## 📖 Descripción del proyecto
Una plataforma web que conecta a jóvenes con entidades y organizaciones nacionales e internacionales, facilitando el acceso a proyectos Erasmus+, voluntariados del Cuerpo Europeo de Solidaridad (C.E.S.), Consejos Locales de Infancia y Adolescencia (C.L.I.A.) e iniciativas como DiscoverEU. Permitirá buscar oportunidades, conocer asociaciones y contactar con organizaciones. Su objetivo es fomentar la participación juvenil, el voluntariado, la movilidad internacional y la colaboración entre jóvenes y entidades europeas.

---

## 👥 1. Roles del sistema

El sistema cuenta con los siguientes perfiles de acceso:

*   **Anónimo:** Representa al usuario público no autenticado.
*   **Joven:** Representa al público objetivo de la plataforma. 
*   **Entidad:** Representa a las asociaciones, instituciones o consejos locales validados en la plataforma. 
*   **Moderador:** Rol con privilegios globales y control total sobre la plataforma comunitaria. 

---

## ⚙️ 2. Requisitos funcionales

A continuación se detallan las acciones que puede realizar cada rol de usuario (`RF`).

| Código | Rol | Descripción del requisito |
| :--- | :--- | :--- |
| **RF-01** | Anónimo | Visualizar el listado completo de proyectos Erasmus+, voluntariados del Cuerpo Europeo de Solidaridad e iniciativas en la plataforma. |
| **RF-02** | Anónimo | Buscar y filtrar oportunidades, requiriendo registro en el sistema para poder contactar o interactuar. |
| **RF-03** | Joven | Crear nuevas publicaciones, editar el texto de sus propias publicaciones y eliminarlas de la plataforma. |
| **RF-04** | Joven | Añadir comentarios y registrar un 'Me gusta' en las publicaciones creadas por otros usuarios. |
| **RF-05** | Joven | Eliminar únicamente sus propios comentarios o 'Me gusta' otorgados previamente. |
| **RF-06** | Joven | Inscribirse o enviar una solicitud de participación en ofertas de proyectos y voluntariados publicadas. |
| **RF-07** | Entidad | Crear, modificar la descripción, actualizar la fecha de cierre y eliminar ofertas de proyectos o voluntariados vinculados a su asociación. |
| **RF-08** | Entidad | Consultar los datos de contacto y el perfil de los jóvenes que se han inscrito en sus ofertas publicadas. |
| **RF-09** | Moderador | Eliminar cualquier publicación, comentario o proyecto de cualquier usuario o entidad en el sistema. |
| **RF-10** | Moderador | Consultar el listado de usuarios y cambiar el estado de las cuentas a 'Activa', 'Suspendida' o 'Eliminada'. |
| **RF-11** | Moderador | Aprobar o rechazar la solicitud de registro de nuevas entidades antes de que estas puedan publicar oportunidades en la plataforma. |

---

## 📐 3. Modelo entidad-relacion

<img width="4227" height="8192" alt="diagramaE-R" src="https://github.com/user-attachments/assets/d5741a8b-d36d-4434-829f-8d8510aa5980" />


## 4. Vistas

4.1. Listado de vistas

🌐 Vistas públicas (Rol: Anónimo)

Accesibles para cualquier visitante sin necesidad de autenticación.

* V-01: Inicio (/) — Página principal de presentación de EUSEARCH, acceso rápido a los programas europeos (Erasmus+, C.E.S., C.L.I.A., DiscoverEU), buscador general y oportunidades destacadas.
* V-02: Explorar oportunidades (/oportunidades) — Listado completo de proyectos Erasmus+, voluntariados del C.E.S. e iniciativas, con barra de búsqueda y filtros por tipo de programa, país, temática o fecha.
* V-03: Detalle de oportunidad (/oportunidades/:id) — Ficha completa de una oferta con su descripción, requisitos, fecha de cierre y entidad organizadora. Si el visitante no ha iniciado sesión, al intentar inscribirse o contactar se le solicita autenticarse o registrarse.
* V-04: Directorio de entidades (/entidades) — Listado y buscador de asociaciones, instituciones y C.L.I.A. validados en la plataforma, con acceso a la ficha pública de cada entidad (/entidades/:id) y sus proyectos activos.
* V-05: Inicio de sesión (/login) — Formulario de acceso mediante credenciales para usuarios registrados (Joven, Entidad o Moderador).
* V-06: Registro (/registro) — Formulario para crear una nueva cuenta seleccionando el tipo de perfil (Joven o Entidad; el registro de entidades queda pendiente de aprobación por un moderador).

🔐 Vistas privadas (Usuario autenticado: Joven y Entidad)

Accesibles únicamente tras iniciar sesión, mostrando las opciones correspondientes al rol del usuario.

* V-07: Comunidad / Publicaciones (/comunidad) — Muro comunitario donde los jóvenes pueden crear publicaciones, editar o eliminar las propias, comentar y dar o retirar 'Me gusta' en publicaciones de otros usuarios.
* V-08: Solicitud de participación (/oportunidades/:id/inscripcion) — Formulario mediante el cual un joven se inscribe o envía su solicitud de participación en una oferta de proyecto o voluntariado.
* V-09: Mis inscripciones (/mis-inscripciones) — Panel del joven con el historial y estado de las solicitudes enviadas a los distintos proyectos y voluntariados.
* V-10: Mi perfil (/perfil) — Vista personal para consultar y editar datos de perfil, información de contacto y ajustes de cuenta (disponible para Joven y Entidad).
* V-11: Panel de entidad (/entidad/oportunidades) — Gestión de las ofertas de proyectos y voluntariados vinculados a la asociación validada, permitiendo crearlas, editarlas, actualizar su fecha de cierre o eliminarlas.
* V-12: Crear / Editar oportunidad (/entidad/oportunidades/nueva y /entidad/oportunidades/:id/editar) — Formulario para publicar una nueva oportunidad, modificar su descripción o actualizar la fecha de cierre.
* V-13: Gestión de inscritos (/entidad/oportunidades/:id/inscritos) — Listado de jóvenes inscritos en cada oferta de la entidad, con acceso a su perfil y datos de contacto.

🛡️ Vistas de gestión (Administración — Rol: Moderador)

Accesibles exclusivamente por usuarios con rol Moderador para el control global de la plataforma.

* V-14: Panel de control (/admin) — Dashboard principal de moderación con resumen del estado de la plataforma, métricas básicas y accesos directos a las tareas pendientes.
* V-15: Validación de entidades (/admin/entidades) — Listado de solicitudes de registro de nuevas entidades pendientes de revisión para aprobarlas o rechazarlas antes de que puedan publicar oportunidades.
* V-16: Gestión de usuarios (/admin/usuarios) — Listado general de cuentas registradas (jóvenes y entidades) con opción para cambiar su estado a Activa, Suspendida o Eliminada.
* V-17: Moderación de contenidos (/admin/contenidos) — Vista de supervisión global que permite revisar y eliminar cualquier publicación, comentario o proyecto de cualquier usuario o entidad.

Enlace a Figma: https: https://www.figma.com/design/cp6CtpzzEmDmyExwqxzIPc/EUSEARCH-–-Fidelidad-Media?node-id=1-2&p=f&t=zow7BAbKWYoErAxV-0

---

   
   
