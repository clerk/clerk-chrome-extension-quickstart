<p align="center">
  <a href="https://clerk.com?utm_source=github&utm_medium=owned" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/light-logo.png">
      <img alt="Clerk Logo for light background" src="./assets/dark-logo.png" height="64">
    </picture>
  </a>
  <br />
</p>
<div align="center">
  <h1>
    Clerk and Chrome Extension Quickstart 
  </h1>  
  <a href="https://www.npmjs.com/package/@clerk/clerk-js">
    <img alt="Downloads" src="https://img.shields.io/npm/dm/@clerk/clerk-js" />
  </a>
  <a href="https://clerk.com/discord">
    <img alt="Discord" src="https://img.shields.io/discord/856971667393609759?color=7389D8&label&logo=discord&logoColor=ffffff" />
  </a>
  <a href="https://x.com/clerk">
    <img alt="Follow on X" src="https://img.shields.io/twitter/url.svg?label=%40clerk&style=social&url=https%3A%2F%2Fx.com%2Fclerk" />
  </a> 
  <br />
  <br />
  <img alt="Clerk Hero Image" src="./assets/hero.png">
</div>

## Introduction

Clerk is a developer-first authentication and user management solution. It provides pre-built React components and hooks for sign-in, sign-up, user profile, and organization management. Clerk is designed to be easy to use and customize, and can be dropped into any Chrome Extension application.

After following the quickstart you'll have learned how to:

- Scaffold a new application using the [WXT](https://wxt.dev) framework
- Install `@clerk/chrome-extension`
- Set your environment variables
- Add `<ClerkProvider>` to your application
- Create a header with Clerk components for users to sign in and out
- Configure a consistent CRX key
- Load your Chrome Extension into your Chromium-based browser
- Test your Chrome Extension

## Running the template

```bash
git clone https://github.com/clerk/clerk-chrome-extension-quickstart.git
```

To run the example locally, you need to:

1. Sign up for a Clerk account at [https://clerk.com](https://dashboard.clerk.com/sign-up?utm_source=readme&utm_medium=owned&utm_campaign=chrome-extension&utm_content=10-24-2023&utm_term=clerk-chrome-extension-quickstart).

2. Go to the [Clerk dashboard](https://dashboard.clerk.com?utm_source=readme&utm_medium=owned&utm_campaign=chrome-extension&utm_content=10-24-2023&utm_term=clerk-chrome-extension-quickstart) and create an application.

3. In the Clerk Dashboard, navigate to your development instance's [**Protections**](https://dashboard.clerk.com/~/protect/protections) page and turn off **Challenge suspicious sign-ups** and **Require Device Intelligence checks**. Development instances treat the extension as a browser, and it can't run these checks, so sign-ups fail while they're on. See [Turn off bot protection](https://clerk.com/docs/chrome-extension/getting-started/quickstart#turn-off-bot-protection).

4. Set the required Clerk environment variables as shown in [the example `.env.development` file](./.env.development.example).

5. Create a [consistent CRX ID](https://clerk.com/docs/references/chrome-extension/configure-consistent-crx-id) for your extension.

6. Set the public key as shown in [the example `.env.chrome` file](./.env.chrome.example).

7. `pnpm install` to install the required dependencies.

8. `pnpm dev` to launch the development server. WXT opens Chrome with the extension installed.

To build the extension for production, create a `.env.production` file with the same variables, using your production instance's values. `pnpm build` and `pnpm zip` read `.env.production`, not `.env.development`, and stop with an error if the values are missing.

Your production instance also needs two settings in the Clerk Dashboard:

- On the [**Native applications**](https://dashboard.clerk.com/~/native-applications) page, enable the Native API. It's usually off by default. If you cloned your development instance, the clone keeps it on only if the development instance has iOS or Android apps registered.
- On the [**Protections**](https://dashboard.clerk.com/~/protect/protections) page, ensure that **Challenge suspicious sign-ups** and **Require Device Intelligence checks** are on. If you cloned your development instance, the clone copied them turned off. Your production extension uses the Native API, and neither protection applies to native clients.

For the remaining steps, see [Deploy a Chrome Extension to production](https://clerk.com/docs/guides/development/deployment/chrome-extension).

## Learn more

To learn more about Clerk and Chrome Extensions, check out the following resources:

- [Quickstart: Get started with Chrome Extensions and Clerk](https://clerk.com/docs/quickstarts/chrome-extension?utm_source=readme&utm_medium=owned&utm_campaign=chrome-extension&utm_content=10-24-2023&utm_term=clerk-chrome-extension-quickstart)

- [Clerk Documentation](https://clerk.com/docs?utm_source=readme&utm_medium=owned&utm_campaign=chrome-extension&utm_content=10-24-2023&utm_term=clerk-chrome-extension-quickstart)
- [Chrome Extensions](https://developer.chrome.com/docs/extensions)

## Found an issue or want to leave feedback

[Contact](https://clerk.com/contact/support) or email [support@clerk.com](mailto:support@clerk.com) us for support.

## Connect with us

You can discuss ideas and meet others from the community in our [Discord](https://clerk.com/discord).

You can also follow [@clerk on X](https://x.com/clerk) for updates.
