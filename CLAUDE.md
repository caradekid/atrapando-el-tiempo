# Atrapando el tiempo × CARADEKID

Fondos de pantalla con esferas de reloj fotorrealistas para Mac (app de barra de menú y salvapantallas en Swift, en `native/`) y Windows (Lively, en `web/`). Código abierto con licencia MIT. Las releases se generan con GitHub Actions.

## Cómo trabajamos

- Eloy es diseñador: se defiende en front y design systems, no en backend ni infraestructura. Explica cada cambio en la descripción del PR en lenguaje claro: qué cambia, por qué y qué riesgo tiene.
- Nunca hagas push directo a `main`. Cada cambio va en su propia rama y su propio PR, pequeño y con un solo tema. No fusiones sin el OK explícito de Eloy.

## Específico de este repo

- **Es un repo público**: cualquier cosa que se suba es visible para todo el mundo. Nunca incluyas datos personales, claves de firma ni certificados de Apple. Si hacen falta, van como secrets de GitHub Actions.
- `make` compila la app y el salvapantallas. Solo necesita las Command Line Tools de Xcode. No añadas dependencias externas.
- El mismo `web/` alimenta la versión de Mac y la de Windows: prueba los cambios en las dos.
- La app funciona sin conexión: no añadas peticiones a internet, analítica ni seguimiento.
- El README existe en inglés y en español (`README.md`, `README.es.md`): mantenlos sincronizados.
- Las acciones de GitHub se actualizan con Dependabot (`.github/dependabot.yml`).
