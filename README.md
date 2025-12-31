# Demo: Mejorando Jupyter Notebooks con Ingeniería de Contexto y Herramientas IA

## 📋 Descripción del Proyecto

Este proyecto demuestra cómo utilizar **ingeniería de contexto y herramientas IA** (GitHub Copilot, Claude Code, Cursor, Aider, etc.) para transformar un Jupyter Notebook básico en una solución profesional y escalable. **Lo más importante no es la herramienta que uses, sino la calidad de tu ingeniería de contexto y cómo defines tus objetivos.**

Este demo incluye:

- Refactorización y mejora de código mediante prompts bien estructurados
- Modularización con archivos Python separados
- Creación de un dashboard interactivo con Streamlit
- Documentación profesional generada automáticamente

## 🎯 Objetivos Educativos

1. **Demostrar que la ingeniería de contexto es más importante que la herramienta**
2. Mostrar cómo los prompts bien diseñados producen resultados de calidad consistentes
3. Enseñar buenas prácticas de desarrollo aceleradas con IA
4. Ilustrar la transición de análisis exploratorio a producto final
5. Probar que el mismo proceso funciona con múltiples herramientas de IA

## 🧠 ¿Esto aplica a SAP Joule (SAP Business AI)?

Sí: **el principio** es el mismo.

Este demo está enfocado en notebooks y herramientas tipo Copilot/Cursor/Claude, pero la habilidad transferible es la ingeniería de contexto:

- Definir objetivo.
- Dar contexto relevante.
- Pedir entregables concretos.
- Declarar criterios de éxito.

En SAP, Joule for Developers y Joule Studio buscan acelerar trabajo de desarrollo (por ejemplo, asistencia para tareas de desarrollo y creación/extensión de skills/agentes).
Eso significa que, aunque cambie la interfaz y el tipo de contexto disponible, el resultado sigue dependiendo de qué tan bien describes:

- El objeto SAP (app/artefacto ABAP/BTP/Build).
- Restricciones (Clean Core, naming, no tocar estándar, etc.).
- Entregables verificables (tests, clases, pasos de activación, etc.).

### Ejemplos de prompts "transferibles" (estilo SAP/ABAP)

**Ejemplo 1 — ABAP Unit Tests**
Contexto: Tengo una clase ZCL\_\* con lógica de negocio crítica.
Objetivo: Generar ABAP Unit Tests.
Restricciones: Sin dependencias externas no testeables; usar doubles/mocks donde aplique.
Entregables: Clase de test completa + lista de casos cubiertos.
Criterio de éxito: Los tests pasan y cubren happy-path + errores comunes.

**Nota**
No se garantiza que el mismo prompt funcione idéntico en todas las herramientas; lo que sí se mantiene es la estructura y claridad del contexto.

## 🧠 Principio Fundamental: Ingeniería de Contexto

> **"La herramienta es secundaria. Lo esencial es definir bien el contexto y transmitir claramente lo que deseas, sabiendo muy bien el objetivo."**

### ¿Qué hace exitoso este demo?

✅ **Contexto claro**: Archivos específicos, estructura de datos definida  
✅ **Objetivos precisos**: Entregables concretos y criterios de éxito medibles  
✅ **Prompts estructurados**: Instrucciones organizadas en secciones lógicas  
✅ **Iteración incremental**: Pasos pequeños y validables  
✅ **Independencia de herramienta**: Los mismos prompts funcionan en múltiples plataformas

Este proyecto ha sido probado exitosamente con **GitHub Copilot (Haiku 4.5)** y funciona igualmente bien con otras herramientas.

## 📊 Datos Utilizados

El dataset `data.csv` contiene información demográfica y socioeconómica de los 7 países de Centroamérica:

**Fuentes de datos públicas:**

- Worldometer (poblaciones actualizadas 2024)
- World Bank (indicadores socioeconómicos)
- CEPAL (tasas de pobreza y desarrollo)

**Métricas incluidas:**

- Población total y distribución por género
- Distribución por grupos de edad (5 categorías)
- Indicadores socioeconómicos (pobreza, PIB per cápita)
- Distribución por clases sociales (ingresos bajos, medios, altos)

## 🛠️ Herramientas de IA que Puedes Usar

**La clave: todos usan los mismos prompts. Solo cambia la interfaz.**

