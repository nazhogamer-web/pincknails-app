# Pinck Nails — Agenda PWA

Agenda privada, instalable en iPhone, desarrollada con HTML, CSS y JavaScript sin frameworks ni servicios pagados.

## Incluye
- Alta, edición y eliminación de citas/clientas.
- Agenda de día, semana y mes; cambio de período y selección de fecha.
- Detección de cruces de horario (permite guardar tras confirmación).
- Estados pendiente, confirmada, atendida y cancelada.
- Historial por clienta, búsqueda y acceso a WhatsApp con mensaje preparado.
- Ingresos de citas atendidas por día/semana/mes y resumen de servicios.
- Exportación JSON y CSV, restauración JSON.
- PWA con caché para abrir la interfaz sin conexión después de la primera carga.

## Publicar gratis (necesario para instalar como PWA)
Una PWA requiere HTTPS (o localhost). La opción más sencilla es GitHub Pages, que ofrece hosting estático gratuito:

1. Crea o inicia sesión en https://github.com/ y crea un repositorio público llamado `pinck-nails`.
2. Sube **todos** los archivos y la carpeta `icons` de este proyecto a la raíz del repositorio. No subas solamente `index.html`.
3. En el repositorio, entra a **Settings → Pages**.
4. En “Build and deployment”, selecciona “Deploy from a branch”, branch `main`, carpeta `/ (root)` y guarda.
5. Espera a que GitHub Pages publique. La dirección será similar a `https://TU-USUARIO.github.io/pinck-nails/`.
6. Abre esa dirección desde Safari en el iPhone de la manicurista.

No se necesita instalar una app desde App Store ni pagar hosting. El repositorio es público, así que **no pongas datos reales de clientas en los archivos del repositorio**. La agenda no envía la base de datos al repositorio; los datos se guardan en el navegador del iPhone.

## Instalar en iPhone
1. Abre la URL publicada con Safari (no desde el navegador interno de Instagram/WhatsApp).
2. Pulsa el botón Compartir.
3. Elige **Agregar a pantalla de inicio**.
4. Confirma el nombre Pinck Nails y pulsa Agregar.
5. Abre el ícono desde la pantalla de inicio. Usa siempre el mismo iPhone y navegador para acceder a sus datos.

## Uso rápido
- **Inicio:** resumen de citas de hoy y próxima cita; botón Agendar clienta.
- **Calendario:** cambia Mes/Semana/Día, usa ‹ y › para moverte y toca un día para ver sus citas.
- **Clientas:** busca por nombre o teléfono, entra a la ficha para revisar historial y reservar otra hora.
- **Detalle de cita:** toca una cita para editarla, cambiar estado, contactar por WhatsApp o eliminarla.
- **Ingresos:** el total considera únicamente citas marcadas como Atendida. El abono se resta del saldo pendiente.
- **Ajustes:** exporta JSON como respaldo completo o CSV para abrir las citas en una planilla. Para restaurar JSON, selecciona el archivo y confirma; reemplazará los datos actuales.

## Respaldos y privacidad
- Haz un respaldo JSON al menos una vez por semana y antes de cambiar o restaurar el teléfono. Guarda el archivo en Archivos/iCloud Drive o envíatelo a ti misma.
- El almacenamiento es local (localStorage) y **no se sincroniza entre dispositivos**. Borrar datos/ historial de Safari, eliminar almacenamiento del sitio o cambiar de iPhone puede borrar la agenda. No es un sistema de respaldo en la nube.
- El teléfono y el acceso a la app deben mantenerse protegidos con el código/Face ID del dispositivo. La app no tiene contraseña propia.
- WhatsApp se abre con un mensaje preparado; la usuaria lo revisa y lo envía manualmente.

## Archivos
- `index.html`: estructura de la aplicación.
- `style.css`: diseño adaptable y estilos.
- `app.js`: lógica, almacenamiento y funciones.
- `manifest.json`: datos de instalación PWA.
- `sw.js`: caché para funcionamiento offline de la interfaz.
- `icons/`: iconos de la aplicación.
