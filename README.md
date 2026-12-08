# React-Native-Shenanigans

A collection of React Native and Expo apps, experiments, and coursework projects.

## Projects

| Directory | Description | Stack |
| --- | --- | --- |
| [`CampusStore`](./CampusStore) | Campus-essentials browsing app featuring a Home category grid, Explore screen, dynamic category routes, 2-column product `FlatList`s, and automatic light/dark terminal themes. | Expo, React Native, TypeScript, Expo Router |

## Repository Structure

```text
React-Native-Shenanigans/
├── CampusStore/    # Expo + Expo Router campus store browsing app
└── README.md
```

## Getting Started

Each project lives in its own self-contained directory with its own `package.json`.

### Prerequisites

- Node.js & npm
- [Expo Go](https://expo.dev/go) on iOS/Android (or an emulator/simulator)

### Running a Project

For example, to run `CampusStore`:

```bash
cd CampusStore
npm install
npx expo start
```

Then scan the QR code with Expo Go or press `a` / `i` / `w` in the Expo CLI to open Android, iOS, or Web.

See [`CampusStore/README.md`](./CampusStore/README.md) for project-specific architecture, navigation flow, and test scenarios.
