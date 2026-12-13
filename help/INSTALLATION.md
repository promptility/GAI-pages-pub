# Install GAI

Use **Sublime Text build 4213 or newer** with the Python 3.14 plugin host
and **Package Control 4.2.8 or newer**.
Open the command palette with **Ctrl+Shift+P** on Windows or Linux, or
**Command+Shift+P** on macOS. If needed, run **Install Package Control** first.

## Install through Package Control

1. Run **Package Control: Install Package**.
2. Search for **GAI** and select **General AI** by **Promptility**.
3. Wait for the package and its libraries to install. If **GAI** is unavailable
   in the catalog, use the direct download below.

## Direct archive download and installation

1. Open the [GAI homepage](https://promptility.github.io/GAI-pages-pub/) and
   click **Download GAI**. Keep the downloaded `.sublime-package` as an archive.
2. In Sublime, open **View → Show Console** and run
   `sublime.installed_packages_path()` to find the installation directory.
3. Copy the archive there as **GAI.sublime-package**. If replacing a running
   copy, first run **Package Control: Disable Package** and choose **GAI**,
   then replace the archive and use **Package Control: Enable Package**.
4. Run **Package Control: Satisfy Libraries**. Restart Sublime if Package
   Control asks.

The **GAI API Key Setup** tab explains how to add an OpenRouter key in the User
pane of **GAI: Settings**. The User settings template also has optional OpenAI,
Google Gemini, and Vercel AI Gateway profiles. See the [configuration guide](https://github.com/promptility/GAI-pages-pub/blob/main/CONFIGURATION.md).
