# Pruebas automatizadas de software
## Entrega Semana 5
### Integrante del equipo:
* Nelson Leonel Fonseca - n.fonsecao@uniandes.edu.co

### Funcionalidades y escenarios seleccionados

| ID| Nombre Escenario |Funcionalidad | Responsable |
| --- | --- | --- | --- |
|EP001|Verificar que la creación de tags sea exitosa| Administración de tags|Nelson Leonel Fonseca|
|EP002|Verificar que la edición de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca|
|EP003|Verificar que la eliminación de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca|

### Resumen PRO y CONTRAS de Kraken y Cypress

#### Pros kraken
- Permite manejo de multiples usuarios
- Product owners, business analysts y stakeholders pueden escribir los casos de prueba
- Diseñado para el uso del formato Gherkin
#### Contras kraken
- Baja compatibilidad con arquitecturas ARM
- La rehusaiblidad de los escenarios es menor en comparación con Cypress

#### Pros Cypress
- Framework bastante robusto, requiere poca configuración
- Permite el uso de patrón Page Object Model lo cual facilita el entendimiento de los test cases y la reusabilidad
#### Contras Cypress
- No es posible simular multiples usuarios
- Requiere conocimiento técnico para escribir y entender los casos de prueba


## Entrega Semana 6

### Escenarios seleccionados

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

## Semana 7
Separacion de equipo 8, se hicieron 30 escenarios y 3 issues
###  Descripción de los 30 escenarios generados:
|ITEM|  Escenario | Descripcion|
| ---| --- | --- | 
|1| E16AprioriCypress    |  verificar que la creacion de tags sea exitosa con datos apriori de mockaru    |
|2| E17AprioriCypress    |  verificar que la edicion de tags sea exitosa con datos apriori de mockaru     |    
|3| E18AprioriCypress    |  verificar que la creacion de tags sea exitosa con datos apriori de mockaru pero dejamos campos vacios y verificamos advertencia de obligatoriedad del campo   |    
|4| E19AprioriCypress    |  verificar que el enlace entre tags y post sea exitosa con datos apriori de mockaru      |    
|5| E20AprioriCypress    |  verificar que el enlace entre tags y post sea exitosa con datos apriori de mockaru y dejando campos vacios    | 
|6| E16Apriorikraken     |  verificar que la creacion de tags sea exitosa con datos apriori de mockaru      |  
|7| E17Apriorikraken     |  verificar que la creacion de tags sea exitosa con datos apriori de mockaru     |  
|8| E18Apriorikraken     |  verificar que la creacion de tags sea exitosa con datos apriori de mockaru pero dejamos campos vacios y verificamos advertencia de obligatoriedad del campo    |  
|9| E19Apriorikraken     |  verificar que el enlace entre tags y post sea exitosa con datos apriori de mockaru    |  
|10| E20Apriorikraken    |  verificar que el enlace entre tags y post sea exitosa con datos apriori de mockaru y dejando campos vacios     |  
|11| E16AleatorioCypress    | verificar que la creacion de tags sea exitosa con datos aleatroios de facker     |    
|12| E17AleatorioCypress    | verificar que la edicion de tags sea exitosa con datos aleatroios de facker      | 
|13| E18AleatorioCypress    | verificar que la creacion de tags sea exitosa con datos aleatorios de faker pero dejamos campos vacios y verificamos advertencia de obligatoriedad del campo      | 
|14| E19AleatorioCypress    | verificar que el enlace entre tags y post sea exitosa con datos aleatroios de facker     | 
|15| E20AleatorioCypress    | verificar que el enlace entre tags y post sea exitosa con datos aleatorios de faker y dejando campos vacios      |  
|16| E16Aleatoriokraken   | verificar que la creacion de tags sea exitosa con datos aleatroios de facker     |    
|17| E17Aleatoriokraken     | verificar que la edicion de tags sea exitosa con datos aleatroios de facker      | 
|18| E18Aleatoriokraken     | verificar que la creacion de tags sea exitosa con datos aleatorios de faker pero dejamos campos vacios y verificamos advertencia de obligatoriedad del campo      | 
|19| E19Aleatoriokraken     | verificar que el enlace entre tags y post sea exitosa con datos aleatroios de facker     | 
|20| E20Aleatoriokraken     | verificar que el enlace entre tags y post sea exitosa con datos aleatorios de faker y dejando campos vacios      |  

