# Manifiesto de `.opencode/`

Agentes, skills y comandos de este proyecto, cada uno con **su** versión ([SemVer](https://semver.org/lang/es/) `X.Y.Z`).
La versión de cada pieza está en la propia pieza (línea «Versión: X.Y.Z»); esta tabla debe coincidir. Qué cambia en cada versión: [CHANGELOG.md](CHANGELOG.md).

**Versión del conjunto:** 0.4.0 · **OpenCode:** 2.x (probado con 2.2.6)

| Tipo | Nombre | Versión | Estado | Para qué |
|---|---|---|---|---|
| agente | guia | 0.5.0 | probado en 2.2.6 (simulación parcial del 2026-12-03) | Mira lo que tienes y lo que falta y te acompaña en H1 (0 a 8) y en el diseño (D1 a D12). Solo lectura |
| agente | documentador | 0.4.0 | probado en 2.2.6 (simulación parcial del 2026-12-03) | Da forma a lo que tú aportas, también en el diseño; escribe en `docs/` y `README.md` solo si lo confirmas |
| agente | auditoria | 0.1.0 | no probado | auditorIA: decide qué usos de IA merecen anotarse y los escribe en `asistenciaIA/bitacora.md` (solo ahí) |
| skill | diagnostico-de-pendientes | 0.1.0 | probado en 2.2.6 (simulación parcial del 2026-12-03) | Qué está hecho, qué falta y cuál es el siguiente paso |
| skill | diseno-informacion-y-alcance | 0.1.0 | probado en 2.2.6 (simulación parcial del 2026-12-03) | Pasos D1 a D5 del diseño |
| skill | diseno-recursos-y-calidad | 0.1.0 | probado en 2.2.6 (simulación parcial del 2026-12-03) | Pasos D6 a D12 del diseño |
| skill | entrega-con-git | 0.1.0 | no probado | Rama, Pull Request, revisión, merge y tag |
| skill | documentar-agente | 0.1.0 | no probado | Documenta las piezas que crea la persona |
| skill | crear-repositorio | 0.2.1 | probado en 2.2.6 (1 prueba, de la versión 0.1.0) | Paso 0: repositorio público, README y los tres documentos |
| skill | documento-inicio | 0.1.0 | no probado | Aclarar la idea y rellenar `00-documentoInicio.md` |
| skill | soluciones-existentes | 0.1.0 | no probado | Paso 1: problema y soluciones existentes (`01b-sota.md`) |
| skill | sector-y-empresas | 0.1.0 | no probado | Paso 2: sector, empresas y organigrama (`01-analisis.md`) |
| skill | necesidades-y-tipo | 0.1.1 | no probado | Pasos 3 y 4: necesidades, oportunidad y tipo de proyecto |
| skill | objetivos-y-requisitos | 0.1.0 | no probado | Paso 5: objetivos medibles y requisitos RF, RNF y REST con «Cómo se verifica» |
| skill | obligaciones-y-ayudas | 0.1.1 | probado en 2.2.6 (simulación, de la versión 0.1.0) | Paso 6: obligaciones con su norma y una ayuda real con su fuente |
| skill | guion-de-trabajo | 0.1.1 | probado en 2.2.6 (2 simulaciones el 2026-11-19, la 2.ª con esta versión) | Paso 7: las 7 fases con fechas, los hitos, responsables y glosario |
| skill | aporte-del-proyecto | 0.1.0 | no probado | Paso 8: hueco y diferenciación en 3-5 líneas |
| skill | comprobar-hecho-cuando | 0.3.0 | no probado | Comprueba la estructura de un paso, del 0 al 8 y de D1 a D12 (✅ / ❌ / ❓) |
| skill | auditar-fuentes | 0.1.0 | no probado | Comprueba enlace, fecha y estado de cada dato externo |
| skill | validar-estructura-semanal | 0.4.0 | probado en 2.2.6 (simulación parcial del 2026-12-03) | Valida la estructura de una semana (1 a 4) contra su especificación |
| comando | pendiente | 0.1.0 | no probado | `/pendiente`: mira tu repositorio y dice qué falta |
| comando | documentar-agente | 0.1.0 | no probado | `/documentar-agente <nombre>`: documenta tu pieza en `docs/agentes/` |
| comando | paso | 0.3.0 | no probado | `/paso <n>`: la guía te acompaña en un paso (0 a 8 o D1 a D12) |
| comando | comprobar | 0.3.0 | no probado | `/comprobar <n>`: comprueba un paso (0 a 8 o D1 a D12) |
| comando | documentar | 0.1.0 | no probado | `/documentar <apartado>`: redacta con el documentador |
| comando | validar | 0.3.0 | no probado | `/validar <semana>`: valida la estructura de la semana (`semana-01` a `semana-04`) |
| comando | auditar | 0.1.0 | no probado | `/auditar`: auditorIA anota en `asistenciaIA/bitacora.md` lo importante (`/auditar resumen`: resumen semanal) |
| comando | bitacora | 0.2.0 | no probado | `/bitacora`: alias de `/auditar` |

**Estado:** `no probado` = escrito, sin prueba registrada · `probado en 2.x` = hay prueba registrada (ver CHANGELOG). Todas se **cargan** en OpenCode 2.2.6 (`opencode debug agents` y `GET /api/skill`).
