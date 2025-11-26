# React Native To-Do List App

A simple, functional To-Do list application built with React Native and Expo.

## Features

✅ **Add Tasks** - Create new tasks with a simple text input  
✅ **Mark Complete** - Toggle tasks as completed/incomplete  
✅ **Delete Tasks** - Remove tasks with confirmation  
✅ **Persistent Storage** - Tasks are saved locally using AsyncStorage  
✅ **Progress Tracking** - See how many tasks are completed  
✅ **Clean UI** - Simple and intuitive user interface  

## Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **Expo CLI** (`npm install -g expo-cli`)

## Installation

### 1. Clone or Navigate to the Project

```bash
cd easy-app
```

### 2. Install Dependencies

```bash
npm install
```

Or if you're using yarn:

```bash
yarn install
```

### 3. Install Required Packages

The following packages should already be installed, but if not, run:

```bash
npx expo install react-native-screens react-native-safe-area-context
npm install @react-native-async-storage/async-storage
```

## Running the App

### Start Expo Development Server

```bash
npx expo start
```

### Run on Device or Simulator

After running `npx expo start`, you'll see options to:

- **Android Emulator**: Press `a`
- **iOS Simulator**: Press `i` (Mac only)
- **Web Browser**: Press `w`
- **Expo Go App**: Scan the QR code with your phone using the Expo Go app

## Project Structure

```
easy-app/
├── src/
│   ├── screens/
│   │   └── Home.js          # Main home screen with task list
│   └── components/
│       └── TaskItem.js      # Individual task item component
├── app/
│   └── index.tsx            # Entry point
├── package.json
└── README.md
```

## How to Use

1. **Add a Task**: Type in the input field and press the `+` button or hit Enter
2. **Complete a Task**: Tap the checkbox to mark a task as complete
3. **Delete a Task**: Tap the `✕` button to delete a task (confirmation required)
4. **View Progress**: Check the subtitle to see how many tasks are completed

## Key Technologies

- **React Native** - Cross-platform mobile app framework
- **Expo** - Managed React Native framework
- **AsyncStorage** - Local data persistence
- **React Hooks** - State management with `useState` and `useEffect`

## Code Quality

- ✅ Modular component structure
- ✅ Clear separation of concerns (screens and components)
- ✅ Proper error handling
- ✅ Comments and readable code
- ✅ Responsive design

## Assignment Checklist

- ✅ Can add tasks
- ✅ Can toggle tasks as complete/incomplete
- ✅ Can delete tasks
- ✅ UI updates correctly
- ✅ Local persistence with AsyncStorage
- ✅ Clean folder structure
- ✅ Mobile-first responsive design

## Troubleshooting

### App won't start

- Clear cache: `npx expo start --clear`
- Reinstall dependencies: `rm -rf node_modules ; npm install`

### AsyncStorage not working

- Ensure `@react-native-async-storage/async-storage` is installed
- Run `npx expo install @react-native-async-storage/async-storage`

### Module not found errors

- Verify all files are in the correct paths
- Run `npm install` to ensure all dependencies are installed

## Version Information

- **Expo**: Latest version (check with `npx expo --version`)
- **React Native**: Compatible with latest Expo managed workflow
- **Node.js**: v14+

## License

This is an assignment project for educational purposes.
