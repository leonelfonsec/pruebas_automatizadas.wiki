# Pruebas automatizadas de software
## Entrega Semana 5
### Integrantes del equipo:
* Andrea Villamizar - af.villamizarr1@uniandes.edu.co
* Angello Villegas - a.villegasc2@uniandes.edu.co
* Nelson Leonel Fonseca - n.fonsecao@uniandes.edu.co
* Zamir Narro - j.narro@uniandes.edu.co

### Funcionalidades y escenarios seleccionados

| ID| Nombre Escenario |Funcionalidad | Responsable |
| --- | --- | --- | --- |
|EP01|Crear un borrador y publicar un post| Administración de post| Zamir Narro |
|EP02|Crear un tag, asignarlo a un post y ver en sitio| Administración de post| Zamir Narro |
|EP03|Crear 2 post con mismo titulo y verificar que URL sean distintas| Administración de post| Zamir Narro | 
|EP04|Crear post, verificar, eliminar post y verificar que no exista| Administración de post| Zamir Narro |
|EP05|Crear post, verificar, actualizar y verificar actualización| Administración de post| Zamir Narro |
|EP06|Creación de suscriptores desde el portal administrativo| Administración de suscriptores desde el portal administrativo | Andrea Villamizar|
|EP07|Eliminar suscriptor desde el portal administrativo | Administración de suscriptores desde el portal administrativo |Andrea Villamizar|
|EP08|Filtrar suscriptores| Administración de suscriptores desde el portal administrativo |Andrea Villamizar|
|EP09|Edición de suscriptores| Administración de suscriptores desde el portal administrativo |Andrea Villamizar|
|EP010|Editar descripción de portal principal| Gestión de información de portal principal |Andrea Villamizar|
|EP011|Creación de nueva página| Administración de páginas |Angello Villegas|
|EP012|Guardar Draft| Administración de páginas |Angello Villegas|
|EP013|Eliminación de nueva página| Administración de páginas |Angello Villegas|
|EP014|Editar página| Administración de páginas |Angello Villegas|
|EP015|Publicar page| Administración de páginas |Angello Villegas|
|EP016|Verificar que la creación de tags sea exitosa| Administración de tags|Nelson Leonel Fonseca|
|EP017|Verificar que la edición de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca|
|EP018|Verificar que la eliminación de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca|

### Resumen PRO y CONTRAS de Kraken y Cypress

#### Pros kraken
- Permite manejo de multiples usuarios
- Product owners, business analysts y stakeholders pueden escribir los casos de prueba
- Diseñado para el uso del formato Gherkin
#### Cons
- Baja compatibilidad con arquitecturas ARM
- La rehusaiblidad de los escenarios es menor en comparación con Cypress

#### Pros Cypress
- Framework bastante robusto, requiere poca configuración
- Permite el uso de patrón Page Object Model lo cual facilita el entendimiento de los test cases y la reusabilidad
#### Desventajas
- No es posible simular multiples usuarios
- Requiere conocimiento técnico para escribir y entender los casos de prueba


## Entrega Semana 6

### Funcionalidades y escenarios seleccionados

| ID| Nombre Escenario |Funcionalidad | Responsable |Herramienta VRT
| --- | --- | --- | --- | --- |
|EP02|Crear un tag, asignarlo a un post y ver en sitio| Administración de post| Zamir Narro |BackstopJS|
|EP03|Crear 2 post con mismo titulo y verificar que URL sean distintas| Administración de post| Zamir Narro | BackstopJS|
|EP06|Creación de suscriptores desde el portal administrativo| Administración de suscriptores desde el portal administrativo | Andrea Villamizar|ResembleJS|
|EP07|Eliminar suscriptor desde el portal administrativo | Administración de suscriptores desde el portal administrativo |Andrea Villamizar|BackstopJS|
|EP09|Edición de suscriptores| Administración de suscriptores desde el portal administrativo |Andrea Villamizar|BackstopJS|
|EP011|Creación de nueva página| Administración de páginas |Angello Villegas|BackstopJS|
|EP013|Eliminación de nueva página| Administración de páginas |Angello Villegas|BackstopJS|
|EP016|Verificar que la creación de tags sea exitosa| Administración de tags|Nelson Leonel Fonseca| BackstopJS|
|EP017|Verificar que la edición de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca| BackstopJS|

### Resumen PRO y CONTRAS de BackstopJS y ResembleJS

#### Pros BackstopJS
- Provee una completa suite de pruebas y alta capacidad de customización
- Genera tras la ejecución un reporte interactivo detallado que resalta las diferencias
- Se puede configurar múltiples dispositivos y viewports. Es bueno para testing de responsive web design
- Puedes definir múltiples escenarios en el archivo de configuración. Estos escenarios también pueden incluir acciones
- Usa headless browser, lo cual lo hace ideal para integrar con herramientas de CI

#### Desventajas BackstopJS
- La configuración inicial requiere más trabajo
- Está optimizado para Chrome. Su soporte para otros browsers es limitado

#### Pros ResembleJS
- Es flexible ya que trabaja tanto en el browser como en Node, por ello puede ser usado en amplio rango de aplicaciones
- No es un testing framework y se puede integrar en otras herramientas de testing
- Su API es sencilla y fácil de usar
- No requiere mayor configuración inicial
- Se puede configurar su nivel de tolerancia para las comparaciones

#### Desventajas ResembleJS
- Se limita a comparación de imágenes
- Su configuración es manual porque es solo una librería

#### Decisiones sobre la implementación
Aquí se pueden encontrar explicaciones sobre las diferentes decisiones tomadas durante el proceso de automatización 
[Link al video](https://drive.google.com/file/d/1Lscn8HZc_NKJn4h0A0oo2GJ5OToFIetE/view)

### Indicendias:
https://github.com/jnarro-miso/ghost-issue-tracker/issues
1. [[BUG] Defecto visual: vista previa no es visible durante la edición de la página](https://github.com/jnarro-miso/ghost-issue-tracker/issues/21)
2. [[BUG] Defecto visual: No se evidencia la funcionalidad "filtrar miembros" ](https://github.com/jnarro-miso/ghost-issue-tracker/issues/22)
3. [[BUG] Defecto visual: lista de páginas no tiene botón de edición](https://github.com/jnarro-miso/ghost-issue-tracker/issues/23)
4. [[BUG] Defecto visual: No se confirma la eliminación de un usuario. ](https://github.com/jnarro-miso/ghost-issue-tracker/issues/24)
5. [[BUG] Defecto visual: en la vista de páginas el filtro de tipo de acceso fue removido](https://github.com/jnarro-miso/ghost-issue-tracker/issues/25)
