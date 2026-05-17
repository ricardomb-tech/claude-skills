# Claude Skills

Custom skills for [Claude Code](https://claude.ai/code) — each folder es un skill que puedes instalar en Claude Code para potenciar flujos de trabajo específicos.

## Skills disponibles

| Skill | Descripción |
|---|---|
| [electrical-engineer](./electrical-engineer/) | Diseño y revisión de circuitos IoT para aplicaciones agrícolas e industriales |

## ¿Cómo instalar un skill?

1. Clona este repo o descarga la carpeta del skill que quieras
2. En Claude Code, instala el skill apuntando a la carpeta:
   ```
   /install-skill ./electrical-engineer
   ```
3. El skill aparecerá disponible automáticamente en tus conversaciones

## ¿Cómo usar el skill `electrical-engineer`?

Se activa automáticamente cuando preguntas sobre:
- Diseño de circuitos, revisión de schematics, PCBs
- ESP32, Arduino, STM32, sensores IoT
- Presupuesto de energía, vida de batería
- RS485, I2C, SPI para ambientes industriales/agrícolas
- Selección de componentes, protección ESD

**Ejemplo de uso:**
> "Tengo un ESP32 con un sensor de humedad de suelo y una batería LiPo de 3000mAh. ¿Cuánto tiempo dura la batería?"

El skill responderá con un análisis estructurado:
- ✅ Buenas prácticas encontradas
- ⚠️ Advertencias
- ❌ Problemas críticos
- 📋 Sugerencias de BOM
- 💰 Estimado de costo (precios AliExpress)

## Estructura del repo

```
claude-skills/
├── README.md
└── electrical-engineer/
    ├── SKILL.md          ← instrucciones del skill
    └── evals/
        └── evals.json    ← casos de prueba
```

## Contribuir

Para agregar un nuevo skill:
1. Crea una carpeta con el nombre del skill
2. Dentro, crea un `SKILL.md` con el formato estándar (ver ejemplo en `electrical-engineer/`)
3. Agrega una fila en la tabla de arriba
4. Haz un PR

---

Creado con [Claude Code](https://claude.ai/code) · [@ricardomb-tech](https://github.com/ricardomb-tech)
