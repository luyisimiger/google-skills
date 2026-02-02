# Resources and Access in the Cloud

## [Google Cloud resource hierarchy](https://youtu.be/zdxQZh2iOFE)
> Organization node -> Folder -> Projects -> Resources

### Overview
Google Cloud organiza sus recursos en una jerarquía de cuatro niveles: **resources**, **projects**, **folders** y **organization node**. Esta estructura define cómo se agrupan los recursos y cómo se aplican las políticas.

### Resources
- Incluyen virtual machines, Cloud Storage buckets, BigQuery tables y otros componentes.
- Cada resource pertenece a **un único project**.

### Projects
- Base para habilitar y usar servicios de Google Cloud (APIs, billing, colaboradores).
- Cada project es una entidad independiente dentro del organization node.
- Atributos de identificación:
  - **project ID**: único, global e inmutable.
  - **project name**: definido por el usuario, no único y editable.
  - **project number**: generado por Google, de uso principalmente interno.
- **Resource Manager** permite administrar projects de forma programática (crear, listar, actualizar, borrar y recuperar).

### Folders
- Permiten agrupar projects y otros folders dentro de una organización.
- Facilitan la aplicación de políticas con la granularidad deseada.
- Las políticas y permisos se **heredan** a los recursos contenidos.
- Ayudan a delegar derechos administrativos y evitar la duplicación de políticas.

### Organization node
- Es el nivel superior de la jerarquía.
- Contiene todos los folders, projects y resources de la organización.
- Permite asignar roles especiales como organization policy administrator y project creator.
- Su creación depende de si la empresa usa Google Workspace o Cloud Identity.

### Policy management
- Las políticas pueden definirse en los niveles de project, folder y organization node.
- Algunos servicios permiten políticas a nivel de resource.
- La herencia de políticas simplifica la administración y el control de accesos.

## [Identity and Access Management (IAM)](https://youtu.be/Di1T4RyO9yg)

### Overview
- IAM se utiliza para controlar quién tiene acceso a qué recursos dentro de una organización en Google Cloud.
- Permite definir políticas que especifican **quién** puede **hacer qué** y **sobre qué recursos**.

### Principals
- El “who” de una política IAM se denomina **principal**.
- Un principal puede ser:
  - Google account
  - Google group
  - Service account
  - Cloud Identity domain
- Cada principal tiene un identificador único, normalmente una dirección de correo electrónico.

### Roles y permissions
- El “can do what” se define mediante un **role**.
- Un role es un conjunto de **permissions**.
- Al asignar un role a un principal, se conceden todas las permissions incluidas en ese role.
- Las políticas se aplican al recurso seleccionado y se **heredan** a todos los niveles inferiores de la jerarquía.

### Allow y deny policies
- Se pueden definir **deny policies** que bloquean permissions específicas, independientemente de los roles asignados.
- IAM evalúa primero las deny policies y luego las allow policies.
- Tanto las deny policies como las allow policies se heredan en la jerarquía de recursos.

### Tipos de roles en IAM
Existen tres tipos de roles:
- **Basic roles**
- **Predefined roles**
- **Custom roles**

### Basic roles
- Son roles de alcance amplio y afectan a todos los recursos de un project.
- Incluyen:
  - owner
  - editor
  - viewer
  - billing administrator
- Características:
  - viewer: acceso de solo lectura.
  - editor: acceso y modificación de recursos.
  - owner: control total de recursos, roles y billing.
  - billing administrator: control de billing sin modificar recursos.
- No son recomendables para proyectos con datos sensibles.

### Predefined roles
- Roles definidos por servicios específicos de Google Cloud.
- Permiten asignar permissions más detalladas y acordes a funciones concretas.
- Ejemplo: Compute Engine ofrece roles como **instanceAdmin**.
- Pueden aplicarse a nivel de project, folder u organization.

### Custom roles
- Permiten definir permissions exactas siguiendo el modelo de **least-privilege**.
- Útiles cuando los predefined roles no cubren necesidades específicas.
- Ejemplo: un role como “instanceOperator” para iniciar y detener virtual machines sin reconfigurarlas.
- Consideraciones:
  - Requieren gestión de permissions por parte de la organización.
  - Solo se pueden aplicar a nivel de project u organization.
  - No pueden aplicarse a nivel de folder.