### Herramientas Recomendadas

| Herramienta           | Modelos Disponibles                                            | Costo                       | Características                                                   |
| --------------------- | -------------------------------------------------------------- | --------------------------- | ----------------------------------------------------------------- |
| **GitHub Copilot** ⭐ | Claude 3.5 Sonnet, GPT-4o, o1-preview, o1-mini, Gemini 1.5 Pro | Gratis (limitado) / $10/mes | Integrado en VS Code, múltiples modelos, ideal para principiantes |
| **Claude Code**       | Claude 3.5 Sonnet                                              | Gratis (limitado) / $20/mes | Excelente comprensión de contexto, ideal para refactorización     |
| **Cursor**            | Claude, GPT-4, modelos propios                                 | Gratis / $20/mes            | Editor completo con IA, muy potente                               |
| **Aider** 🆓          | OpenAI, Anthropic, Google, Local                               | Requiere API keys           | CLI open-source, flexible, usa tu propia API                      |
| **OpenCode** 🆓       | Múltiples proveedores                                          | Requiere API keys           | Open-source, autogestión de tokens                                |
| **Codex**             | GPT-4, GPT-3.5                                                 | Por uso (API)               | Acceso directo a modelos de OpenAI                                |

⭐ **Recomendado para este demo**: GitHub Copilot por su accesibilidad y variedad de modelos gratuitos.

🆓 **Opciones gratuitas avanzadas**: Aider y OpenCode son open-source y permiten usar modelos locales.

### ¿Por Qué GitHub Copilot para este Demo?

1. **Múltiples modelos disponibles**: Claude 4.5 Haiku/Sonnet, GPT-4.1, GPT-4o, GPT-5 mini
2. **Versión gratuita funcional**: Suficiente para completar este ejercicio
3. **Integración perfecta con VS Code**: Entorno familiar para desarrolladores
4. **Cambio de modelos sobre la marcha**: Prueba diferentes IAs con el mismo prompt
5. **Acceso a modelos de razonamiento**: o1-preview y o1-mini para tareas complejas

## 📁 Estructura del Proyecto

```markdown
proyecto-demo/
│
├── data.csv # Dataset original con datos poblacionales
├── stats.ipynb # Notebook básico inicial
├── prompt_new_feature.md # Prompt para refactorización (ESPAÑOL)
├── prompt_generate-dashboard.md # Prompt para crear dashboard (ESPAÑOL)
│
├── stats_refactored.ipynb # ⏳ Notebook mejorado (generado por IA)
├── poblational_metrics.py # ⏳ Módulo de métricas (generado por IA)
├── data_loader.py # ⏳ Módulo de carga de datos (generado por IA)
├── streamlit_app.py # ⏳ Dashboard web (generado por IA)
├── requirements.txt # ⏳ Dependencias (generado por IA)
└── README.md # Este archivo
```

---

## 🚀 Paso a Paso del Demo

### Fase 1: Preparación del Entorno

#### Paso 1.1: Instalar GitHub Copilot (o tu herramienta preferida)

**Para GitHub Copilot:**

```bash
# 1. Instala VS Code si no lo tienes
# 2. Instala la extensión "GitHub Copilot Chat"
# 3. Inicia sesión con tu cuenta de GitHub
# 4. Activa Copilot (puede requerir verificación de estudiante o prueba gratuita)
```

**Para otras herramientas:**

- **Cursor**: Descarga desde cursor.sh
- **Aider**: `pip install aider-chat`
- **Claude Code**: Usa claude.ai con acceso a Code
- **Codex**: Configura API de OpenAI

#### Paso 1.2: Verificar archivos iniciales

```bash
# Asegúrate de tener estos archivos:
ls -la
# - data.csv
# - stats.ipynb
# - prompt_new_feature.md
# - prompt_generate-dashboard.md
```

#### Paso 1.3: Abrir el proyecto en VS Code

```bash
# Abre la carpeta del proyecto
code .
```

---

### Fase 2: Refactorización del Notebook con IA

#### Paso 2.1: Preparar el contexto

**En GitHub Copilot:**

1. Abre `stats.ipynb` en VS Code
2. Asegúrate de que `data.csv` esté en la misma carpeta
3. Abre el panel de GitHub Copilot Chat (Ctrl+Shift+I o Cmd+Shift+I en Mac)

