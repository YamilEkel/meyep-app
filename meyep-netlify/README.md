# MEYEP · Planeamiento Anticipativo

App web para desarrollar el Método MEYEP completo, asistida por IA.

## Estructura

```
meyep-netlify/
├── index.html                  ← App principal
├── netlify.toml                ← Configuración Netlify
├── netlify/
│   └── functions/
│       └── claude.js           ← Proxy seguro a la API de Anthropic
└── README.md
```

## Deploy en Netlify (3 pasos)

### 1. Subir a GitHub
- Creá un repo nuevo en github.com
- Subí esta carpeta completa

### 2. Conectar a Netlify
- Entrá a app.netlify.com
- "Add new site" → "Import an existing project"
- Seleccioná tu repo de GitHub
- Build command: (dejar vacío)
- Publish directory: `.`
- Click "Deploy site"

### 3. Agregar la API Key
- En Netlify: Site configuration → Environment variables
- Click "Add a variable"
- Key: `ANTHROPIC_API_KEY`
- Value: tu API key de Anthropic (conseguila en console.anthropic.com/settings/keys)
- Click "Save"
- Ir a "Deploys" → "Trigger deploy" → "Deploy site"

¡Listo! La app queda en tu-sitio.netlify.app
