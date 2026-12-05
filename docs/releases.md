# Publicación de APK sin artifacts de GitHub Actions

## Política

Los workflows normales de `push` y `pull_request` validan y compilan, pero no
suben el APK como artifact. Deben invocar la Factory con:

```yaml
with:
  artifact_name: nombre-app-debug-apk
  upload_artifact: false
```

Los APK entregables se publican como assets de una GitHub Release. Así no usan
la cuota de almacenamiento de artifacts de GitHub Actions y son más sencillos
de descargar desde Android.

## Requisitos de una entrega

1. Incrementar `versionName` y mantener sincronizado `app-spec.yml`.
2. No cambiar `applicationId` ni `factory-debug.keystore`.
3. Integrar mediante pull request con lint, build y pruebas exitosos.
4. Confirmar la compilación de `main`.
5. Ejecutar `publish-release-apk.yml` con un tag `vX.Y.Z` coincidente.
6. El workflow debe ejecutar:

   ```text
   gradle lintDebug assembleDebug --no-daemon --stacktrace
   aapt dump badging app-debug.apk
   unzip -t app-debug.apk
   apksigner verify --verbose --print-certs app-debug.apk
   sha256sum app-debug.apk
   ```

7. La Release debe contener `Nombre-App-X.Y.Z.apk` y
   `Nombre-App-X.Y.Z.apk.sha256`.
8. Descargar ambos archivos publicados y repetir `sha256sum -c` y `unzip -t`.

No se declara la entrega terminada sin commit final, CI de `main`, workflow de
Release, APK descargable, firma verificada, SHA-256 y enlace directo.

La clave incluida en la plantilla es una firma pública de desarrollo. Una
publicación comercial requiere una clave privada propia.
