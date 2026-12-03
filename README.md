# My CARDS App

[![Expo](https://img.shields.io/badge/Expo-52-000020?logo=expo&logoColor=white)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React_Native-0.76-61DAFB?logo=react&logoColor=white)](https://reactnative.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com)

A cross-platform Expo application for creating and managing digital identity cards for students and professional or association members.

Administrators can register people, capture or select their photos, filter records, preview generated card details, edit or delete records, and export selected data to Excel.

> The interface is primarily in French.

## Features

- Email/password authentication for organizations
- Institution access using a short organization code
- Separate workflows for schools, universities, associations, and enterprises
- Student card data entry with photo capture or image selection
- Professional/member card data entry
- Grade, faculty, sex, birth date, and guardian contact fields
- Add, edit, preview, filter, and delete records
- Supabase database and storage integration
- Persistent authentication with Expo-compatible AsyncStorage
- Excel export with profile photos
- Android, iOS, and web support through Expo

## Tech stack

- **Framework:** Expo 52 / Expo Router
- **UI:** React Native 0.76 / React 18
- **Language:** TypeScript
- **Backend:** Supabase Auth, Database, and Storage
- **Navigation:** Expo Router
- **State:** React hooks and a custom authentication context
- **Files and media:** Expo Image Picker, File System, Sharing, Media Library, and XLSX
- **Build:** EAS Build

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm or Yarn
- Expo CLI via `npx`
- A Supabase project
- Android Studio, Xcode, or a modern web browser for testing

### Installation

```bash
git clone https://github.com/Modre93/MyCardsApp.git
cd MyCardsApp
npm install
```

### Configure Supabase

The app currently creates its Supabase client in `utils/supabase.ts`:

```ts
const supabaseUrl = "YOUR_SUPABASE_URL";
const supabaseAnonKey = "YOUR_SUPABASE_ANON_KEY";
```

Replace the existing project values with your own Supabase URL and anonymous key. The app expects at least:

- Supabase Auth
- A storage bucket named `files`
- Database tables for organizations, students, and professionals
- Public or authenticated access rules appropriate for your deployment

For production use, move these values into environment variables and never commit service-role credentials.

### Start development

```bash
npm start
```

Or start a platform directly:

```bash
npm run android
npm run ios
npm run web
```

The `start` script uses a development client. To open the project with Expo Go instead, run:

```bash
npx expo start
```

## Available scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the app with Expo's development client |
| `npm run android` | Run the Android app |
| `npm run ios` | Run the iOS app |
| `npm run web` | Run the web app |
| `npm test` | Run Jest tests in watch mode |
| `npm run lint` | Run Expo lint |
| `npm run reset-project` | Run the repository reset script |

## Project structure

```text
app/
├── (auth)/
│   ├── list.tsx       # Student/member list, filtering, preview, and deletion
│   └── _layout.tsx    # Protected route layout
├── index.tsx          # Organization email/password and code login
├── form.tsx           # Student registration and editing
├── proForm.tsx        # Professional/member registration and editing
├── _layout.tsx        # Root providers and global navigation
└── +not-found.tsx     # Not-found route

components/
└── StudentItem.tsx    # Reusable record row and card actions

provider/
└── AuthProvider.tsx   # Supabase auth and organization context

utils/
├── supabase.ts        # Supabase client configuration
├── download.ts        # Excel and image export
├── schools.ts         # School data helpers
└── associations.ts    # Association data helpers

assets/
├── images/            # App icons and placeholder assets
└── data/              # Static grade and organization data

react-native-dropdown-select-list/
└── Local dropdown select-list implementation used by the app
```

## Main workflows

### Organization login

Organizations sign in with an email and password. The app routes authenticated organizations to the appropriate record-management experience.

### Code-based access

A participant can enter an organization code to access the matching student or member registration form without an organization account.

### Card management

From the list screen, authorized users can:

1. View all student or member records.
2. Filter records by grade or category.
3. Preview the card layout.
4. Edit a record.
5. Delete a record and its profile photo.
6. Export record data and photos.

## EAS builds

The repository includes `eas.json` profiles for development, preview, and production builds.

```bash
npx eas build --profile development --platform android
npx eas build --profile preview --platform android
npx eas build --profile production --platform android
```

Before building, configure an Expo account and the values in `app.json`, including the package name and EAS project ID.

## Development notes

- Expo Router uses file-based routing from the `app` directory.
- Protected routes depend on the `AuthProvider` state.
- Public route content is currently written primarily in French.
- The local `react-native-dropdown-select-list` directory is part of the repository rather than only an npm dependency.
- The app stores profile images in Supabase Storage and relational data in Supabase tables.

## Contributing

1. Create a branch from `main`.
2. Keep changes focused and typed with TypeScript.
3. Test on at least one native platform and the web when relevant.
4. Run `npm run lint` before opening a pull request.
5. Do not commit Supabase credentials or private keys.

## License

No license has been declared for this repository. Copyright remains with the repository owner unless a license is added.
