# Reglas del repositorio

## Flujo de trabajo Git (obligatorio)

- `main` está protegida en GitHub (ruleset `main-protegida`): prohibido pushear directo, hacer force push o borrarla.
- Todo cambio se realiza en una rama auxiliar creada desde `main` actualizado:

  ```bash
  git switch main
  git pull --ff-only
  git switch -c <tipo>/<descripcion>
  ```

- Nomenclatura de ramas: `docs/...`, `feat/...`, `fix/...`, `chore/...`, `refactor/...`, `test/...`.
- Commits descriptivos en español, preferentemente con Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`...).
- Los PRs son pequeños y enfocados; el cuerpo explica qué cambió, por qué y cómo se verificó.
- Solo se permite squash merge en GitHub (los merge commits y rebase merge están deshabilitados a nivel repo).

## Responsabilidades al abrir un PR

El agente puede:

- Crear y actualizar la rama auxiliar, y pushearla al remoto.
- Abrir o actualizar el Pull Request hacia `main`.
- Corregir la rama si el usuario pide cambios en la revisión.

El agente NO debe (lo hace el usuario):

- Hacer merge, squash ni cerrar Pull Requests.
- Pushear a `main` ni actualizar `main` localmente después del merge.
- Borrar ramas auxiliares locales ni remotas.
- Hacer force push sobre ramas compartidas.

## Integración posterior al merge

La revisión, el squash & merge desde GitHub web y la integración local manual en `main` los realiza el usuario, incluido el borrado de la rama auxiliar local y remota.

El borrado automático de ramas al hacer merge está deshabilitado en el repo (`delete_branch_on_merge: false`).
