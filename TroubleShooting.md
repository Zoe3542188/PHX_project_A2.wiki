TroubleShooting for our project
***
1. bundling failed: Error: Unable to resolve module /../react-transform-hmr/ lib/ index.js
check these two solutions:
- [facebook/react-native#21530 ](https://github.com/facebook/react-native/issues/21530#issuecomment-427577349)
- [facebook/react-native#17685](https://github.com/facebook/react-native/issues/17685#issuecomment-394353753)
***
2. ":CFBundleIdentifier", Does Not Exist
- do `react-native upgrade` before `react-native run-ios`
***
3. For react-native after 5.7.0, when doing `react-native-git-upgrade`:Error: Couldn't find preset "module:metro-react-native-babel-preset"
- [modify .babelrc](https://github.com/facebook/react-native/issues/21241#issuecomment-427249878)
***
4. [V2] Build error in Xcode 10 "Multiple commands produce..." #3608
[issue](https://github.com/wix/react-native-navigation/issues/3608)