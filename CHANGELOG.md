# Changelog

## [2.11.5](https://github.com/khipu/cordova-khipu/compare/2.11.4...2.11.5) (2026-12-23)

The Android SDK moves to `khipu-client-android` 2.30.1, which improves how a payment is
resumed when Android kills your app's process. Nothing changes in the plugin's API or in what
your callbacks receive. Recommended for all merchants.

- From 2.30.1 the SDK is published only on Maven Central. The plugin already resolves it from
  there since 2.11.4, so there is nothing to change in your build.

### Bug Fixes

* **android:** take khipu-client-android 2.30.1 ([daa8322](https://github.com/khipu/cordova-khipu/commit/daa83223ab5cfe325094d411f5faa5307ab80e48))

## [2.11.4](https://github.com/khipu/cordova-khipu/compare/2.11.3...2.11.4) (2026-12-03)

The Android SDK moves to `khipu-client-android` 2.30.0, the first release on Maven Central.
Nothing changes in the plugin's API or in what your callbacks receive.

- **Your Android build no longer needs Khipu's own Maven repository.** Up to 2.11.3 the
  plugin added `https://dev.khipu.com/nexus/content/repositories/khenshin` to your app's
  build, because older SDK releases are only there. From this version everything resolves
  from Google's Maven repository and Maven Central. If your CI allow-lists `dev.khipu.com`
  only for this plugin, you can drop it once you are on 2.11.4.
- 2.30.0 is the same code as 2.28.7: the same classes and public API, the same manifest and
  the same R8 rules. The only difference is the version number the SDK reports.
- If your app forces an older SDK version on its own, for example through a Gradle
  `resolutionStrategy`, that version is only in Khipu's repository, and you have to declare
  that repository in your app's build yourself.

### Bug Fixes

* **android:** take 2.30.0 from Maven Central and drop the Nexus repository ([704a3d6](https://github.com/khipu/cordova-khipu/commit/704a3d6eb82f4aeee58aa8bcb264502d9e73cffa))

## [2.11.3](https://github.com/khipu/cordova-khipu/compare/2.11.2...2.11.3) (2026-10-01)

The Android SDK moves to `khipu-client-android` 2.28.7, which ships its own R8 rules. Nothing
changes in the plugin's API or in what your callbacks receive.

- **Check this if your Android release build uses R8** (`minifyEnabled true`). Until now the
  SDK did not ship the R8 rules its integration guide asks you to copy. An app that had not
  copied them built fine, but every payment ended in `ERROR` right after it started, with no
  events. From this version R8 applies them on its own. If you already copied them, they are
  now redundant but harmless.
- cordova-android does not turn R8 on by default. If you never enabled it, nothing changes
  for you.
- Your own R8 rules still have to keep Cordova's plugins, because Cordova loads them by
  reflection from `config.xml`. Without a rule such as
  `-keep public class * extends org.apache.cordova.CordovaPlugin { *; }`, R8 removes this
  plugin, and Cordova's own core plugins as well.

### Bug Fixes

* **android:** take 2.28.7, which ships its own R8 rules ([a6baa52](https://github.com/khipu/cordova-khipu/commit/a6baa525d238c3664bc817c8a9224852ede3e9cf))

## [2.11.2](https://github.com/khipu/cordova-khipu/compare/2.11.1...2.11.2) (2026-10-01)

The Android SDK moves to `khipu-client-android` 2.28.6, which reads payment QR codes with
ZXing instead of Google's ML Kit. Nothing changes in the plugin's API or in what your
callbacks receive.

- Your Android app gets smaller. ML Kit's native library (`libbarhopper_v3.so`), its models
  and its telemetry leave the build: the example app's debug APK went from 44.5 MB to 23.1 MB
  across four ABIs.
- **Check this if your app uses `ConnectivityManager`.** Your merged manifest no longer
  includes `ACCESS_NETWORK_STATE`. It never came from the plugin: ML Kit's telemetry brought
  it in. If your own native code queries `ConnectivityManager` without declaring the
  permission, it was working by accident and now throws `SecurityException`. Declare it in
  your `config.xml`, with `xmlns:android="http://schemas.android.com/apk/res/android"` on the
  root `<widget>`:

  ```xml
  <platform name="android">
      <config-file parent="/manifest" target="AndroidManifest.xml">
          <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
      </config-file>
  </platform>
  ```

  `cordova-plugin-network-information` declares the permission itself, so apps that use it
  are not affected.

### Bug Fixes

* **android:** take 2.28.6, which swaps ML Kit for ZXing ([10a2a76](https://github.com/khipu/cordova-khipu/commit/10a2a76b609309417726df6b253d981f660e9470))

## [2.11.1](https://github.com/khipu/cordova-khipu/compare/2.11.0...2.11.1) (2026-09-28)

Documentation only: nothing changes in how the plugin builds or behaves.

- The README now documents that Xcode 27 needs an iOS deployment target of 15.0: on
  `cordova-ios` 8, declare `<preference name="deployment-target" value="15.0" />`;
  `cordova-ios` 7 does not build on Xcode 27. See "Xcode 27 needs a deployment target of
  15.0" in the README.
- The requirements table lists Xcode 26 as the minimum, which App Store Connect has
  required for uploads since April 28, 2026.

## 2.11.0 (2026-09-12)

### Upgrading from 2.10.x — read this if you support Android

Five things changed in what Android hands your callbacks. All five bring it in line with iOS
and with what the README always documented, but if your code relied on the old behaviour it
needs a one-line change. The README's usage section has the same table with more detail.

| Before, on Android | Now | What to do |
| --- | --- | --- |
| The result arrived as a **JSON string** | An object, as on iOS | Delete your `JSON.parse(...)`. If you support both platforms you were probably already branching on the type — that keeps working |
| `exitUrl`, `continueUrl` and `failureReason` were **absent** when null | Present, as `null` | Nothing, unless you tested with `'continueUrl' in result` |
| A cancellation after the app was backgrounded for over three minutes arrived as the string `"Activity cancelled or failed"` | Your **error** callback, with a full result whose `result` is `'ERROR'` and `failureReason` is `'USER_CANCELED'` | Handle it like any other cancellation |
| An option of the wrong type was coerced to `false` | Discarded, so the SDK's own default applies | Send the right type. `showFooter: 'yes'` was never doing what it looked like |
| An option sent as the string `'true'` or `'false'` was parsed as a boolean | Discarded like any other wrong type | Send a real boolean. This is the one case where the old behaviour did what it looked like |

Android also now rejects a second `startOperation` while one is in flight, with
`"A Khipu operation is already in progress."`. iOS does not — do not rely on either.

`startOperation` returns a promise when you omit both callbacks, and the package ships
TypeScript declarations. See the README for the one `tsconfig.json` line needed to reach them.

The native SDKs move to `khipu-client-android` 2.28.5 and `KhipuClientIOS` 2.17.1, which
between them fix three crashes that killed the merchant's app process and two cases that left
a payer stranded with no callback.


* fix: throw when invalid input has no error callback to report through ([8ee0f51](https://github.com/khipu/cordova-khipu/commit/8ee0f51))
* fix(android): answer from the payload, and never lose the callback ([c4eca66](https://github.com/khipu/cordova-khipu/commit/c4eca66))
* fix(android): build the result instead of delegating it to Gson ([ddf46d9](https://github.com/khipu/cordova-khipu/commit/ddf46d9))
* fix(android): catch Throwable and document the registration race decision ([7857a29](https://github.com/khipu/cordova-khipu/commit/7857a29))
* fix(android): raise khipu-client-android to 2.28.0 ([f0a4135](https://github.com/khipu/cordova-khipu/commit/f0a4135))
* fix(android): read options by type instead of coercing them ([328983f](https://github.com/khipu/cordova-khipu/commit/328983f))
* fix(android): take 2.28.1, the release that guards the socket listeners ([c14e2c2](https://github.com/khipu/cordova-khipu/commit/c14e2c2))
* fix(android): take 2.28.3, which stops a warning from hanging the callback ([86826a7](https://github.com/khipu/cordova-khipu/commit/86826a7))
* fix(android): take 2.28.5, which stops a race from killing the merchant app ([a5fd76b](https://github.com/khipu/cordova-khipu/commit/a5fd76b))
* fix(ci): hoist npm ci out of the android job's example-build step ([3778f30](https://github.com/khipu/cordova-khipu/commit/3778f30))
* fix(ios): make the colour-table size test able to fail ([6c204c0](https://github.com/khipu/cordova-khipu/commit/6c204c0))
* fix(ios): raise KhipuClientIOS to 2.16.6 ([0620f46](https://github.com/khipu/cordova-khipu/commit/0620f46))
* fix(ios): reject numeric 0/1 as booleans in KhipuOptionsMapper ([37a53e9](https://github.com/khipu/cordova-khipu/commit/37a53e9))
* fix(release): guard the Android SDK floor, and drop a dead config-file ([a5ca8f8](https://github.com/khipu/cordova-khipu/commit/a5ca8f8))
* fix(release): guard the two Android pins against drifting apart ([f3ad8b7](https://github.com/khipu/cordova-khipu/commit/f3ad8b7))
* fix(release): resolve an iOS simulator that exists instead of naming one ([9d44a5f](https://github.com/khipu/cordova-khipu/commit/9d44a5f))
* fix(release): verificar tambien la version del plugin entre sus dos archivos ([9bef34b](https://github.com/khipu/cordova-khipu/commit/9bef34b))
* fix(types): make declarations ambient so window.Khipu is typed ([0a88f34](https://github.com/khipu/cordova-khipu/commit/0a88f34))
* chore: trim the published tarball and scope down the CI token ([13687de](https://github.com/khipu/cordova-khipu/commit/13687de))
* chore(android): take 2.28.2, which also carries the asJson fix ([7fbd879](https://github.com/khipu/cordova-khipu/commit/7fbd879))
* chore(ios): raise KhipuClientIOS pin to 2.17.1 ([71eb24c](https://github.com/khipu/cordova-khipu/commit/71eb24c))
* chore(release): gate publication on the full suite ([4284ec4](https://github.com/khipu/cordova-khipu/commit/4284ec4))
* test: tighten two option-key guards and brand the Kotlin hook's failure ([973f534](https://github.com/khipu/cordova-khipu/commit/973f534))
* test(android): add a Gradle bed for the plugin's pure half ([f143882](https://github.com/khipu/cordova-khipu/commit/f143882))
* test(android): assert all twelve colour getters, not two ([dab2131](https://github.com/khipu/cordova-khipu/commit/dab2131))
* test(ios): extract makeResult and cover the eight-key return path ([842fff4](https://github.com/khipu/cordova-khipu/commit/842fff4))
* docs: add the design for Android parity, a verification layer and English-only ([c610edc](https://github.com/khipu/cordova-khipu/commit/c610edc))
* docs: add the implementation plan, and record IKW-1232 in the design ([11fbcc2](https://github.com/khipu/cordova-khipu/commit/11fbcc2))
* docs: carry the 2.28.2 pin into the design and the plan ([be6eb2d](https://github.com/khipu/cordova-khipu/commit/be6eb2d))
* docs: correct the claim that the Android pin lives in one file ([7102f45](https://github.com/khipu/cordova-khipu/commit/7102f45))
* docs: correct what an undecipherable terminal message actually does ([bbac19f](https://github.com/khipu/cordova-khipu/commit/bbac19f))
* docs: correct which callback a long-backgrounded cancellation reaches ([71b6b86](https://github.com/khipu/cordova-khipu/commit/71b6b86))
* docs: date the claim about capacitor, and keep the asJson trap in view ([ce5975a](https://github.com/khipu/cordova-khipu/commit/ce5975a))
* docs: document the 2.11.0 contract change, the permissions and the callback limit ([57e43c4](https://github.com/khipu/cordova-khipu/commit/57e43c4))
* docs: fix documentation that contradicts the code ([083d485](https://github.com/khipu/cordova-khipu/commit/083d485))
* docs: fix the upgrade table, the back-press claim and a tsconfig gap ([b72e4d9](https://github.com/khipu/cordova-khipu/commit/b72e4d9))
* docs: hold at KhipuClientIOS 2.16.6, and extend the URL-schemes step ([24d3fed](https://github.com/khipu/cordova-khipu/commit/24d3fed))
* docs: make the key guard match ambient interface declarations ([6a0858a](https://github.com/khipu/cordova-khipu/commit/6a0858a))
* docs: move the repository to English ([ea5aded](https://github.com/khipu/cordova-khipu/commit/ea5aded))
* docs: record 2.28.4, which makes a stranded terminal resolve the call ([f100c35](https://github.com/khipu/cordova-khipu/commit/f100c35))
* docs: require the README to say how to reach the declarations ([34c41b6](https://github.com/khipu/cordova-khipu/commit/34c41b6))
* docs: require the README to say what the promise rejects with ([8096565](https://github.com/khipu/cordova-khipu/commit/8096565))
* docs: take KhipuClientIOS 2.17.1, and verify a release rather than deduce it ([cd40c42](https://github.com/khipu/cordova-khipu/commit/cd40c42))
* refactor(android): apply options from one colour table ([d9fefde](https://github.com/khipu/cordova-khipu/commit/d9fefde))
* refactor(android): explain, harden and test the Kotlin hook ([8348b4c](https://github.com/khipu/cordova-khipu/commit/8348b4c))
* refactor(example): rename agregarFila to addRow in the harness ([863ef22](https://github.com/khipu/cordova-khipu/commit/863ef22))
* refactor(ios): make the null bridging explicit and narrow the helpers ([4a2a93b](https://github.com/khipu/cordova-khipu/commit/4a2a93b))
* refactor(ios): pair each colour key with its setter, and move to English ([281fd95](https://github.com/khipu/cordova-khipu/commit/281fd95))
* refactor(release): rewrite only the version attribute of plugin.xml ([7832f66](https://github.com/khipu/cordova-khipu/commit/7832f66))
* ci: add the workflow this repo never had ([7c61d17](https://github.com/khipu/cordova-khipu/commit/7c61d17))
* ci: fail when the option and result vocabularies drift apart ([5e998d7](https://github.com/khipu/cordova-khipu/commit/5e998d7))
* feat: document the JS surface, validate locally, return a promise ([85175cc](https://github.com/khipu/cordova-khipu/commit/85175cc))
* feat: ship TypeScript declarations ([7241c81](https://github.com/khipu/cordova-khipu/commit/7241c81))

## <small>2.10.1 (2026-09-05)</small>

* docs: corregir lo que encontraron las apps desde cero ([6db0c58](https://github.com/khipu/cordova-khipu/commit/6db0c58))

## 2.10.0 (2026-09-05)

* chore: acotar lo que se publica y verificar la sincronía de versiones ([0d91787](https://github.com/khipu/cordova-khipu/commit/0d91787))
* chore: adoptar LGPL-3.0, la misma licencia que flutter_khipu ([9cacf2c](https://github.com/khipu/cordova-khipu/commit/9cacf2c))
* chore: agregar el archivo LICENSE con el texto MIT ([03726bf](https://github.com/khipu/cordova-khipu/commit/03726bf))
* chore: sync version to plugin.xml ([f1e4bf4](https://github.com/khipu/cordova-khipu/commit/f1e4bf4))
* fix: cerrar huecos del check de sincronía de versiones nativas ([5661b83](https://github.com/khipu/cordova-khipu/commit/5661b83))
* fix: cerrar la ola final de correcciones de revisión (dual SPM/CocoaPods) ([8d7a064](https://github.com/khipu/cordova-khipu/commit/8d7a064))
* fix(android): reemplazar jcenter por mavenCentral ([ad91625](https://github.com/khipu/cordova-khipu/commit/ad91625))
* fix(example): --nosave en platform add, restaurar cordova-ios 8.1.1 ([8a8ee46](https://github.com/khipu/cordova-khipu/commit/8a8ee46))
* fix(example): instalar el plugin antes de agregar la plataforma ([b1776c4](https://github.com/khipu/cordova-khipu/commit/b1776c4))
* fix(example): ocultar colores en instalación limpia y llamar sincronizarOpacidad() sin condición ([1b9c3c9](https://github.com/khipu/cordova-khipu/commit/1b9c3c9))
* fix(example): sacar las plataformas de devDependencies ([c84475a](https://github.com/khipu/cordova-khipu/commit/c84475a))
* fix(ios): cubrir el try/catch completo del hook y testear que nunca lanza ([c645fb2](https://github.com/khipu/cordova-khipu/commit/c645fb2))
* fix(ios): fijar de verdad la version del pod y evitar pod install bajo SPM ([fcfcfbf](https://github.com/khipu/cordova-khipu/commit/fcfcfbf))
* fix(ios): mapear opciones con casts seguros en vez de as! ([e8853cb](https://github.com/khipu/cordova-khipu/commit/e8853cb))
* fix(ios): presentar sobre el controller correcto sin cerrar el del comercio ([0648f2c](https://github.com/khipu/cordova-khipu/commit/0648f2c))
* fix(ios): reemplazar cordova-plugin-add-swift-support por un hook propio ([2dd60fc](https://github.com/khipu/cordova-khipu/commit/2dd60fc))
* fix(release): hacer idempotente el hook after:bump ([f49b74f](https://github.com/khipu/cordova-khipu/commit/f49b74f))
* docs: --nosave tambien en los platform add del ejemplo ([50272a9](https://github.com/khipu/cordova-khipu/commit/50272a9))
* docs: acotar el riesgo de Kotlin 2.1.21 con evidencia concreta ([6b19c22](https://github.com/khipu/cordova-khipu/commit/6b19c22))
* docs: adelantar el campo files de la Task 12 a la Task 5 ([997e91c](https://github.com/khipu/cordova-khipu/commit/997e91c))
* docs: agregar Task 3b — el pin del pod nunca se aplicó y SPM generaba Podfile ([9b35eef](https://github.com/khipu/cordova-khipu/commit/9b35eef))
* docs: anotar la friccion de ios-sim con el simulador ya abierto ([1136e3a](https://github.com/khipu/cordova-khipu/commit/1136e3a))
* docs: cerrar el riesgo de Kotlin 2.1.21 con evidencia ([ce26877](https://github.com/khipu/cordova-khipu/commit/ce26877))
* docs: corregir el comando que saca CocoaPods del PATH ([750b270](https://github.com/khipu/cordova-khipu/commit/750b270))
* docs: corregir el criterio de aceptacion del camino SPM ([920fce0](https://github.com/khipu/cordova-khipu/commit/920fce0))
* docs: corregir el git add de la Task 5 y anotar fricciones del entorno ([a419df9](https://github.com/khipu/cordova-khipu/commit/a419df9))
* docs: corregir el scheme y el destino de los tests de iOS ([f56074a](https://github.com/khipu/cordova-khipu/commit/f56074a))
* docs: corregir el XML viejo que quedó en spec y plan ([761e528](https://github.com/khipu/cordova-khipu/commit/761e528))
* docs: corregir la cuenta de campos del harness ([b0edabe](https://github.com/khipu/cordova-khipu/commit/b0edabe))
* docs: corregir la promesa de engines y precisar SPM/CocoaPods ([1e422a6](https://github.com/khipu/cordova-khipu/commit/1e422a6))
* docs: corregir los campos anulables de KhipuResult y el locale por omision ([5dae215](https://github.com/khipu/cordova-khipu/commit/5dae215))
* docs: corregir tres defectos del plan detectados en el scan previo ([cdb2bd9](https://github.com/khipu/cordova-khipu/commit/cdb2bd9))
* docs: diseño de migración a SPM, compatibilidad Cordova actual y app de ejemplo ([df0f8fa](https://github.com/khipu/cordova-khipu/commit/df0f8fa))
* docs: distinguir cadena vacia de null en el resultado ([ffbd22e](https://github.com/khipu/cordova-khipu/commit/ffbd22e))
* docs: fijar Node 20.19.4 en el plan ([cc026cc](https://github.com/khipu/cordova-khipu/commit/cc026cc))
* docs: instalar el plugin antes de agregar la plataforma ([18cd820](https://github.com/khipu/cordova-khipu/commit/18cd820))
* docs: plan de implementación de la migración a SPM ([319d8b7](https://github.com/khipu/cordova-khipu/commit/319d8b7))
* docs: precisar la condicion de 'sin CocoaPods' en cordova-ios 8 ([b6fa5e8](https://github.com/khipu/cordova-khipu/commit/b6fa5e8))
* docs: precisar por qué declarar deployment-target en cordova-ios 8 exige CocoaPods ([582d1ac](https://github.com/khipu/cordova-khipu/commit/582d1ac))
* docs: precisar que el pin exacto no iguala los dos grafos nativos ([2f9f83e](https://github.com/khipu/cordova-khipu/commit/2f9f83e))
* docs: reescribir el setup de iOS y Android ([0eebd0f](https://github.com/khipu/cordova-khipu/commit/0eebd0f))
* docs: registrar el spike de instalación del plugin local ([4a24430](https://github.com/khipu/cordova-khipu/commit/4a24430))
* docs: registrar la verificación de cordova-ios 7 y 8 ([63de3bd](https://github.com/khipu/cordova-khipu/commit/63de3bd))
* docs: respaldar el piso de cordova-android 13 con evidencia ([6d8a403](https://github.com/khipu/cordova-khipu/commit/6d8a403))
* docs: sacar las plataformas de las devDependencies del ejemplo ([3470fdb](https://github.com/khipu/cordova-khipu/commit/3470fdb))
* docs: sacar tambien use-frameworks del podspec ([ed51670](https://github.com/khipu/cordova-khipu/commit/ed51670))
* docs: usar el metodo de instalacion que eligio el spike ([1297b2b](https://github.com/khipu/cordova-khipu/commit/1297b2b))
* docs(example): corregir camino feliz sin verificar, voseo y rango real de Node ([5fc8e3f](https://github.com/khipu/cordova-khipu/commit/5fc8e3f))
* docs(example): matriz de verificación manual ([2dc04c0](https://github.com/khipu/cordova-khipu/commit/2dc04c0))
* test: alinear los datos del test de duplicados con lo que su nombre promete ([d93c521](https://github.com/khipu/cordova-khipu/commit/d93c521))
* feat(example): esqueleto de la app de ejemplo ([8b0eb50](https://github.com/khipu/cordova-khipu/commit/8b0eb50))
* feat(example): harness completo del ejemplo (HTML/CSS + lógica) ([9c96b92](https://github.com/khipu/cordova-khipu/commit/9c96b92))
* feat(ios): agregar soporte SPM dual con CocoaPods ([860e7a2](https://github.com/khipu/cordova-khipu/commit/860e7a2))

Este archivo lo mantiene `@release-it/conventional-changelog` a partir de los
mensajes de commit. Las entradas anteriores a la 2.10.0 no están: el changelog
se empezó a generar recién en esa versión, y las releases previas están en
https://github.com/khipu/cordova-khipu/releases
