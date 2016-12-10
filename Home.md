Bem-vindo à wiki!  

Yay, então pra fazer o projeto funcionar, é muito simples.  
1- Baixe o composer.  
2- Baixe o Redis.  
3- Baixe o XAMPP (que tenha o PHP 5.6).  
4- Entre na pasta do repositório, e dê "composer update" (linha de comando)  
5- Depois, copie o .env.example para .env  
6- Dentro de .env configure o banco de dados que você irá usar,e altere o CACHE DRIVER para Redis. </br>
6.1 - Mude APP_URL para http://localhost:8000 (caso você vá rodar localmente o projeto).
7- Dentro da pasta do repositório, dê "php artisan migrate". (linha de comando) (se estiver apenas sincronizando o repositório, pode usar "php artisan migrate:refresh", ele deleta o DB e cria novamente)  
8- Ainda dentro da pasta, dê "php artisan db:seed", esse comando injeta dados falsos no DB, para fins de teste.  
9- Agora dê "php artisan serve" e você está "ready to go" :octocat: . YAY! kk