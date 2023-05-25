
- Style macie w public/css
- Skrypty macie w public/js
- HTML są w resources/views
- Komenda tworzenia tabel: php artisan migrate
- Komendy uzupełniające poszczególne tabele w bazie:
- php artisan db:seed --class=FaqSeeder -> FAQ
- php artisan db:seed --class=CitiesSeeder -> Miasta
- php artisan db:seed --class=HospitalsSeed -> Placówki tu wywali bład bo nie jest uzupełnione nie przejmujcie sie
- php artisan db:seed --class=AdminSeeder -> Admini