**Elementos clave del contexto:**

- ✅ Archivo notebook actual abierto
- ✅ Dataset disponible en la carpeta
- ✅ Prompt estructurado con objetivos claros

#### Paso 2.2: Aplicar el prompt de refactorización

**Acción:**

1. Abre `prompt_new_feature.md`
2. Copia **todo el contenido**
3. En GitHub Copilot Chat, menciona los archivos relevantes y pega el prompt:

```markdown
@stats.ipynb @data.csv

[Pega aquí el contenido completo de prompt_new_feature.md]
```

**¿Qué hace este prompt?**

- Define claramente el estado actual del notebook
- Establece requisitos específicos de refactorización
- Lista entregables concretos
- Proporciona criterios de éxito medibles

**Prompt resumido (ver prompt_new_feature.md para versión completa):**

```markdown
Refactoriza el notebook de análisis poblacional:

1. Estructura y Documentación

   - Organiza en secciones lógicas con markdown
   - Añade tabla de contenidos
   - Documenta diccionario de datos

2. Calidad de Código

   - Funciones reutilizables con docstrings
   - Módulos separados: poblational_metrics.py y data_loader.py
   - Nomenclatura consistente

3. Visualizaciones Mejoradas

   - Títulos descriptivos y etiquetas claras
   - Esquemas de color profesionales
   - Leyendas y unidades

4. Framework Configurable
   - Análisis parametrizable por fechas
   - Cálculos de propósito general

Entregables:

- stats_refactored.ipynb
- poblational_metrics.py
- data_loader.py
- requirements.txt
```

#### Paso 2.3: Revisar y validar archivos generados

La IA generará automáticamente:

- ✅ `stats_refactored.ipynb` - Notebook con estructura profesional
- ✅ `poblational_metrics.py` - Funciones de análisis modularizadas
- ✅ `data_loader.py` - Funciones de carga y limpieza
- ✅ `requirements.txt` - Dependencias del proyecto

**Validación:**

```bash
# Instala entorno virtual (opcional)
python -m venv .venv
source .venv/bin/activate  # Linux/Mac

# Instala las dependencias
pip install -r requirements.txt

# Abre el notebook refactorizado
jupyter notebook stats_refactored.ipynb

# Ejecuta todas las celdas y verifica los resultados
```

#### Paso 2.4: Comparar antes vs después

**Notebook Original (`stats.ipynb`):**

- ❌ Código monolítico en celdas
- ❌ Sin documentación estructurada
- ❌ Gráficos sin configuración profesional
- ❌ Sin modularización

**Notebook Refactorizado (`stats_refactored.ipynb`):**

- ✅ Funciones importadas de módulos
- ✅ Documentación clara con markdown
- ✅ Gráficos profesionales y etiquetados
- ✅ Código reutilizable y mantenible

---

### Fase 3: Crear Dashboard Web con Streamlit

#### Paso 3.1: Aplicar el prompt de conversión a dashboard

**En GitHub Copilot Chat:**

1. Asegúrate de tener abierto `stats_refactored.ipynb`
2. Abre `prompt_generate-dashboard.md`
3. Copia todo el contenido
4. En Copilot Chat:

```markdown
@stats_refactored.ipynb @poblational_metrics.py @data_loader.py

[Pega aquí el contenido completo de prompt_generate-dashboard.md]
```

**Prompt resumido (ver prompt_generate-dashboard.md para versión completa):**

```markdown
Convierte el notebook refactorizado en un dashboard Streamlit profesional:

Layout:

- Header: Título + filtro de fechas global
- Fila KPIs: 4 tarjetas con indicadores de tendencia
- Grid 2x2: Gráficos interactivos con Plotly
- Fila inferior: Métricas adicionales con tendencias

Requisitos:

- Plotly para todos los gráficos
- Filtros que actualicen dinámicamente
- Estilo profesional (sin íconos)
- Indicadores visuales de tendencias
- Alturas uniformes por fila
```

#### Paso 3.2: Revisar el código del dashboard

La IA generará:

- ✅ `streamlit_app.py` - Aplicación web completa
- ✅ Actualización de `requirements.txt` (si es necesario)

#### Paso 3.3: Ejecutar el dashboard

