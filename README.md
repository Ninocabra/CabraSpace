# FieldDepth3D for PixInsight

<p align="center"><img src="media/FieldDepth3D.gif" width="800" alt="FieldDepth3D flying through the Gaia DR3 stars of a plate-solved image of M 82, each star at its real distance"></p>

**FieldDepth3D places every star, cluster, nebula and galaxy of your plate-solved image at its real distance and lets you fly through the field in 3D, inside PixInsight.**

Video: [English](https://youtu.be/u212wN5NVGk) · [Español](https://youtu.be/gPXh-GqJ0Bs)

## Install

1. In PixInsight, open **Resources > Updates > Manage Repositories**, click **Add** and paste this address:

   ```
   https://raw.githubusercontent.com/Ninocabra/CabraSpace/main/
   ```

2. Run **Resources > Updates > Check for Updates**, install the package and restart PixInsight.
3. Open your image and run **Script > CabraSpace > FieldDepth3D**.

## Requirements

- PixInsight 1.9.6 or later.
- PixInsight's Gaia DR3 database.
- A plate-solved image (astrometric solution). If the image has none, FieldDepth3D calls ImageSolver.
- Internet connection: optional, but it improves the results. Public astronomical catalogues are queried over HTTPS with the image coordinates only; no image data is ever uploaded.
- Tested on Windows.

## Help

The full documentation, in English and Spanish, is installed with the script: click the **?** button in the script window. It covers network use, external programs, files written and third-party data; the `THIRD_PARTY.txt` file installed with each script lists the third-party data and code it uses, with their credits.

## Signed code

FieldDepth3D is code-signed by CabraSpace, a Certified PixInsight Developer.

## This repository

This address is a PixInsight update repository: PixInsight reads `updates.xri` and the package files; this page and the `media/` folder are only for people. Packages (release 20261128):

- **FieldDepth3D** 1.0.6 — `20261128-FieldDepth3D-1.0.6.zip` (sha1 `69a2e1ad9ad2a5527919e2ae7a0759963ee09f83`)

By CabraSpace — https://cabraspace.com · Copyright © 2026 Oscar Rodriguez Carballo.

## En español

**FieldDepth3D sitúa cada estrella, cúmulo, nebulosa y galaxia de tu imagen astrométricamente resuelta a su distancia real y te deja volar por el campo en 3D, dentro de PixInsight.**

Vídeo en español: [https://youtu.be/gPXh-GqJ0Bs](https://youtu.be/gPXh-GqJ0Bs)

Instalación: en PixInsight, **Resources > Updates > Manage Repositories** → **Add** → pega la dirección de arriba → **Resources > Updates > Check for Updates** → reinicia PixInsight → **Script > CabraSpace > FieldDepth3D**.

Requisitos:

- PixInsight 1.9.6 o posterior.
- La base de datos Gaia DR3 de PixInsight.
- Una imagen con solución astrométrica (si no la tiene, FieldDepth3D llama a ImageSolver).
- Internet: opcional, pero mejora el resultado (solo se envían las coordenadas de la imagen, nunca la imagen).
- Probado en Windows.

La ayuda completa, también en español, se abre con el botón **?** de la ventana del script.
