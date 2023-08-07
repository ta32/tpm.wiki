# Why TPM?

* A free and open-source password manager.

* password manager that protects all your passwords without a master password?

* password manager where the encrypted passwords when synced online are stored in account that you have ownership off?

These requirements were met by the Trezor Password Manager (TPM), but was sadly deprecated.

# Project Goals
Temporary Password Manager(TPM) is a replacement for the Trezor Password Manager(TPM), which is a chrome extension developed by satoshi labs. The chrome extension has been deprecated due to the work required to get it compatible with the new chrome extension API (MV3).

This project is a re-write of the TPM chrome extension with the goal of having the same functionality but available as a progressive web app (PWA). PWA's are web apps that utilize a service worker that acts as a proxy with the ability to cache and provide offline functionality.

The new TPM will no longer be limited by the chrome extension API and will eventually have limited offline support.
In addition, to being open-source I want to make it possible for users to install it in a trust-less way.

Even if this project is open-source there needs to be a way for users to know what code is running on their machine, and that the code is the same as the code in this repository. The only way to do this is to have the user build the code themselves and install it on their machine. This would be the case for web-extensions, for instance Firefox extensions no longer allow users to build and deploy locally built extensions (unsigned extensions).
Extensions must be uploaded and checked by Mozilla and signed before a package can be downloaded. However this is not easy for users to do. Therefore, I went with the PWA approach. PWA are web apps, so it should also be accessible on any device that can operate a web browser. There should be one code base for all devices.

With a PWA, the user can clone the repository and run the code using the local dev server (once).
When the app is launched the user can install the app. The service worker should cache the app and allow TPM to be used offline (without needing the dev-server). This is similar to how you can install the YouTubeMusic app on your device.

This way users can easily install a web-app without requesting it from a remote server.
Users can inspect the code before building and installing the app.