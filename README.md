# nano-icons ghost-glyph repro

Minimal React Native repro for a `react-native-nano-icons` rendering bug:
ghost glyphs from previously rendered icons stay painted on recycled views
when a `FlatList` mixes inline-in-`<Text>` and standalone icon usage.

## Run (iOS)

```sh
npm install
cd ios && bundle install && bundle exec pod install && cd ..

npx react-native start &
npx react-native run-ios
```

In the app, tap **Start auto-scroll**. The bug appears immediately as
duplicate/stale glyphs over the scrolling list.
