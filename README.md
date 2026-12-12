# compose-preview-imports

The staging repository that builds **other people's** Compose projects so
[preview.coo.ee](https://preview.coo.ee) can serve their `@Preview` composables — without forking
those projects, opening pull requests against them, or asking their maintainers to apply a Gradle
plugin.

Nothing here is a fork. An *import* is a small description of somebody else's repository, held on a
branch of this one; a GitHub Actions runner checks that project out, injects the Compose Preview
plugin at build time, renders its previews, and pushes the result to a `design-artifacts/<slug>`
branch of the output repository,
[`yschimke/compose-preview-imports-out`](https://github.com/yschimke/compose-preview-imports-out). A
preview server that nominates that repository as a *catalog registry* then serves the branch exactly
as it serves a catalog a project published for itself — with no second, manual step against the
box, which is what makes merging the import's pull request the whole import.

This repository holds the sources — the import descriptions, the workflows, these docs. Everything
the workflows generate goes to the output repository, the same split the first-party catalogs use
for their own `-out` repositories: build output accrues history quickly, and keeping it out of here
keeps this repository small to clone and its branch list readable.

## Why the builds happen here and not on the preview box

Building an arbitrary repository means running its build scripts. The preview server
([compose-preview-server](https://github.com/yschimke/compose-preview-server)) deliberately has no
route that does that: it serves traffic, and a box that serves traffic is the wrong place to execute
code from a project nobody has vouched for.

A GitHub Actions runner is a better place in every dimension that matters:

| | preview box | Actions runner |
| --- | --- | --- |
| Isolation | long-lived, serves the public | ephemeral, destroyed after the run |
| Toolchain | needs a JDK + Android SDK installed and kept current | already has them |
| Bounds | a concurrency budget and timeouts we write and maintain | GitHub's, enforced for us |
| Review | an admin token holder pasted a URL | **a pull request a human read** |
| Credential | the box's own, in-process | the build job's is read-only; only a separate job that runs none of the imported code can write |

That last row is the real gain. The import's pull request *is* the vouching step: someone reads
which repository, which ref and which modules are about to be built before any of it runs.

## Importing a project

1. **Find out what is in it.** Ask a preview server to scan the repository — this reads a shallow
   clone and runs nothing:

   ```bash
   curl -sX POST -H "X-Compose-Preview-Admin-Token: $TOKEN" \
     -d '{"url":"https://github.com/joreilly/PeopleInSpace"}' \
     https://preview.coo.ee/admin/onboard/scan
   ```

   The response names each Gradle module, its `@Preview` count, and whether the preview plugin can
   be injected into it. That is what you write the import down from.

2. **Open the import as a pull request, from an `agent/<something>` branch.** Add
   `imports/<slug>/import.json` (below) and `imports/<slug>/catalog.spec.json` — its own two files,
   plus `imports/<slug>/patches/*.patch` if it carries an upstream refactor (see **Patches**), and
   nothing else. Open it against `main`: the pull request is the review, and its diff says
   exactly which third-party code this repository is about to start building.

   To see it render before it merges, run **Import a project** from the Actions tab on your branch,
   with the slug. A run on any branch but `main` builds and stops there: only `main` publishes, so an
   unmerged configuration never replaces a catalog a box is serving.

   Nothing shared is edited on the way in, which is deliberate. The registry used to be a
   hand-kept array that every import appended to, so the first of several open imports to merge left
   all the others conflicting on a file where nothing had disagreed. The registry is now the
   `imports/` directory itself.

   Merging is what adds `imports/<slug>/` to `main`, which is the registry the scheduled refresh
   walks.

3. **When it lands, it builds.** Merging pushes `imports/<slug>/…` to `main`, and
   [`import-on-merge.yml`](.github/workflows/import-on-merge.yml) runs every import that push
   touched, publishing `design-artifacts/<slug>` to the output repository. Re-run one any time from
   the Actions tab —
   **Import a project** → *Run workflow* → the slug — and every registered import is refreshed
   weekly (Wednesdays 02:20 UTC) by [`refresh-imports.yml`](.github/workflows/refresh-imports.yml),
   against the upstream's latest commit and the latest compose-ai-tools.

4. **And it is served.** Nothing else to do: the merge also has
   [`catalog-registry.yml`](.github/workflows/catalog-registry.yml) regenerate the registry document
   (below) and push it to the output repository's `main`, which is the document preview.coo.ee
   re-reads on its catalog-refresh cadence. The catalog appears there once its first build finishes.

## How the catalogs reach the preview server

Publishing a delivery branch and *serving* it were two unrelated acts for as long as the served set
was enumerated on the box: `design-artifacts/joreilly-peopleinspace` could be complete, verifiable
and reachable while `preview.coo.ee/joreilly-peopleinspace/` served a permanent 404, because nothing
had told the server it existed. For a repository whose entire model is "the pull request is the
import", that is the one gap that makes the model untrue.

The registry document closes it: `.compose-preview/catalogs.json` on the output repository's
`main` ([here](https://github.com/yschimke/compose-preview-imports-out/blob/main/.compose-preview/catalogs.json)).
A preview server started with

```
--catalog-registry yschimke/compose-preview-imports-out
```

fetches that file from the output repository's default branch and serves every catalog it lists,
from that repository's own `design-artifacts/<slug>` branches. It re-reads it on the same cadence it
polls those branches, so a merged import is picked up without a restart, and an import whose
directory is removed is retired. The document and the branches have to live in the same repository:
a server serves a registry's entries only from the registry's own branches.

The file is **generated** from the `imports/` directory by
[`scripts/sync-catalog-registry.sh`](scripts/sync-catalog-registry.sh), and it is regenerated **after
a merge to `main`** by [`catalog-registry.yml`](.github/workflows/catalog-registry.yml) rather than in
the import's own pull request. That is what keeps concurrent imports from colliding: each one adds
its own `imports/<slug>/` and touches nothing shared, and the one shared, generated file is written
once, by the job that watches `main`. The output repository carries no ruleset — it holds nothing
but machine-written output — so that job pushes the document directly, and an import is served as
soon as its first build lands. On a pull request the same workflow only lints the import
descriptions — that each `slug` matches its directory, and that each `upstream` is an owner/repo.

`imports/<slug>/import.json` is what a reviewer reads; the registry document is the shape a preview
server already understands (it is the server's own `catalogs.json` document), so nothing between
here and the box has to translate. It is committed rather than derived at read time because the
server fetches one raw URL and nothing else.

The job that writes it runs no third-party code — `jq` over files already merged here — so the
boundary [`docs/SECURITY.md`](docs/SECURITY.md) draws is unchanged: nothing an imported project
controls ever executes in a job holding a writable credential.

Nominating a registry does not hand the output repository the box. An entry there may only be
served from that repository's own branches, its front-page grouping is claimed against the groups
declared in the same document, and the operator's own configuration wins any collision. A catalog
served this way still badges `unverified` until the output repository's branches are trusted on the
box, exactly like any other.

## What an import looks like

`imports/<slug>/import.json`, **authored on `main`** through an ordinary pull request from an
`agent/…` branch. `import.yml`'s `config` job reads it from the commit the run started on, and the
build renders that same commit by SHA, so the configuration and the spec beside it can never come
from two different revisions.

Each import used to be *carried* on an `import/<slug>` branch that the build read instead, kept
equal to `main` by a job of its own. A stale one rendered the previous configuration for half an
hour without a word, which took a fast-forward job, a drift check and a recreate-on-delete path to
contain; reading `main` directly made all three unnecessary, and the branches are gone.

```json
{
  "slug": "joreilly-peopleinspace",
  "upstream": "joreilly/PeopleInSpace",
  "ref": "main",
  "modules": [":app"],
  "renderer": "android",
  "notes": "KMP sample; :app holds the @Preview functions and applies com.android.application."
}
```

| Field | Meaning |
| --- | --- |
| `slug` | The catalog id, the delivery branch suffix (`design-artifacts/<slug>`) and the route the server serves it at. Must match its directory name, `imports/<slug>/`. |
| `upstream` | The `owner/repo` being imported. Never modified by anything here. |
| `ref` | Branch or tag of the upstream project to build. Pinning a tag makes an import reproducible; `main` follows the project. |
| `modules` | Gradle paths to render, from the scan. Empty means every module the plugin applies to. |
| `renderer` | `android` (default) or `desktop`. Which lane the module's previews render in — see below. |
| `previewAnnotations` | Optional. Space-separated multipreview annotation names (e.g. `WearPreviewDevices WearPreviewFontScales`) that the spec pre-flight cannot see for itself. Wear catalogs always need this. |
| `excludePreviewIds` | Optional. Array of preview-id patterns this import cannot render, left unrendered instead of failing the run. See below. |
| `stubGoogleServices` | Optional. Array of Android applicationIds to write a placeholder `google-services.json` for, when the upstream build needs one it does not commit. See below. |
| `workingDirectory` | Optional. Repo-relative subdirectory of the upstream checkout holding the Gradle build, for a project whose build is not at its repository root. Omit for the usual case. |
| `variant` | Optional. Android variant to render (e.g. `fullDebug`), for a module with product flavors and therefore no plain `debug`. See below. |
| `renderTimeout` | Optional. Seconds the render may spend, when the default 600 is not enough for the module's preview count. See below. |
| `renderRuntimeProjects` | Optional. Array of Gradle project paths to put on the render's runtime classpath, for an upstream that binds an implementation at runtime and keeps it off the production classpath. See below. |
| `gradleProperties` | Optional. Object of Gradle `key: value` properties to set in the throwaway checkout, for something the pipeline has no step of its own for. See below. |
| `javaVersion` | Optional. Major version of an extra JDK to install, when the upstream build's own Gradle toolchain asks for one the runner does not carry. Omit unless a build fails for the lack of it. |
| `notes` | Free text for the reviewer — why this project, and anything odd about its build. |

`previewAnnotations` exists because the spec pre-flight is a **source** scan: it reads the
upstream's `.kt` files and matches `@Preview` by name, before anything is built. A preview annotated
only with a multipreview declared in *another* module is invisible to it, so every spec entry naming
such a preview fails with *"matches no @Preview function in the scanned module"* even though the
render would have produced it. Naming the multipreview annotations makes those indirectly annotated
previews visible to the pre-flight.

`workingDirectory` exists because an upstream's repository root and its Gradle root are not always
the same directory. `mullvad/mullvadvpn-app` is a Rust repository whose Android client is a complete
Gradle build under `android/`, with no `settings.gradle.kts` at the root, so a render started at the
root has nothing to build. The reusable pipeline already renders in a named subdirectory of the
upstream checkout; naming it here is what reaches it. `catalog.spec.json` is unaffected — it is read
from this repository, and its path stays repo-root-relative.

`excludePreviewIds` exists because some previews only render inside their own application. One that
reads a `CompositionLocal` the host installs, resolves a Hilt entry point, or touches a process-wide
singleton is fine in the app and impossible standalone — there is nothing to fix upstream, and
nothing to fix here. Without a way to say so, a single such preview fails the entire import:
bitwarden rendered **55 of 56** and published nothing, `pocketcasts-wear` **24 of 28**, twine
**21 of 22**.

```json
"excludePreviewIds": ["*.BitwardenBasicDialog_preview"]
```

Entries are written **exactly as the preview id reads**, spaces and commas included — a
`@Preview(name = "Content with HTTP auth dialog")` puts its name straight into the id, and a
`@Preview(widthDp = …, heightDp = …)` fan-out mints `…Button_width=227dp, height=100dp, dpi=320`:

```json
"excludePreviewIds": ["*.FrontendScreen Content with HTTP auth dialog*"]
```

The array reaches the render as a JSON array and then as a newline-delimited file, so nothing between
here and the renderer splits on a character an id may contain. It used to be flattened to one
comma-joined string, and the validator forbade a space to compensate — which forbade the *id* rather
than the ambiguity, and left `?` (which also matches any other character in that position) as the
only way to name such a preview. Only a newline is refused now, because that is the delimiter.

Named ids rather than the pipeline's `allow-incomplete`, and the distinction is the point. Allowing
incomplete renders would also swallow the *next* breakage — an upstream refactor that quietly stops
rendering half the catalog — and the weekly refresh would go on publishing a thinner catalog with
nothing to show for it. Listing the ids keeps every other render failure fatal, and the list is
reviewable: the pull request says exactly what this import gives up. Say why in `notes`. The patterns
are appended to the exclusions the pipeline always applies, so naming one here does not re-enable the
synthetic app-launching previews.

`variant` exists because the preview plugin attaches its `composePreview*` tasks to **one** variant,
and its convention is `debug`. A module with product flavors has no plain `debug`, so the variant
picked for you may not be the one that builds. `home-assistant/android`'s `:app` is the case:
`app/src/screenshotTest/` is flavor-agnostic but references `SettingsWearOnboardingViewContent`,
which exists only in `app/src/full/`. The plugin compiles screenshot-test sources deliberately — it
renders `@Preview` functions declared there — so `minimalDebug` dies before a preview exists:

```
e: .../SettingsWearOnboardingViewPreviewsTest.kt:16:13
   Unresolved reference 'SettingsWearOnboardingViewContent'.
Execution failed for task ':app:compileMinimalDebugScreenshotTestKotlin'
```

```json
"variant": "fullDebug"
```

Omit it for any module without flavors, which is every import but that one. It reaches discovery as
well as the render, because `compose-preview list` enumerates a module by its `composePreview*`
tasks — a discovery run on a different variant than the render finds nothing.

`renderTimeout` exists because the pipeline's default of 600 seconds is the **inner** budget on the
render itself, not the job timeout. A render can sit well inside the job's limit and still be killed,
and the failure reads as a bare `Build timed out after 600s` with nothing else wrong — pocketcasts'
`:modules:services:compose` was four minutes into `composePreviewRender` and still making progress
when it ran out. The budget scales with the preview count, so a large catalog outgrows the default
long before it outgrows the job.

```json
"renderTimeout": 1800
```

Raise it rather than thinning the catalog: an import exists to show what the project's design system
actually contains.

`renderRuntimeProjects` exists because an upstream may bind an implementation at runtime and
deliberately keep it off the production compile classpath. `DroidKaigi/conference-app-2026` is the
case. Its `:core:preview:wrapper` declares

```kotlin
androidMain.dependencies { compileOnly(project(":core:preview:impl")) }
jvmMain.dependencies    { compileOnly(project(":core:preview:impl")) }
```

with its own comment saying *"impl stays off production classpaths"*, and supplies the binding at
runtime only from the app (`devImplementation`) and from the repository's screenshot-test convention
plugin. A render of `:core:ui` is neither of those, so all 450 of its previews die with
`ClassNotFoundException: …core.preview.impl.DefaultPreviewImageResolver`.

```json
"renderRuntimeProjects": [":core:preview:impl"]
```

Named rather than inferred, for the same reason as `stubGoogleServices`: nothing here can know which
of an upstream's modules is the runtime half of a `compileOnly` binding, and a reviewer of the pull
request can check the named projects against the upstream build.

The pipeline appends them to the module's build file **in the throwaway checkout**, on
`runtimeOnly`-shaped configurations only. Nothing the module compiles against changes, so this
cannot make a preview compile that would not compile for a real consumer — it supplies, for the
render, what the upstream already supplies for its own screenshot tests. Nothing is written anywhere
that outlives the job.

`gradleProperties` is the escape hatch. The pipeline already rewrites the throwaway checkout's
`gradle.properties` for the cases it knows the reason for — dependency verification, Isolated
Projects, the render variant — each as its own step. This is for the ones it does not, so that
establishing *whether* a property fixes an import does not need a pipeline change per hypothesis.

```json
"gradleProperties": { "android.nonTransitiveRClass": "false" }
```

Keys are letters, digits and `.` `_` `-`. Values may be strings, numbers or booleans, and a string
value may contain any character except a newline — a comma included, as in
`"android.suppressUnsupportedCompileSdk": "35,36"`, because the value reaches the pipeline as JSON
rather than as an item in a comma-joined list.

Two rules keep it from becoming a junk drawer. It is applied **before** the properties the pipeline
owns, so an import cannot use it to turn dependency verification back to strict or Isolated Projects
back on. And every entry must say in `notes` what was established and how — a property set here
without a recorded reason is indistinguishable from a guess nobody revisited. When one turns out to
be needed by more than one import, it belongs in a pipeline step of its own, with the reasoning
written down once, rather than copied between `import.json` files.

`stubGoogleServices` exists because some builds cannot **configure** without a file their
repository deliberately does not contain. `home-assistant/android`'s convention plugin applies the
Google Services plugin to every application module, and contributors bring their own
`google-services.json`, so both `:app` and `:wear` die before a preview is discovered:

```
Execution failed for task ':app:processMinimalDebugGoogleServices'.
> File google-services.json is missing. The Google Services Plugin cannot function without it.
```

Naming the applicationIds has the pipeline write a placeholder — a zeroed project number and no real
project anywhere — into the rendered module of the throwaway checkout.

```json
"stubGoogleServices": ["io.homeassistant.companion.android.minimal.debug"]
```

They must be the **exact** applicationId of the variant being rendered, suffixes and all. The Google
Services plugin does no prefix fallback: a stub naming only the base package fails with *"No matching
client found for package name"*. Read them off the upstream's build rather than guessing — for
home-assistant the base id, the flavour suffix and the build-type suffix live in three different
convention plugins. Declaring them here also means the pull request shows exactly what is being
fabricated, instead of the pipeline inventing a file quietly.

`javaVersion` exists because an imported project picks its own Gradle toolchain and this repository
does not get to choose it. ClimateTraceKMP's `:composeApp` requests Java 24, so on a runner holding
21 alone the render failed before resolving a single dependency — *"Cannot find a Java installation
on your machine matching: {languageVersion=24, …}. Toolchain download repositories have not been
configured."* Naming `"javaVersion": "24"` installs that JDK **alongside** 21 and points Gradle's
toolchain detection at it; `JAVA_HOME` stays 21, which is what the CLI itself runs on.

It is an explicit version rather than Gradle toolchain auto-provisioning on purpose: an import is
somebody else's build, and letting it download an arbitrary JDK mid-render is a larger grant than
letting it name one the pipeline then installs.

`modules` names **at most one** Gradle path: the pipeline renders one module, or every previewable
module when the field is omitted. Naming two is refused, with a message saying to split the import
or drop the field.

### Which renderer

`renderer` is not a preference; it is a fact about the upstream module, and getting it wrong fails
the render rather than producing a worse one.

| The module's `@Preview` comes from | `renderer` | Why |
| --- | --- | --- |
| `androidx.compose.ui.tooling.preview.Preview` | `android` | Renders under Robolectric, with the Android SDK ubuntu-latest already carries. |
| `org.jetbrains.compose.ui.tooling.preview.Preview`, in a `commonMain` source set | `desktop` | A Compose Multiplatform preview has no Android context to render in; it goes through the desktop/Skiko lane, which needs Mesa software GL, fonts and xvfb. |

Read the import line of the file the preview lives in — that is the whole test. Of the samples this
was built against, PeopleInSpace's `:app` and GalwayBus's `:androidApp` are `android`; BikeShare's
`:common` and ClimateTraceKMP's `:composeApp` are `desktop`.

### Activities are not rendered

An import renders **composables**. The activity and app-tour captures a first-party catalog gets —
the ones synthesised from the merged manifest, where the launcher activity's screenshot becomes the
app's hero image — are excluded, because rendering one launches the app: Robolectric instantiates
the manifest `Application` and runs `onCreate`, so the project's whole DI graph executes. That is
more of an unvouched-for build than this repository should run to draw a component, and the app's
own screen is not what an imported catalog is for. PeopleInSpace is the worked example: both its
`@Preview` functions render clean, while its activity tour dies in `initKoin()`.

Beside it, `imports/<slug>/catalog.spec.json` is the catalog's cover sheet — `system`, `title`,
`module`, `modes`. It carries no per-component inventory: that comes from the previews themselves,
and an imported project has none to declare.

The upstream project is never *required* to change (a patch, below, can carry a change it has not taken). The preview plugin is injected at build time via
the CLI's init script, which applies it to any module that already applies an Android or Compose
Multiplatform plugin.

### Patches

A screen that only renders inside its Activity — it needs the app's `@HiltAndroidApp` Application,
or a callback its caller installs — is lost to an import twice over: activity captures are excluded
(above), and its content has no `@Preview` of its own. The fix belongs upstream: move the content into
an ordinary composable that takes its state as parameters, and give that a `@Preview`.

Until the upstream takes that change, an import can carry it: put `*.patch` files in
`imports/<slug>/patches/`. The build `git apply`s them to the upstream checkout, in file-name order,
before anything renders (the `upstream-patches` input of compose-ai-tools' reusable workflow). There
is no fuzz: a patch that stops applying fails the build by name, which is how a patch the upstream
has absorbed gets noticed and deleted.

A patch is a step toward an upstream pull request, not a fork. Each one is tracked by an issue here
until it is either merged upstream and deleted, or declined and justified in `notes`.

## Simulator apps

The same runners also build whole apps for [sim.coo.ee](https://sim.coo.ee), the browser-hosted
Android simulator. A simulator app is `sim/<app>.json`, separate from the imports: it names an
upstream, the Gradle tasks that assemble its APKs (or, for a Flutter app, its Flutter SDK), and
where each form factor's APK lands.

```json
{
  "app": "pocketcasts",
  "upstream": "Automattic/pocket-casts-android",
  "ref": "main",
  "javaVersion": "21",
  "tasks": [":app:assembleDebugProd", ":wear:assembleDebugProd"],
  "apks": {
    "phone": "app/build/outputs/apk/debugProd/*.apk",
    "watch": "wear/build/outputs/apk/debugProd/*.apk"
  },
  "keepReleases": 5
}
```

`apks` keys are sim.coo.ee's devices: `phone`, `watch`, `tv`, `car`, `glimmer`, `xr`, `quest`.
Optional fields: `directory`, the Gradle root inside the upstream (each android/compose-samples app is
its own build); `properties`, Gradle `-P` properties as plain name/value strings; and `copy`, files the
upstream ships that its build expects elsewhere, as `{"from", "to"}` paths inside the Gradle root
(Home Assistant's mock `google-services.json`, as its own CI copies it).
`refresh`, `weekly` (the default) or `daily`, sets how often the schedule rebuilds it.

A Flutter app has a `flutter` block in place of `tasks`, and is built with `flutter build apk --debug
--target-platform android-x64`: the simulator runs only Flutter debug builds, on Flutter's Linux
embedder engine for the SDK's engine revision, and sim.coo.ee's guest holds one revision
(`FLUTTER_ENGINE_REVISION` in preview-coo-ee's `deploy/sim/versions.env`). So `version` is the SDK
on that revision and moves with that pin; `sha256` is the SDK archive's, from Flutter's
`releases_linux.json`; and `dependencyOverrides` (optional) become a `pubspec_overrides.yaml`.

```json
"flutter": {
  "version": "3.47.9",
  "sha256": "25ed8c3c29d51a7353f2a944310b478af8214920639524b19c50a19e6c044c5a",
  "dependencyOverrides": {"path_provider_android": "2.2.23"}
},
"apks": {"phone": "build/app/outputs/flutter-apk/app-debug.apk"}
```

[`sim-app.yml`](.github/workflows/sim-app.yml) builds one app in a job with no token and no secret,
then a separate job that runs none of its code releases the APKs to
`yschimke/compose-preview-imports-out` as `sim-<app>-<yyyymmdd>-<sha7>-<config7>`, with the assets
`<app>-<device>.apk`. When that upstream commit and configuration are already released it skips
the build as well as the release (it reads the upstream's head with `git ls-remote` first), and it
keeps the newest `keepReleases`. [`refresh-sim-apps.yml`](.github/workflows/refresh-sim-apps.yml)
runs daily at 04:40 UTC: apps with `"refresh": "daily"` every day, every app on Wednesdays, and every
app when a push to `main` changes `sim/` or on a dispatch.

Nothing here writes to sim.coo.ee. Its operator registers the app with this release stream as its
source, and sim-web fetches it every 30 minutes:

```json
{"release": {"repository": "yschimke/compose-preview-imports-out",
             "phoneAsset": "pocketcasts-phone.apk", "watchAsset": "pocketcasts-watch.apk",
             "carAsset": "pocketcasts-car.apk", "tvAsset": "pocketcasts-tv.apk", "versions": 3}}
```

## What this repository does not claim

Importing a project is not an endorsement of it.

Two things this section used to claim are no longer true, and saying so plainly matters more than
the sentence they replaced.

**An imported catalog is no longer inherently `unverified`.** preview.coo.ee branch-trusts the
output repository's `design-artifacts/*`, so its imports badge as verified there. That trust is in the
import review — a pull request naming the upstream repository, ref and modules — and in the pipeline
that renders it, not in the upstream projects themselves. Another box grants or withholds it
independently.

**The delivery branch now carries more than pictures.** Since `publish-live-bundle`, it carries the
executable render bundle — the imported module's compiled classes — so a serve box can re-render the
previews live rather than replaying snapshots. On a box running `--allow-render-trusted` that also
branch-trusts the output repository, that bundle is eligible for server-side execution. Two consequences
worth stating rather than discovering: a box's trust in the output repository is now trust in the code it
renders, and publishing compiled output of someone else's project is closer to redistribution than
publishing screenshots of it was. Every import here is a permissively licensed public project and
every catalog links back to the project it came from, but that is a licence question each new import
should be read against, not a settled one.

If you maintain a project imported here and would rather it were not, open an issue and it will be
removed.
