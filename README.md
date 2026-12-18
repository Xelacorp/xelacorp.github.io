# Web de XELA Corp

Web de Strike The Stars publicada con GitLab Pages en **https://xela-corp.gitlab.io**.

| Página | Dirección | Dónde se usa |
|---|---|---|
| Inicio | https://xela-corp.gitlab.io | Play Console → Ficha de la tienda → Sitio web |
| Política de privacidad | https://xela-corp.gitlab.io/privacidad.html | Play Console → Contenido de la app → Política de privacidad; panel de Unity |
| Borrar cuenta | https://xela-corp.gitlab.io/borrar-cuenta.html | Play Console → Seguridad de los datos → Borrado de cuenta |
| Condiciones de uso | https://xela-corp.gitlab.io/condiciones.html | Panel de Unity (Terms) |
| app-ads.txt | https://xela-corp.gitlab.io/app-ads.txt | AdMob lo busca solo en la web de la ficha de la tienda |

## Tyranny Idle: Lost Hope

| Página | Español | Inglés |
|---|---|---|
| Inicio y ayuda | https://xela-corp.gitlab.io/tyranny-idle/index.html | https://xela-corp.gitlab.io/en/tyranny-idle/index.html |
| Política de privacidad | https://xela-corp.gitlab.io/tyranny-idle/privacidad.html | https://xela-corp.gitlab.io/en/tyranny-idle/privacy.html |
| Condiciones de uso | https://xela-corp.gitlab.io/tyranny-idle/condiciones.html | https://xela-corp.gitlab.io/en/tyranny-idle/terms.html |

Se usan en App Store Connect (soporte, marketing y privacidad). `public/tyranny-idle/img/portada.jpg` es provisional.

## Publicar
1. En GitLab, dentro del grupo `xela-corp`, crear un proyecto **en blanco** llamado exactamente `xela-corp.gitlab.io`, público, sin README.
2. Subir esta carpeta a ese proyecto (rama `main`).
3. GitLab ejecuta `.gitlab-ci.yml` y publica `public/` en unos minutos (Build → Pipelines).
4. En el proyecto → Deploy → Pages: comprobar que la web es visible para todos.

Para cambiar algo: editar el HTML de `public/`, commit y push.
