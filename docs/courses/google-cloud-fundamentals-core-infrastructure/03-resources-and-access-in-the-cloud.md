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
