# Apuntes de Git

## Configuración
- `git config --global user.name "nombre"`: indica mi nombre.
- `git config --global user.email "correo"`: indica mi correo.

## Flujo básico
1. `git add .` prepara los cambios.
2. `git commit -m "mensaje"` guarda una versión.
3. `git push` la sube a GitHub.

## Trabajar desde dos sitios
- `git clone URL`: la primera vez.
- `git pull`: antes de empezar a trabajar.
- `git push`: al terminar.

## Deshacer cambios
- `git restore archivo`: descarta cambios sin guardar (no se recuperan).
- `git reset archivo`: deshace un `git add`.
- `git revert HEAD`: deshace el último commit creando uno nuevo.
