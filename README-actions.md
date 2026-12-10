# DownBot en GitHub Actions

Esta carpeta contiene el workflow para ejecutar DownBot en GitHub Actions.
El código `downbotcli.py` no necesita cambios: copia el workflow a tu repositorio
junto a `downbotcli.py` y `requeriments.txt`.

## 1. Copiar archivos al repositorio

```
DownBot/
├── .github/workflows/downbot.yml   ← este archivo
├── downbotcli.py
└── requeriments.txt
```

## 2. Crear los secretos

En GitHub: **Settings → Secrets and variables → Actions → New repository secret**

- `DELTACHAT_EMAIL`: correo dedicado para el bot.
- `DELTACHAT_PASSWORD`: contraseña de ese correo.

Usa una cuenta de correo exclusiva para el bot, no tu correo personal.

## 3. Primera ejecución

1. Ve a **Actions → DownBot → Run workflow**.
2. Revisa el log del paso "Inicializar cuenta". Debe terminar sin errores.
3. Revisa el paso "Ejecutar el bot". Debe quedar en ejecución.

Después de la primera ejecución se crea `.state/initialized` dentro de la caché, y las siguientes ejecuciones ya no vuelven a inicializar la cuenta.

## 4. Cómo funciona

- Un `cron` lanza el workflow cada 6 horas.
- Cada ejecución mantiene el bot activo 330 minutos (~5,5 h). Después cierra el bot de forma limpia y guarda el estado de la cuenta en la caché.
- La siguiente ejecución restaura esa caché y continúa con la misma cuenta.
- Entre ejecuciones hay un hueco de unos 30 minutos. Los mensajes enviados en ese tiempo quedan en el servidor de correo y el bot los procesa al volver a arrancar.
- `concurrency` evita que dos ejecuciones usen la cuenta al mismo tiempo.

## 5. Limitaciones

- **Minutos de Actions:** un bot activo consume ~330 min por ejecución, unas 22 h al día en total. En repositorios privados, eso supera rápido la cuota gratuita mensual. Un VPS pequeño suele ser más barato y estable.
- **Abuso:** cualquiera que pueda escribirle al bot puede hacer que descargue archivos de hasta 300 MB y consuma tus minutos. Conviene que el repositorio sea privado y que el bot no esté publicado.
- **Caché:** GitHub puede eliminar cachés con más de 7 días sin uso o si se supera el límite de 10 GB. Si pasa, el bot se reinicia con una cuenta nueva y vuelve a ejecutar `init`.
- **QR:** no imprimas el QR en los logs del workflow, porque los logs pueden verse. Si necesitas el QR, genéralo en tu equipo con los datos de la cuenta.

## 6. Puntos que hay que verificar

El workflow asume dos cosas que no pude comprobar:

1. Que `deltabot-cli` respeta las variables `XDG_CONFIG_HOME`, `XDG_DATA_HOME` y `XDG_CACHE_HOME` para guardar la cuenta. Si no las respeta, el estado no se guardará y el bot pedirá reinicializar en cada ejecución. Para comprobarlo, ejecuta `python downbotcli.py --help` y revisa dónde escribe la cuenta.
2. Que `downbotcli.py init <correo> <contraseña>` admite esos argumentos en ese orden, tal como indica el README del proyecto.

Si el primer intento falla en alguno de estos puntos, revisa el log del paso correspondiente.
