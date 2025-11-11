GestorCobros - Laravel 11 scaffold (Tailwind) - POS with barcode scanner (Quagga)
-------------------------------------------------------------------------------
THIS IS A SCAFFOLD / STARTER KIT. It contains migrations, example controllers,
Blade views (POS with Quagga), model stubs, and instructions to finish the setup.

What is included:
- database/migrations/*.php (comercios, productos, ventas, venta_items)
- app/Models/*.php (stubs)
- app/Http/Controllers/{ProductoController.php,VentaController.php,ComercioController.php}
- resources/views/ventas/pos.blade.php (POS view with Quagga scanner)
- resources/css/app.css (Tailwind entry)
- vite.config.js and package.json (for Tailwind build)
- routes/web.php and routes/api.php examples
- .env.example
- README instructions below (setup & deployment for Hostinger)

Quick local setup (you must have PHP, Composer, Node installed):
1. composer create-project laravel/laravel gestor-cobros
   OR place this scaffold inside the created project folder (merge files).
2. Copy scaffold files into your Laravel project (merge with existing files).
3. composer require laravel/breeze --dev
   php artisan breeze:install
   npm install
4. composer require spatie/laravel-permission
   php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"
5. Edit .env (DB credentials), then:
   php artisan migrate --seed
   npm run dev   (or npm run build for production)
   php artisan storage:link
6. Deploy to Hostinger: push repo to GitHub and use hPanel Git deploy or upload via SFTP.
   Ensure public folder is served and APP_URL set to subdomain.

Features to add after scaffold:
- Complete controller logic (validation, policies)
- Sanctum or session auth config for API
- PDF generation (we included helper notes; you can use barryvdh/laravel-dompdf)
- CSV export (Laravel collections -> ->toCsv or use maatwebsite/excel)
- Tests and CI

License: MIT (starter kit)
