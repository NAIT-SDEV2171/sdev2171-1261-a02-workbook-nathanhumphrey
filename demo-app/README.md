# Installing Additional Plugins

Sometimes, when you attempt to install a new plugin or package for your project, you will run into peer dependency resolution issues that will prevent the install. In those cases, you may use the `--legacy-peer-deps` flag to go through with the install.

For an example, attempt to install the `expo-image-picker` package:

```sh
npx expo install expo-image-picker
```

You will likely receive a dependency issue.

To install packages and avoid older dependencies causing issues, run the following commands:

1. Remove `node_modules` and `package-lock.json`, then install using `--legacy-peer-deps` so `npm` completes installation despite the `react-dom` / `worklets` peer mismatch:

```sh
rm -rf node_modules package-lock.json && npm install --legacy-peer-deps
```

2. Generate the Android native project with the `expo-image-picker` config plugin applied and launch directly on your Android emulator or connected device:

```sh
npx expo prebuild --platform android --clean && npx expo run:android
```

If you know that there will be an issue installing the package, you can add the `--legacy-peer-deps` flag to the initial expo install command, too:

```sh
npx expo install expo-image-picker "--" --include=dev --legacy-peer-deps
```

# Unit Testing

To get started with unit testing, follow the instructions found at https://docs.expo.dev/develop/unit-testing/. Now, even if you do this, you will still likely be missing some packages and configuration (depending on your SDK version).

For SDKv57, you will need to do the following:

1. Install the necessary packages

```sh
npx expo install jest-expo jest "--" --include=dev --legacy-peer-deps
```

For the testing library, SDKv57 works with version 13, not 14

```sh
npx expo install @testing-library/react-native@^13.3.3 "--" --include=dev --legacy-peer-deps
```

One package that is not mentioned is the `@react-native/jest-preset` requirement. You will need the version that matches your current react-native install (e.g., 0.86.3).

```sh
npm install --include=dev @react-native/jest-preset@^0.86.3
```

Once you have all these installed, update package.json to support running your unit tests. Add a script to run your tests and config the jest-expo preset:

```json
...
"scripts": {
    "start": "expo start",
    "android:dev": "expo run:android",
    "android": "expo run:android",
    "ios": "expo run:ios",
    "web": "expo start --web",
    "test": "jest --watchAll"
  },
  "private": true,
  "jest": {
    "preset": "jest-expo"
  }
}
```

Create your `__tests__` directory at the root of your project and create a home screen test file:

```jsx
// home-screen-test.jsx
import { render } from '@testing-library/react-native';

import HomeScreen from '../src/app/index';

describe('<HomeScreen />', () => {
  test('Text renders correctly on HomeScreen', async () => {
    const { getByText } = await render(<HomeScreen />);

    getByText('Details Page');
  });
});
```

> You can learn more about the query API here: https://oss.callstack.com/react-native-testing-library/docs/api/queries

Run your test on the CLI:

```sh
npm test
```

## Snapshot Testing

You can also run snapshot tests instead of running the app and testing manually for component UI changes.

Create `__tests__/components/NavLink.test.jsx`

```jsx
import { render } from '@testing-library/react-native';

import NavLink from '../../src/components/NavButton';

describe('<NavLink />', () => {
  test('NavLink renders correctly', async () => {
    const tree = (await render(<NavLink>Some Page</NavLink>)).toJSON();

    expect(tree).toMatchSnapshot();
  });
});
```

This test will result in a `__snapshots__` directory being created, which contains a textual description of the UI for the component rendered. You can read more about snapshot testing at https://jestjs.io/docs/snapshot-testing.
