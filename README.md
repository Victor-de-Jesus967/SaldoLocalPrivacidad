# Sitio oficial de Saldo Local

Sitio estático de presentación, privacidad y soporte para la aplicación Android
**Saldo Local**. No utiliza JavaScript, cookies, analítica, fuentes web ni servicios
externos.

## Estructura

```text
.
├── index.html
├── icon.png
├── CNAME
├── .nojekyll
├── privacidad/
│   └── index.html
├── soporte/
│   └── index.html
└── eliminar-datos/
    └── index.html
```

## URLs finales

- Sitio: <https://saldolocal.victordejesus.dev/>
- Política de Privacidad: <https://saldolocal.victordejesus.dev/privacidad/>
- Soporte: <https://saldolocal.victordejesus.dev/soporte/>
- Eliminación de datos: <https://saldolocal.victordejesus.dev/eliminar-datos/>

## Publicar con GitHub Pages

1. En el repositorio `Victor-de-Jesus967/SaldoLocalPrivacidad`, abre
   **Settings > Pages**.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona la rama `main`, la carpeta `/ (root)` y guarda.
4. En **Custom domain**, confirma `saldolocal.victordejesus.dev`.
5. En Cloudflare DNS, crea un registro `CNAME` para `saldolocal` que apunte a
   `Victor-de-Jesus967.github.io`. Mientras GitHub verifica el dominio, utiliza
   **DNS only**; activa el proxy solo después de comprobar que HTTPS funciona.
6. Cuando GitHub emita el certificado, activa **Enforce HTTPS**.
7. Abre las cuatro URLs en una ventana privada y confirma que carguen sin pedir
   inicio de sesión.

El archivo `CNAME` mantiene el dominio personalizado y `.nojekyll` hace que
GitHub Pages publique los archivos estáticos sin procesamiento de Jekyll.
