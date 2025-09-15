# Convert your Angular app into a high performance Progressive Web App (PWA)

**Introduction:**

Progressive Web Apps (PWAs) are web applications with native app-like capabilities, providing a seamless user experience. They can be installed with one click via an app manifest and offer improved startup performance through mechanisms like the application shell. This guide will walk you through converting a normal Angular app into a PWA using Angular’s service worker.

PWAs combine the best of web and mobile apps, allowing users to install them directly from the web. They provide features such as offline access, push notifications and background syncing, enhancing user engagement and performance.

![Type caption for image (optional)](https://cdn-images-1.medium.com/max/1600/1*lP0PMOkmQpRUAnjCGuaftA.png)

**Converting an Angular app into a PWA**

**Step 1:** Install Angular Service Worker Package using npm

```bash
npm install --save @angular/service-worker
