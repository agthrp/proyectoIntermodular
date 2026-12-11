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


---

   
