# Metodología CSS – Proyecto SmartBudget

## Metodología seleccionada: BEM (Block, Element, Modifier)

Para el desarrollo de la interfaz web de SmartBudget se eligió la metodología
BEM como sistema de organización de estilos CSS.

### ¿Por qué BEM?

BEM permite una estructura clara, predecible y escalable del código CSS,
facilitando el mantenimiento del proyecto a largo plazo. 

### Aplicación en el proyecto

- **Block**: representa un componente principal e independiente  
  Ejemplo: `hero`, `benefits`, `footer`

- **Elementos**: partes internas del bloque que dependen de él  
  Ejemplo: `hero__title`, `benefits__card`

- **Modificadores**: variaciones visuales o de comportamiento  
  Ejemplo: `hero__button--primary`, `cta__button--secondary`

Esta metodología permite que la interfaz pueda escalar hacia una aplicación
completa sin generar dependencias innecesarias entre componentes.

El proyecto utiliza la sintaxis moderna de Sass (@use y @forward), organizando los módulos mediante archivos índice por carpeta para mejorar la mantenibilidad