## Instalando Breeze

composer require laravel/breeze --dev

php artisan breeze:install


## Criando o Sistema de Multi-Autenticação

* Criar o arquivo 'admin.php' na pasta 'routes'

* Copiar todas as rotas de 'auth.php' para 'admin.php'

* Na rota de 'middleware('gest')', inserir o prefixo ('admin')

Route::middleware('guest')
->prefix('admin')
->as('admin.')
->group(function () {...});

* Registar essas rotas. Na pasta 'bootstrap/app.php', incluir o 'admin' , no método '->withRouting'

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: [
             __DIR__.'/../routes/web.php',
             __DIR__.'/../routes/admin.php'
        ],
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )

* Na pasta 'app/Http/Controllers', criar uma nova pasta 'Admin' e copiar o conteúdo da pasta 'Auth' para dentro dela

* Modificar o namespace de todos os controllers e adicionar 'Admin' ao path. Ex:
namespace App\Http\Controllers\Admin\Auth;

* Corrigir o path na rota 'admin.php'.Ex:
use App\Http\Controllers\Admin\Auth\AuthenticatedSessionController;

* Fazer o mesmo processo para as views, criando uma pasta 'admin' dentro de 'resources/views' e copiar a pasta 'auth' para dentro da pasta 'admin'

* Na pasta 'app/Http/Controllers/Admin/Auth', modificar 'AuthenticatedSessionController.php', no método 'create' redirecionar para o login de admin:

public function create(): View
{
    return view('admin.auth.login');
}

* Para verificar se tudo ocorreu direito, acessar o arquivo 'resources/views/admin/auth/login.blade.php' e inserir um <h1>Admin Login</h1> antes do form Post