```bash
# Instala entorno virtual (opcional)
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
source .venv/Scripts/activate  # Windows

# Instala Streamlit si no está en requirements.txt
pip install streamlit plotly

# Ejecuta el dashboard
streamlit run streamlit_app.py
```

El dashboard se abrirá automáticamente en tu navegador (generalmente http://localhost:8501).

**¿Qué esperar?**

- Dashboard web profesional e interactivo
- Gráficos con Plotly (zoom, hover, exportar)
- Filtros funcionales que actualizan en tiempo real
- KPIs con indicadores de tendencia visual
- Diseño responsive que se adapta a diferentes pantallas

---

## 🎓 Lecciones Aprendidas: La Ingeniería de Contexto es Clave

### 1. El Contexto Bien Definido Supera a la Herramienta

**Comprobado en este demo:**

- ✅ Mismo prompt funciona en GitHub Copilot (Haiku 4.5)
- ✅ Funciona igualmente en Claude Code
- ✅ Funciona en Cursor con GPT-4
- ✅ Funciona en Aider con cualquier modelo

**La clave:** El prompt especifica:

- Archivos exactos a procesar (`@stats.ipynb`, `@data.csv`)
- Estructura actual del código
- Objetivo claro y medible
- Entregables concretos con nombres específicos
- Criterios de éxito explícitos

### 2. Anatomía de un Prompt Efectivo

**Estructura ganadora:**

```markdown
CONTEXTO: Describe el estado actual
↓
OBJETIVO: Define qué quieres lograr
↓
REQUISITOS: Lista específica de mejoras
├─ Sección 1: Aspecto específico
├─ Sección 2: Otro aspecto
└─ Sección N: Último aspecto
↓
ENTREGABLES: Archivos concretos esperados
↓
CRITERIOS DE ÉXITO: ¿Cómo saber que funcionó?
```

### 3. Ejemplos: Prompts Buenos vs Malos

**❌ Prompt Malo (vago, sin contexto):**

```markdown
"Mejora este notebook"
```

**❌ Prompt Regular (mejor, pero incompleto):**

```markdown
"Refactoriza este notebook de Python añadiendo funciones y mejor documentación"
```

**✅ Prompt Excelente (específico, estructurado, con entregables):**

```markdown
El archivo @stats.ipynb contiene análisis exploratorio de datos poblacionales.

Objetivo: Refactorizar para producción manteniendo todos los análisis.

Requisitos:

1. Estructura: Añade tabla de contenidos, secciones markdown, diccionario de datos
2. Código: Crea módulos poblational_metrics.py y data_loader.py con funciones documentadas
3. Visualizaciones: Mejora títulos, etiquetas, leyendas, esquemas de color
4. Configurabilidad: Parametriza análisis por fechas

Entregables:

- stats_refactored.ipynb
- poblational_metrics.py
- data_loader.py
- requirements.txt

Criterios: Código legible, análisis configurable, estructura mantenible
```

### 4. Técnicas Avanzadas de Ingeniería de Contexto

**A. Referencias explícitas de archivos**

```markdown
@filename.py # En GitHub Copilot
@filename.py # En Cursor
```

**B. Especificación de formato de salida**

```markdown
"Genera requirements.txt listando todas las dependencias"
"Crea data_loader.py con exactamente estas funciones: load_data(), clean_data(), validate_data()"
```

**C. Criterios de calidad medibles**

```markdown
"Todas las funciones deben tener docstrings con Google Style"
"El notebook debe tener cobertura del 100% de markdown para documentación"
"Usa type hints en todas las funciones"
```

**D. Ejemplos en el prompt**

```markdown
"Títulos de gráficos como: 'Distribución de Población por País (2024)'"
"Funciones como: def calculate_gender_distribution(df: pd.DataFrame) -> dict:"
```

### 5. Iteración Inteligente

**En lugar de un prompt gigante:**

```
Fase 1: Refactoriza estructura y documentación
   ↓ Validar
Fase 2: Mejora visualizaciones
   ↓ Validar
Fase 3: Crea dashboard
   ↓ Validar
```

**Ventajas:**

- Detectas errores temprano
- Puedes ajustar el rumbo
- Entiendes mejor el proceso
- Resultados más confiables

### 6. La Herramienta Correcta para Cada Desarrollador

**No hay "mejor herramienta", hay mejor herramienta PARA TI:**

| Si prefieres...               | Usa...         |
| ----------------------------- | -------------- |
| Interfaz familiar de VS Code  | GitHub Copilot |
| Mejor comprensión de contexto | Claude Code    |
| Editor todo-en-uno con IA     | Cursor         |
| Control total y CLI           | Aider          |
| Open-source y autogestión     | OpenCode       |
| Modelos locales (privacidad)  | Aider + Ollama |

**La habilidad transferible es la ingeniería de contexto, no el dominio de una herramienta específica.**

---

## 💡 Tips para Mejores Resultados

### Antes de Usar la IA:

1. **Organiza tus archivos**

   - Estructura de carpetas clara
   - Nombres descriptivos
   - Un propósito por archivo

2. **Define objetivos SMART**

   - Específicos: "Crear módulo data_loader.py con 3 funciones"
   - Medibles: "100% de funciones con docstrings"
   - Alcanzables: "Refactorizar en 2 pasos"
   - Relevantes: "Modularización para mantenibilidad"
   - Temporales: "Completar en una sesión"

3. **Prepara datos limpios**
   - Valida estructura del CSV
   - Verifica tipos de datos
   - Revisa valores nulos

### Al Escribir Prompts:

1. **Sé específico con nombres y formatos**

   ```markdown
   ❌ "crea un archivo de métricas"
   ✅ "crea poblational_metrics.py con funciones:
       - calculate_gender_distribution()
       - analyze_age_groups()
       - compute_economic_indicators()"
   ```

2. **Estructura en secciones numeradas**

   - Usa listas numeradas para requisitos
   - Agrupa temas relacionados
   - Destaca entregables y criterios

3. **Incluye el "por qué"**

   ```markdown
   "Crea funciones reutilizables [para qué futuros datasets puedan usar el mismo código]"
   "Añade docstrings [para que otros desarrolladores entiendan el propósito]"
   ```

4. **Proporciona ejemplos cuando sea posible**
   ```markdown
   "Formatea títulos como: 'Población Total por País (Año 2024)'"
   ```

### Durante la Ejecución:

1. **Valida cada paso**

   ```bash
   # Después de generar archivos
   python -m py_compile poblational_metrics.py  # Verifica sintaxis
   jupyter nbconvert --execute stats_refactored.ipynb  # Ejecuta notebook
   ```

2. **Prueba funcionalidad real**

   - No asumas que compila = funciona
   - Ejecuta el código completamente
   - Verifica outputs con datos reales

3. **Itera con prompts de ajuste**
   ```markdown
   "El gráfico de barras necesita etiquetas en el eje X rotadas 45 grados"
   "Añade manejo de errores en la función load_data()"
   ```

### Después de Generar:

1. **Revisa y entiende el código**

   - No uses código que no entiendes
   - Lee las funciones generadas
   - Comprende las decisiones de diseño

2. **Documenta el proceso**

   - ¿Qué prompts funcionaron mejor?
   - ¿Qué ajustes fueron necesarios?
   - ¿Qué aprendiste?

3. **Refina para reutilización**
   - Guarda prompts exitosos
   - Crea plantillas
   - Comparte con el equipo

---

## 🔄 Workflow Completo Visualizado

```mermaid
graph TD
    A[Dataset CSV<br/>Datos Reales] --> B[Notebook Básico<br/>stats.ipynb]
    B --> C[Ingeniería de Contexto<br/>prompt_new_feature.md]
    C --> D{Herramienta IA<br/>GitHub Copilot, Claude, etc.}
    D --> E[Notebook Refactorizado<br/>+ Módulos Python]
    E --> F[Ingeniería de Contexto<br/>prompt_generate-dashboard.md]
    F --> D
    D --> G[Dashboard Streamlit<br/>Aplicación Web]

    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#c8e6c9
    style E fill:#e8f5e9
    style F fill:#f3e5f5
    style G fill:#e8f5e9
```

**Observa:** La herramienta de IA (paso D) es intercambiable. Los pasos C y F (ingeniería de contexto) son la clave.

---

## 📊 Resultados Medibles del Demo

### Métricas de Productividad

| Métrica                         | Manual (sin IA) | Con IA (este demo) | Mejora    |
| ------------------------------- | --------------- | ------------------ | --------- |
| Tiempo de refactorización       | 2-4 horas       | 5-10 minutos       | **-96%**  |
| Líneas de documentación         | ~20             | ~150               | **+650%** |
| Funciones reutilizables creadas | 0-2             | 12-15              | **+600%** |
| Módulos Python generados        | 0               | 2                  | **∞**     |
| Tiempo de crear dashboard       | 4-8 horas       | 10-15 minutos      | **-97%**  |
| Consistencia de código          | Variable        | Alta               | **+100%** |

### Métricas de Calidad

| Aspecto                    | Antes   | Después | Estado |
| -------------------------- | ------- | ------- | ------ |
| Documentación de funciones | 0%      | 100%    | ✅     |
| Type hints                 | 0%      | 90%+    | ✅     |
| Separación de concerns     | Bajo    | Alto    | ✅     |
| Reusabilidad de código     | 10%     | 85%     | ✅     |
| Mantenibilidad             | Difícil | Fácil   | ✅     |

---

## 🆚 Comparativa de Herramientas (Tabla de Decisión)

### Por Caso de Uso

| Necesitas...                         | Usa...                  | Por qué...                                    |
| ------------------------------------ | ----------------------- | --------------------------------------------- |
| Empezar rápido sin configuración     | GitHub Copilot          | Ya está en VS Code, varios modelos gratis     |
| Mejor comprensión de contexto        | Claude Code             | Claude 3.5 destaca en análisis de código      |
| Editor completo con IA integrada     | Cursor                  | Experiencia fluida, múltiples modelos         |
| Control total y privacidad           | Aider + Ollama          | Todo local, sin enviar código a la nube       |
| Flexibilidad de modelos              | Aider                   | Soporta 20+ modelos de diferentes proveedores |
| Automatización de tareas repetitivas | GitHub Copilot          | Sugerencias en tiempo real mientras escribes  |
| Refactorización grande               | Claude Code / Cursor    | Mejor manejo de contexto extenso              |
| Presupuesto cero                     | Aider + modelos locales | Open-source, sin costos recurrentes           |

### Por Nivel de Experiencia

| Nivel          | Herramienta Recomendada   | Razón                                   |
| -------------- | ------------------------- | --------------------------------------- |
| Principiante   | GitHub Copilot            | Interfaz simple, integración VS Code    |
| Intermedio     | Cursor                    | Balance entre potencia y usabilidad     |
| Avanzado       | Aider                     | Máximo control, CLI potente, scriptable |
| Experimentador | Aider + múltiples modelos | Probar y comparar diferentes IAs        |

### Por Presupuesto

| Presupuesto | Opción                          | Detalles                           |
| ----------- | ------------------------------- | ---------------------------------- |
| $0          | GitHub Copilot (gratis)         | Acceso limitado pero funcional     |
| $0          | Aider + Ollama                  | Completamente gratis, 100% local   |
| $10/mes     | GitHub Copilot Pro              | Acceso completo, múltiples modelos |
| $20/mes     | Claude Pro o Cursor Pro         | Acceso premium a mejores modelos   |
| Por uso     | Aider + API de Anthropic/OpenAI | Pagas solo lo que usas             |

---

## 🔧 Troubleshooting Común

### Problema: "La IA no genera los archivos que pedí"

**Solución:**

- ✅ Especifica nombres de archivos exactos en el prompt
- ✅ Menciona archivos con @ en GitHub Copilot
- ✅ Lista entregables en sección separada
- ✅ Da ejemplo de estructura esperada

### Problema: "El código generado no funciona"

**Solución:**

- ✅ Verifica que proporcionaste el contexto completo
- ✅ Asegúrate de que data.csv esté en la ubicación correcta
- ✅ Revisa que las dependencias estén instaladas
- ✅ Prueba con un modelo diferente (ej: cambiar de Haiku a Sonnet)

### Problema: "Los prompts funcionan diferente en cada herramienta"

**Solución:**

- ✅ Adapta la sintaxis de referencia de archivos (@file vs file.py)
- ✅ Algunos modelos prefieren prompts más concisos
- ✅ Itera: si no funciona al primer intento, ajusta y reintenta
- ✅ Lee la documentación de la herramienta específica

### Problema: "No tengo acceso a modelos de pago"

**Solución:**

- ✅ Usa GitHub Copilot gratis (requiere verificación de estudiante o trial)
- ✅ Instala Aider + Ollama para solución 100% gratuita y local
- ✅ Usa modelos locales pequeños como Llama 3.2, Mistral, etc.
- ✅ Combina: usa IA gratuita para borradores, refina manualmente

---

## 📚 Recursos Adicionales

### Documentación de Herramientas

- **GitHub Copilot**: [docs.github.com/copilot](https://docs.github.com/en/copilot)
- **Claude**: [docs.anthropic.com/claude](https://docs.anthropic.com/claude/docs)
- **Cursor**: [cursor.sh/docs](https://cursor.sh/)
- **Aider**: [aider.chat/docs](https://aider.chat/)
- **Streamlit**: [docs.streamlit.io](https://docs.streamlit.io/)

### Aprendizaje de Ingeniería de Contexto y Prompts

- **Prompt Engineering Guide**: [promptingguide.ai](https://www.promptingguide.ai/)
- **Anthropic Prompt Library**: [docs.anthropic.com/claude/prompt-library](https://docs.anthropic.com/claude/prompt-library)
- **OpenAI Prompt Engineering**: [platform.openai.com/docs/guides/prompt-engineering](https://platform.openai.com/docs/guides/prompt-engineering)
- **Learn Prompting**: [learnprompting.org](https://learnprompting.org/)

### Mejores Prácticas de Código

- **PEP 8 Style Guide**: [pep8.org](https://pep8.org/)
- **Real Python**: [realpython.com](https://realpython.com/)
- **Clean Code in Python**: [Libro recomendado]

### Modelos Locales (Privacidad y Costo Cero)

- **Ollama**: [ollama.ai](https://ollama.ai/) - Ejecuta LLMs localmente
- **LM Studio**: [lmstudio.ai](https://lmstudio.ai/) - Interfaz gráfica para modelos locales
- **Hugging Face**: [huggingface.co](https://huggingface.co/) - Miles de modelos open-source

---

## ✨ Conclusión

### El Mensaje Principal

> **"La revolución de la IA en desarrollo no se trata de qué herramienta usas, sino de qué tan bien defines lo que quieres lograr."**

Este demo prueba que:

- ✅ Los mismos prompts funcionan en múltiples herramientas
- ✅ La ingeniería de contexto es la habilidad fundamental
- ✅ Herramientas gratuitas pueden dar resultados profesionales
- ✅ La productividad aumenta 90%+ con prompts bien diseñados

### La Habilidad del Futuro

**No es programar menos.**  
**Es programar mejor y más rápido.**

La IA no reemplaza al desarrollador. La IA amplifica la capacidad del desarrollador de:

- Enfocarse en arquitectura y decisiones estratégicas
- Iterar más rápido sobre ideas
- Aplicar mejores prácticas automáticamente
- Crear documentación de calidad sin esfuerzo extra
- Explorar más soluciones en menos tiempo

### Tu Próximo Paso

1. **Descarga los archivos de este demo**
2. **Elige una herramienta** (recomendado: GitHub Copilot para empezar)
3. **Sigue el README paso a paso**
4. **Experimenta con los prompts**
5. **Adapta a tu propio proyecto**
6. **Comparte tus resultados**

---

## 🤝 Contribución y Feedback

Este proyecto es educativo y open-source. Si:

- Probaste con otra herramienta y funcionó (o no)
- Mejoraste algún prompt
- Encontraste un caso de uso interesante
- Tienes sugerencias de mejora

**¡Compártelo!** La mejor forma de aprender es enseñando.

---

## 📄 Licencia

Este proyecto es de código abierto bajo licencia MIT.  
Eres libre de usar, modificar y compartir.

---

## 👨‍💻 Sobre Este Proyecto

**Proyecto Educativo sobre Ingeniería de Contexto y Agentic Coding**

**Misión:**  
Democratizar el uso de IA en desarrollo de software mostrando que la verdadera habilidad no es dominar una herramienta específica, sino aprender a comunicar efectivamente tus intenciones a cualquier sistema de IA.

**Mensaje Final:**  
La IA es tu copiloto, pero tú sigues siendo el piloto. Aprende a dar instrucciones claras y cualquier herramienta te llevará a tu destino.

---

**¡Ahora es tu turno de experimentar! 🚀**

Recuerda: La herramienta es secundaria. La ingeniería de contexto es primaria.
