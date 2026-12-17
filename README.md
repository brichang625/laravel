# Registro y panel de usuario

Aplicación web para administrar personas e intereses. Al iniciar sesión, el panel muestra cuántas personas, intereses y cuentas de usuario hay en la base de datos.

[Portafolio de Briana Chang](https://brichang625.github.io/) · [Historial](https://github.com/brichang625/laravel/commits)

## Capturas / Demo

1. Visita [el panel](http://127.0.0.1:8000/dashboard) sin iniciar sesión. La aplicación debe pedirte que ingreses.
2. [Registra una cuenta local](http://127.0.0.1:8000/register) con datos de prueba. Anota el total de personas del panel.
3. Abre [Personas](http://127.0.0.1:8000/personas), crea un registro y regresa al panel. El contador de personas debe aumentar en uno y el de usuarios debe mantenerse igual.

Una persona es un registro gestionado desde el panel. Un usuario es una cuenta que permite iniciar sesión.

## Funcionalidad

- [x] Gestionar personas e intereses desde rutas protegidas. [Commit](https://github.com/brichang625/laravel/commit/fa74c569f6704b07a4ac3a9169cabd6fa4e12a3d)
- [x] Mostrar los totales de personas, intereses y usuarios. [Commit](https://github.com/brichang625/laravel/commit/43f1f27509d6075ef289a886d0d5a8c20f7cc083)
- [x] Redirigir al panel después de la autenticación con Fortify. [Commit](https://github.com/brichang625/laravel/commit/1e43ebf8f7830f2ec233b0ff769cc13f02da1cf6)
- [x] Personalizar las vistas de registro y del panel. [Commit](https://github.com/brichang625/laravel/commit/1bdf1d87d93d84f3088a5a55089fd50880f02db3)

## Tecnologías

PHP 8.2 o superior de la serie 8 · Laravel 12 · Fortify · Blade · SQLite · Vite

## Ejecución

Necesitas Git, Composer, Node.js con npm y PHP con el controlador PDO de SQLite. Usa una base de datos local nueva para esta prueba.

```bash
git clone https://github.com/brichang625/laravel.git
cd laravel
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
```

En `.env`, confirma que `DB_CONNECTION=sqlite`. Deja `DB_DATABASE` sin definir para usar `database/database.sqlite`. No publiques el archivo `.env`.

```bash
php artisan migrate
npm install
npm run build
php artisan serve
```

Abre [la aplicación local](http://127.0.0.1:8000) y sigue la demo. Para consultar las rutas disponibles, ejecuta `php artisan route:list` desde otra terminal.

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits al actualizar este README | 6 |
| Issues / PRs fusionados | 0 / 0 |
| Cobertura de pruebas | Sin medir |
| Última actualización | 2026-12-16 |

## Reflexión y Aprendizajes

El panel calcula cada total desde un modelo distinto. Separar las cuentas de acceso de las personas registradas permite comprobar qué dato cambió después de una operación. Blade presenta los resultados y el controlador se encarga de consultarlos.\n\nUna mejora sería automatizar dos comprobaciones: que un visitante sin sesión no pueda ver el panel y que crear una persona solo modifique el contador correspondiente.
