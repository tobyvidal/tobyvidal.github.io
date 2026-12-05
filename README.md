# Web de enlaces de Claude Music

Se publica en el repositorio `<usuario>.github.io` (GitHub Pages, rama `main`, carpeta raíz).
- `.well-known/assetlinks.json`: permite que Android abra los enlaces `/cm/…` directamente en la app.
  Sustituye `HUELLA_SHA256_DE_LA_FIRMA` por la huella SHA-256 del certificado con el que se firma el APK
  (`keytool -list -v -keystore <keystore>`), en formato `AB:CD:…`.
- `cm/index.html`: lo que ve quien no tiene la app (le lleva a YouTube o a descargar Claude Music).
- `.nojekyll`: para que GitHub publique la carpeta `.well-known`.
