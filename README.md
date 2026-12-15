# FieldDepth3D for PixInsight

<p align="center"><img src="media/FieldDepth3D.gif" width="800" alt="FieldDepth3D flying through the Gaia DR3 stars of a plate-solved image of M 82, each star at its real distance"></p>

**FieldDepth3D places every star, cluster, nebula and galaxy of your plate-solved image at its real distance and lets you fly through the field in 3D, inside PixInsight.**

## Install

1. In PixInsight, open **Resources > Updates > Manage Repositories**, click **Add** and paste this address:

   ```
   https://raw.githubusercontent.com/Ninocabra/CabraSpace/main/
   ```

2. Run **Resources > Updates > Check for Updates**, install the package and restart PixInsight.
3. Open your image and run **Script > CabraSpace > FieldDepth3D**.

If **CabraSpace** does not appear in the **Script** menu after restarting, open **Script > Feature Scripts…**, click **Add**, select the `src/scripts/CabraSpace` folder of your PixInsight installation (on Windows, usually `C:\Program Files\PixInsight\src\scripts\CabraSpace`) and click **Done**.

## Requirements

- PixInsight 1.9.6 build 1723 or later.
- PixInsight 1.9.6 up to build 1722: the repository offers FieldDepth3D 1.0.7.
- A plate-solved image (astrometric solution). If the image has none, FieldDepth3D calls ImageSolver.
- PixInsight's Gaia database (Gaia DR4 from version 1.0.8, PixInsight build 1723 or later; otherwise Gaia DR3): recommended, not required. Without it (since version 1.0.7), FieldDepth3D downloads the Gaia DR3 stars of the field over the Internet. Since version 1.0.9 a partially registered Gaia DR4 is used down to where its files reach, and the fainter stars come from Gaia DR3.
- Internet connection: needed without the local Gaia database; otherwise optional, but it improves the results. Public astronomical catalogues are queried over HTTPS with the image coordinates only; no image data is ever uploaded.
- Tested on Windows.

## Help

The full documentation, in English and Spanish, is installed with the script: click the **?** button in the script window. It covers network use, external programs, files written and third-party data; the `THIRD_PARTY.txt` file installed with the script lists the third-party data and code it uses, with their credits.

## Signed code

FieldDepth3D is code-signed by CabraSpace, a Certified PixInsight Developer.

## This repository

This address is a PixInsight update repository: PixInsight reads `updates.xri` and the package files; this page and the `media/` folder are only for people. Packages (release 20261215):

- **FieldDepth3D** 1.0.9 — `20261215-FieldDepth3D-1.0.9.zip` (sha1 `71b469a243205f62998699e54b8fb4981ce75468`)
- **FieldDepth3D** 1.0.7 — `20261208-FieldDepth3D-1.0.7.zip` (sha1 `2b6f8b9cfed9277d882f53b3a64fe9450268e53b`)

Copyright © 2026 Oscar Rodriguez Carballo.

## En español

**FieldDepth3D sitúa cada estrella, cúmulo, nebulosa y galaxia de tu imagen astrométricamente resuelta a su distancia real y te deja volar por el campo en 3D, dentro de PixInsight.**

Instalación: en PixInsight, **Resources > Updates > Manage Repositories** → **Add** → pega la dirección de arriba → **Resources > Updates > Check for Updates** → reinicia PixInsight → **Script > CabraSpace > FieldDepth3D**.

Si tras reiniciar no aparece **CabraSpace** en el menú **Script**: **Script > Feature Scripts…** → **Add** → elige la carpeta `src/scripts/CabraSpace` de tu instalación de PixInsight (en Windows, normalmente `C:\Program Files\PixInsight\src\scripts\CabraSpace`) → **Done**.

Requisitos:

- PixInsight 1.9.6 build 1723 o posterior.
- PixInsight 1.9.6 hasta la build 1722: el repositorio ofrece FieldDepth3D 1.0.7.
- Una imagen con solución astrométrica (si no la tiene, FieldDepth3D llama a ImageSolver).
- La base de datos Gaia de PixInsight (Gaia DR4 desde la versión 1.0.8, con la build 1723 o posterior; si no, Gaia DR3): recomendada, no obligatoria. Sin ella (desde la versión 1.0.7), FieldDepth3D descarga por Internet las estrellas Gaia DR3 del campo. Desde la versión 1.0.9 una Gaia DR4 registrada a medias se usa hasta donde llegan sus ficheros, y las más débiles salen de Gaia DR3.
- Internet: necesario sin la base Gaia local; con ella, opcional, pero mejora el resultado (solo se envían las coordenadas de la imagen, nunca la imagen).
- Probado en Windows.

La ayuda completa, también en español, se abre con el botón **?** de la ventana del script.
