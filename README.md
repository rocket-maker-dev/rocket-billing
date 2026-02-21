# 🚀 Rocket Billing

**FacturaScripts + AI Layer** — Sistema de facturación inteligente de Rocket.

## Stack Técnico

| Componente | Tecnología |
|---|---|
| Core facturación | [FacturaScripts](https://github.com/NeoRazorX/facturascripts) (PHP 8.3) |
| Base de datos | MySQL/MariaDB |
| Hosting | Hostinger VPS (45.87.81.126) |
| URL | https://billing.rocketmaker.app (pendiente subdominio) |
| Capa IA | Widget JS + API Python/Node (futuro) |

## Estructura de Directorios

```
/home/u297969817/domains/rocketmaker.app/public_html/billing/
├── Core/              # Core de FacturaScripts (no tocar)
├── Dinamic/           # Código dinámico generado
├── MyFiles/           # Archivos subidos, backups
├── Plugins/           # Plugins custom (aquí va la capa IA)
│   └── RocketAI/     # Plugin propio (futuro)
├── index.php          # Entry point
├── .htaccess          # Rewrite rules
└── config.php         # Configuración (se genera en instalación)
```

## Arquitectura

```
┌─────────────────────────────────────────┐
│           Frontend (FacturaScripts)       │
│  ┌─────────────┐  ┌──────────────────┐  │
│  │  Facturación │  │  Widget IA (JS)  │  │
│  │  Clientes    │  │  - Chat asistido │  │
│  │  Productos   │  │  - Auto-complete │  │
│  │  Informes    │  │  - Sugerencias   │  │
│  └─────────────┘  └────────┬─────────┘  │
│                             │             │
├─────────────────────────────┼─────────────┤
│         Plugin RocketAI     │             │
│  ┌──────────────────────────▼──────────┐ │
│  │  API Endpoints                       │ │
│  │  POST /api/ai/suggest-product       │ │
│  │  POST /api/ai/generate-invoice      │ │
│  │  POST /api/ai/analyze-client        │ │
│  │  GET  /api/ai/dashboard-insights    │ │
│  └──────────────────────────┬──────────┘ │
│                             │             │
├─────────────────────────────┼─────────────┤
│         LLM Backend         │             │
│  ┌──────────────────────────▼──────────┐ │
│  │  Claude/OpenAI API                   │ │
│  │  - Contexto: datos facturación      │ │
│  │  - RAG sobre productos/clientes     │ │
│  └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

## API Endpoints Clave (Plan)

### FacturaScripts Native
- `GET /api/3/clientes` — Listar clientes
- `GET /api/3/facturas-cliente` — Facturas de cliente
- `POST /api/3/facturas-cliente` — Crear factura
- `GET /api/3/productos` — Listar productos

### RocketAI Plugin (Futuro)
- `POST /api/ai/suggest-product` — Sugerir producto según contexto del cliente
- `POST /api/ai/generate-invoice` — Generar factura por lenguaje natural ("Hazle factura a Pepe de 3 horas de diseño")
- `POST /api/ai/analyze-client` — Análisis de cliente (frecuencia, ticket medio, predicción)
- `GET /api/ai/dashboard-insights` — Insights del dashboard (alertas, tendencias)

## Plan Widget IA

El widget será un componente JS inyectado en el dashboard de FacturaScripts que permitirá:

1. **Chat de facturación**: "Crea factura para cliente X con servicio Y"
2. **Autocompletado inteligente**: Sugerir productos/precios basado en historial
3. **Alertas proactivas**: "Cliente X lleva 60 días sin facturar"
4. **Informes por voz/texto**: "¿Cuánto facturé en enero?"

## Setup

### Requisitos
- PHP 8.x con extensiones: mbstring, curl, gd, xml, zip, intl
- MySQL 5.7+ / MariaDB 10.x
- Apache con mod_rewrite

### Instalación
1. Acceder a https://billing.rocketmaker.app
2. Seguir el wizard de instalación de FacturaScripts
3. Configurar conexión a BD: `u297969817_billing`

## Bloqueantes (Sprint 1)

- [ ] **Crear subdominio `billing.rocketmaker.app`** → Requiere hPanel (Juanca)
- [ ] **Crear base de datos `u297969817_billing`** → Requiere hPanel (Juanca)
- [ ] **Configurar PHP 8.3 para el dominio** → Requiere hPanel o .htaccess con handler

## Roadmap

- [x] Sprint 1: Infraestructura base + repo + deploy FacturaScripts
- [ ] Sprint 2: Configuración FacturaScripts + datos iniciales
- [ ] Sprint 3: Plugin RocketAI base
- [ ] Sprint 4: Widget IA frontend
- [ ] Sprint 5: Integración con Supabase/CRM