### Reporte de Incidencias:
https://github.com/leonelfonsec/pruebas_automatizadas/issues


https://github.com/leonelfonsec/pruebas_automatizadas/issues/3
https://github.com/leonelfonsec/pruebas_automatizadas/issues/2
https://github.com/leonelfonsec/pruebas_automatizadas/issues/1

## Entrega Semana 8

[Estrategia de pruebas](https://github.com/leonelfonsec/pruebas_automatizadas/files/15445711/estrategia-pruebas.docx)
--
[Video de la estrategia](https://drive.google.com/file/d/1OirXF0KxFttUJK0JsTyBTRLmezXVFJPx/view?usp=drive_link)
--
[Issues](https://github.com/leonelfonsec/pruebas_automatizadas/issues)
--
PRUEBAS
Identificador | Prueba | Navegador | Dispositivo | Objetivo de la   prueba
-- | -- | -- | -- | --
E01 | Crear Tag | Chrome | PC | Pobar ghost en   diferentes navegadores para PC
E02 | Editar Tag | Chrome | PC | Pobar ghost en   diferentes navegadores para PC
E03 | Eliminar Tag | Chrome | PC | Pobar ghost en   diferentes navegadores para PC
E04 | Verificar que el   enlace entre un tag y un post | Chrome | PC | Pobar ghost en   diferentes navegadores para PC
E05 | Verificacion que el   post en el site si tenga el tag | Chrome | PC | Pobar ghost en   diferentes navegadores para PC
E06 | Crear Tag | Electron | PC | Pobar ghost en   diferentes navegadores para PC
E07 | Editar Tag | Electron | PC | Pobar ghost en   diferentes navegadores para PC
E08 | Eliminar Tag | Electron | PC | Pobar ghost en   diferentes navegadores para PC
E09 | Verificar que el   enlace entre un tag y un post | Electron | PC | Pobar ghost en   diferentes navegadores para PC
E10 | Verificacion que el   post en el site si tenga el tag | Electron | PC | Pobar ghost en   diferentes navegadores para PC
E11 | Crear Tag | Edge | PC | Pobar ghost en   diferentes navegadores para PC
E12 | Editar Tag | Edge | PC | Pobar ghost en   diferentes navegadores para PC
E13 | Eliminar Tag | Edge | PC | Pobar ghost en   diferentes navegadores para PC
E14 | Verificar que el   enlace entre un tag y un post | Edge | PC | Pobar ghost en   diferentes navegadores para PC
E15 | Verificacion que el   post en el site si tenga el tag | Edge | PC | Pobar ghost en   diferentes navegadores para PC
E16 | Crear Tag | Chrome | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E17 | Editar Tag | Chrome | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E18 | Eliminar Tag | Chrome | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E19 | Verificar que el   enlace entre un tag y un post | Chrome | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E20 | Verificacion que el   post en el site si tenga el tag | Chrome | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E21 | Crear Tag | Electron | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E22 | Editar Tag | Electron | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E23 | Eliminar Tag | Electron | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E24 | Verificar que el   enlace entre un tag y un post | Electron | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E25 | Verificacion que el   post en el site si tenga el tag | Electron | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E26 | Crear Tag | Edge | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E27 | Editar Tag | Edge | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E28 | Eliminar Tag | Edge | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E29 | Verificar que el   enlace entre un tag y un post | Edge | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E30 | Verificacion que el   post en el site si tenga el tag | Edge | Smarthphone | Pobar ghost en   diferentes navegadores para smartphone
E31 | Probar accesibilidad   en el dashboard | Chrome | PC | Probar la   accesibilidad para las paginas principales
E32 | Probar accesibilidad   en los posts | Chrome | PC | Probar la   accesibilidad para las paginas principales
E33 | Probar accesibilidad   en las pages | Chrome | PC | Probar la   accesibilidad para las paginas principales
E34 | Probar accesibilidad   en los tags | Chrome | PC | Probar la   accesibilidad para las paginas principales

LOS RESULTADOS DE LAS PRUEBAS ESTAN DENTRO DE LA CARPETA EVIDENCIAS DEL REPOSITORIO
