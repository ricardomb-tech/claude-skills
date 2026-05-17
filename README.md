# Claude Skills

Custom skills para [Claude Code](https://claude.ai/code) — cada carpeta es un skill instalable que le da a Claude conocimiento especializado para un dominio específico.

## Skills disponibles

| Skill | Descripción | Cuándo se activa |
|---|---|---|
| [electrical-engineer](./electrical-engineer/) | Diseño y revisión de circuitos IoT para agricultura e industria | Preguntas sobre circuitos, ESP32, baterías, RS485, sensores |

---

## ¿Cómo instalar un skill?

### Opción A — Instalar desde este repo (recomendado)

```bash
# Clona el repo
git clone https://github.com/ricardomb-tech/claude-skills.git

# Desde Claude Code, instala el skill que quieras
cd claude-skills
claude skills install ./electrical-engineer
```

### Opción B — Copiar el SKILL.md manualmente

1. Descarga la carpeta del skill (ej. `electrical-engineer/`)
2. Colócala dentro de tu proyecto en `.claude/skills/electrical-engineer/`
3. Claude Code lo detectará automáticamente al abrir el proyecto

### Opción C — Skill global (disponible en todos tus proyectos)

```bash
# Copia el skill a la carpeta global de Claude
cp -r electrical-engineer ~/.claude/skills/
```

---

## ¿Cómo usar los skills?

### Activación automática

Los skills se activan solos cuando Claude detecta que tu pregunta encaja con el dominio del skill. **No necesitas escribir ningún comando especial.**

Ejemplo — solo escribe tu pregunta normal:
> "Tengo un ESP32 conectado a un sensor de suelo resistivo de Amazon. ¿Está bien así?"

Claude leerá el skill `electrical-engineer` y responderá como un ingeniero especializado.

### Activación manual

Si quieres forzar el uso de un skill específico, menciona el nombre:

> "Usando el skill de electrical-engineer, revisa este esquemático..."

---

## Skills en detalle

### `electrical-engineer`

**Especialidad:** IoT para ambientes agrícolas e industriales — exactamente el tipo de circuito que falla en el campo aunque funcione en el escritorio.

**Se activa automáticamente con preguntas como:**

| Tipo de pregunta | Ejemplo |
|---|---|
| Revisión de circuito | "¿Este esquemático está bien?" / "¿Funcionará este diseño?" |
| Selección de componentes | "¿Qué sensor de suelo me recomiendas?" / "¿Qué transceptor RS485 uso?" |
| Presupuesto de energía | "¿Cuánto dura la batería?" / "¿Cuál es el consumo en sleep?" |
| Diseño de bus | "¿Cómo conecto 5 sensores RS485 en 100 metros?" |
| Problemas en campo | "¿Por qué se reinicia mi ESP32?" / "¿Por qué falla el ADC?" |
| PCB y protecciones | "¿Necesito protección ESD?" / "¿Qué condensadores pongo?" |

**Formato de respuesta:**

Siempre entrega la revisión estructurada así:

```
✅ Buenas prácticas encontradas
   Lo que está bien — para que no lo cambies.

⚠️  Advertencias
   Funciona en el banco, pero fallará en campo.

❌ Problemas críticos
   Para antes de soldar. Explica POR QUÉ falla, no solo que falla.

📋 Sugerencias de BOM
   Alternativas más baratas o más robustas, con números de parte.

💰 Estimado de costo
   Precios en USD, referencia AliExpress/LCSC.
```

**Ejemplo de conversación real:**

> **Tú:** Tengo un ESP32, sensor DHT22, sensor de humedad de suelo resistivo azul de Amazon. Todo alimentado desde powerbank USB 5V. El sensor de suelo va directo al GPIO34. ¿Está bien?
>
> **Claude (con skill):**
>
> **❌ Problemas críticos**
> - Sensor resistivo de suelo: se corroe en semanas dentro de tierra húmeda. Cambia a capacitivo (SEN0193, ~$2.50).
> - GPIO34 puede recibir hasta 5V del sensor si está alimentado a 5V — el ESP32 solo tolera 3.3V. Daño permanente.
>
> **⚠️ Advertencias**
> - Muchas powerbanks cortan energía cuando el ESP32 entra en deep sleep (~10µA). Usa una con modo "always-on".
> - Falta condensador de desacoplo 100nF cerca del VCC del ESP32.
>
> **✅ Buenas prácticas**
> - GPIO34 es ADC1 — correcto, ADC2 no funciona con WiFi activo.
>
> **📋 BOM**
> | Reemplazar | Por | Costo |
> |---|---|---|
> | Sensor resistivo | SEN0193 capacitivo v2 | ~$2.50 |
> | — | Cap 100nF MLCC | ~$0.05 |
>
> **💰 Total adicional para corregir: ~$3**

---

## Estructura del repo

```
claude-skills/
├── README.md
└── electrical-engineer/
    ├── SKILL.md          ← instrucciones del skill (lo que lee Claude)
    └── evals/
        └── evals.json    ← casos de prueba para validar el skill
```

---

## Agregar un nuevo skill

1. Crea la carpeta con el nombre del skill
2. Agrega el `SKILL.md` con este formato mínimo:

```markdown
---
name: nombre-del-skill
description: >
  Qué hace este skill y cuándo debe activarse.
  Sé específico con las palabras clave que lo disparan.
---

Aquí van las instrucciones para Claude...
```

3. Agrega una fila en la tabla de skills de este README
4. Haz commit y push

---

Creado con [Claude Code](https://claude.ai/code) · [@ricardomb-tech](https://github.com/ricardomb-tech)
