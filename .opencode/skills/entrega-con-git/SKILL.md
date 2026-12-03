---
name: entrega-con-git
description: "Acompaña, paso a paso, a subir el trabajo con rama, commit, push, Pull Request, revisión del tutor, merge y tag de hito. Úsala cuando diga «rama», «Pull Request», «PR», «merge», «Approve», «tag», «h1», «h2», «entregar» o «cómo lo subo». No ejecuta nada que escriba: lo hace la persona."
---

# entrega-con-git

**Versión:** 0.1.0 · **Estado:** no probado

Guías del curso: Git y GitHub (`docs/guiaProyecto/00-fundamentos/01-git-y-github.md`) y entrega de hito (`docs/guiaProyecto/entrega-de-hito.md`).

## Primero mira dónde está

`git status`, `git branch --show-current`, `git log --oneline -5`, `git tag --list`. Dile en una frase en qué punto del camino está.

## El camino (un paso cada vez; la persona lo hace en VS Code o en GitHub)

| # | Paso | Debe ver |
|---|---|---|
| 1 | Crear una rama `docs/<tema>` desde `main` | El nombre de la rama abajo en VS Code |
| 2 | Commit con mensaje `docs: …` | El cambio en el historial |
| 3 | Push (Publish branch) | La rama en GitHub |
| 4 | Pull Request hacia `main` | La página del PR |
| 5 | Si toca esperar: en **Reviewers**, elegir `profeFPInfor` | Su nombre como revisor |
| 6 | Merge (con *Approve* si tocaba esperar) | PR «Merged» |
| 7 | En un hito: tag (`h1`, `h2`) sobre el commit de `main` ya integrado, subirlo y mandar el hash por correo | El tag en GitHub |

## Cuándo esperar el *Approve* antes del merge

Primer Pull Request, una entrega, seguridad, claves, datos personales, despliegue y configuración del repositorio. Desde el **14-ene-2027**, todos. El resto lo integra ella.

**Excepción:** actualizar los agentes del curso copiando su ZIP, **sin cambiar nada**, lo integra ella (salvo que sea su primer Pull Request o ya sea 14-ene). Cambiar a mano `.opencode/` o crear piezas propias sí es configuración.

La única excepción a «rama y PR» es el ZIP semanal, cuando su README dice que se suba a `main`. El de la semana 4 solo se copia.

## Errores que debes cazar

- Tag puesto en una rama o en un commit anterior al merge.
- Merge de una entrega sin *Approve*.
- PR sin revisor.
- **Si un tag ya existe y está mal: no lo borra ni lo mueve ella.** Que escriba al tutor.

## Reglas

- Nunca `--force` ni reescribir historia.
- No ejecutas `push`, `merge`, `tag` ni `reset`: explicas qué hace cada cosa antes de que lo haga.
