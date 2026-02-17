## Objetivo

Diseñar e implementar un **Entorno de Desarrollo Integrado (IDE)** que funcione como interfaz gráfica para interactuar con las distintas fases de un compilador de un lenguaje de alto nivel.

El IDE debe ser **independiente del compilador**, funcionando únicamente como herramienta visual y de interacción.

---

> [!NOTE]
> Imagen de referencia, como deberia de quedar

![Ref-image](./ref.png)
## Gestión de Archivos

El IDE debe incluir un menú principal con:

- Archivo  
  - Nuevo  
  - Abrir  
  - Cerrar  
  - Guardar  
  - Guardar como  
  - Salir  

El editor debe permitir:
- Crear archivos de código fuente  
- Abrir archivos existentes  
- Guardar cambios  

---

## Proceso de Compilación

El IDE debe incluir un menú **Compilar** con acceso a:

- Análisis Léxico  
- Análisis Sintáctico  
- Análisis Semántico  
- Generación de Código Intermedio  
- Ejecución  

Además:
- Deben existir botones de acceso rápido para cada fase.
- El IDE debe ejecutar el compilador externo mediante *system call*.
- El compilador debe funcionar de forma independiente desde consola.

---

## Componentes Obligatorios de la Interfaz

El IDE debe mostrar claramente:

### 1. Editor de texto
- Edición de código fuente  
- Numeración de líneas permanente  
- Visualización de columna actual del cursor  

### 2. Resultado del Análisis Léxico
- Lista de tokens generados  

### 3. Resultado del Análisis Sintáctico
- Árbol sintáctico o salida estructurada  

### 4. Resultado del Análisis Semántico
- Validaciones  
- Verificación de tipos  

### 5. Código Intermedio
- Representación generada (ej. código de tres direcciones)  

### 6. Tabla de Símbolos

### 7. Lista de Errores
- Léxicos  
- Sintácticos  
- Semánticos  
- Con número de línea y descripción clara  

### 8. Resultado de Ejecución
- Salida del programa compilado  

---

## Arquitectura Obligatoria

- El IDE y el compilador deben ser módulos separados.
- El IDE solo invoca al compilador.
- El compilador debe ejecutarse de forma autónoma desde consola.
- La comunicación debe hacerse mediante archivos o parámetros de ejecución.

---

## Consideraciones de Diseño

El IDE debe:

- Ser intuitivo y funcional.
- Permitir visualizar múltiples paneles simultáneamente.
- Facilitar la depuración del proceso de compilación.
- Estar estructurado modularmente para futuras extensiones.

---

## Criterios de Evaluación

- Debe cumplirse el 100% de los requerimientos.
- Cada día de retraso implica una penalización del 10%.
- No se aceptan fases incompletas.
- El equipo debe presentarse completo en la revisión.
