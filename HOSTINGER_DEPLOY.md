Hostinger deployment notes (quick)
---------------------------------
1) Create subdomain in hPanel and a MySQL database.
2) Upload project via Git (hPanel) or SFTP into folder for that subdomain.
3) Ensure your Laravel public folder is the web root (some hPanel setups require moving contents to public_html).
4) Configure .env with DB and APP_URL=subdomain.
5) Use SSH to run: composer install && php artisan migrate --seed && php artisan storage:link && npm ci && npm run build
6) Set file permissions: storage and bootstrap/cache writable.
7) Optionally install barryvdh/laravel-dompdf for PDF: composer require barryvdh/laravel-dompdf
   For CSV export use maatwebsite/excel: composer require maatwebsite/excel
