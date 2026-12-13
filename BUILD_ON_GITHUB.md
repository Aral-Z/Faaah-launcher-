# Build 100% Standalone `FaaahLauncher.apk` (No Other App Needed)

**Made by Ismail Raza | Instagram: [@Yournightmare_heil](https://instagram.com/Yournightmare_heil) (Gilio popatiama)**

This cloud-build workflow compiles a **true standalone Android `.apk`** with the built-in ARM64 Java Runtime + OpenGL-ES (GL4ES) + LWJGL3 engine — **no Termux and no PojavLauncher/Zalith required on your phone**, and **no Android Studio needed on your Windows 8.1 laptop**.

## 4-Step Setup (Free on GitHub)
1. Create a free account at [GitHub.com](https://github.com) and create a new repository (e.g., `FaaahLauncher-Android`).
2. Upload the `.github/workflows/build_faaah_apk.yml` file from this zip into your repository (keep the exact path `.github/workflows/build_faaah_apk.yml`).
3. Open the **Actions** tab in your GitHub repo → click **Build Standalone Faaah Launcher APK** → click **Run workflow**.
4. After ~5–8 minutes, open the finished workflow run, scroll to **Artifacts**, and download **`FaaahLauncher-Standalone-APK`** — unzip it and install the `.apk` on your Android phone!
