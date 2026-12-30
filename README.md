AnfaInvest is a modern real estate mobile application built with React Native and Expo. It provides users with an intuitive platform to browse, explore, and invest in properties seamlessly. The app is designed for speed, cross-platform compatibility, and a smooth user experience.

Tech Stack:

⚛️ React Native (Expo) for cross-platform development

📜 JavaScript as the main language

📦 Yarn for dependency management

Features:

Browse and search real estate listings
View detailed property information
User-friendly interface optimized for mobile
Scalable architecture for future enhancements

<img width="3450" height="2480" alt="AnfaInvest" src="https://github.com/user-attachments/assets/44822d60-3c98-44e7-8cbd-f9679f114c11" />

## Local development

Use Node.js 22.14+ and Yarn Classic 1.22.22. The project uses one lockfile, `yarn.lock`. Run `corepack enable` if Yarn is unavailable on Node 22.

```sh
yarn install --frozen-lockfile
yarn start
```

Use `yarn android`, `yarn ios` or `yarn web` for a local emulator, simulator or browser. Metro serves all three platforms. The scripts request localhost by default. For a physical device, use `yarn expo start --lan` only on a trusted network with a compatible SDK 54 client.

Before merging dependency updates, run `yarn expo install --check` and `yarn expo export --platform all`, then smoke-test navigation and video playback on devices.
