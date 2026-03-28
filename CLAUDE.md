# CLAUDE.md - Agent Development Workspace

## Identidad del Proyecto
- **Proyecto:** AI Agent Developer - Automatizaciones para PYMEs
- **Objetivo:** Crear y vender agentes de automatización a pequeñas y medianas empresas
- **Stack principal:** Claude Code + Antigravity + MCP Servers

## MCP Servers Disponibles
- **filesystem** - Acceso a archivos en C:/Users/cu5to
- **fetch** - Obtener contenido web en tiempo real
- **sequential-thinking** - Razonamiento avanzado para agentes complejos
- **puppeteer** - Automatización de navegador web
- **github** - Gestión de repositorios y código
- **sqlite** - Base de datos local (C:/Users/cu5to/databases/main.db)
- **memory** - Memoria persistente entre sesiones
- **tavily** - Búsqueda web en tiempo real
- **notion** - Gestión de documentación y tareas
- **gdrive** - Google Drive, Docs, Sheets, Slides y Calendar

## Tipos de Agentes a Desarrollar
1. Agente de Reportes (módulo base - empezar aquí)
2. Agente de Seguimiento de Clientes (emails automáticos)
3. Agente de Captación de Leads (CRM automatizado)
4. Agente de Contenido (redes sociales)

## Reglas de Desarrollo
- Construir módulo por módulo, probar antes de continuar
- Documentar cada agente en Notion
- Guardar código en GitHub
- Usar SQLite para datos locales de prueba
- Usar sequential-thinking para lógica compleja

## Cliente Objetivo Actual
- **Tipo:** Consultora de servicios profesionales
- **Primer agente:** Módulo de Reportes semanales automáticos

## Estructura de Carpetas
- C:/Users/cu5to/databases/ - Bases de datos SQLite
- C:/Users/cu5to/.config/google-drive-mcp/ - Credenciales Google