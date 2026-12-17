# Registro y panel de usuario

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: En desarrollo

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
|---|---:|
| [Commits totales](https://github.com/brichang625/laravel/commits/main/) | 7 |
| [Issues](https://github.com/brichang625/laravel/issues?q=is%3Aissue) / [PRs fusionados](https://github.com/brichang625/laravel/pulls?q=is%3Apr+is%3Amerged) | 0 / 1 |
| Cobertura de pruebas | Sin medir |
| Última actualización | 2026-12-17 |

Rama `main`. Incluye la integración de esta documentación.

## Reflexión y Aprendizajes

- **Habilidades desarrolladas.** Aprendí a separar la autenticación de la gestión de personas y a pasar datos del controlador a las vistas.

- **Qué funcionó bien.** Consultar cada modelo por separado permite comprobar que crear una persona solo debe cambiar su contador, sin crear una cuenta de acceso.

- **Qué se podría mejorar.** Automatizaría la prueba de acceso sin sesión y la comparación de los tres contadores antes y después de registrar una persona.

- **Conceptos clave aplicados.** Modelo, vista y controlador, rutas protegidas, consultas de agregación y sesiones.
