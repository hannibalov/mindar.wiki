# 5. Publishing the Project

Once you have your Augmented Reality experience working locally on your computer, the logical next step is to upload it to the internet. This will allow you to show it to everyone without them having to install anything.

## 5.1 The importance of HTTPS

**There is an essential requirement:** In order for mobile phone browsers (Google Chrome, iOS Safari, etc.) to grant a web page permission to access the front or rear camera, the website **MUST** be secure and use an SSL certificate. This means that your page's address must start with `https://` and not simply `http://`.

Fortunately, nowadays there are many free static web hosting services that automatically configure HTTPS certificates.

## 5.2 Publishing using GitHub Pages (The recommended method)

Since this tutorial is very likely hosted on a GitHub repository, the most direct and hassle-free way to host your project is by using **GitHub Pages**.

### Instructions to publish:
1. Make sure you have a GitHub account and have created a repository for your code.
2. Upload all your project files (`index.html`, and 3D resources and images in your subfolders, for example `assets/`) to the main branch of your repository.
3. In your GitHub repository's web interface, go to the **Settings** tab located in the top bar.
4. In the left-hand navigation menu, scroll down and click on **Pages**.
5. Where it says **Source** (or Build and deployment > Branch), drop down the selector that says *None* and choose your main branch (usually called **main** or **master**).
6. Leave the folder as `/root` and click **Save**.

Wait one or two minutes. If you refresh the page, GitHub Pages will show you a message indicating that your site is published, with a link that will look like this: `https://[your-username].github.io/[repository-name]/`

## 5.3 Share with ease (Generating a QR)

In Augmented Reality, friction is your enemy. You shouldn't ask your users to type a very long Github link with letters and numbers on their phone.

To make it incredibly easy:
1. Copy your secure Github Pages URL.
2. Go to a free code generator on the internet (like *QRCode Monkey* or similar).
3. Paste your URL and download the resulting image.

This QR code is the only thing the user needs. You can include it in a presentation slide, on a printed business card, or on a corporate website. Users will just use their standard mobile phone camera to point at the QR, and your AR experience will launch automatically in their browser in mere seconds.

---

⬅️ **[Previous: 4. Interactivity and Animation](4-Interactividad-y-Animacion-en)**
🏠 **[Back to Home](Home-en)**
