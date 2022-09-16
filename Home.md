Welcome to TuneNimbus(SoundCloud clone) Wiki!

<img src=https://i.imgur.com/OHysOUL.png>

### Database Schema
![Database Schema Image](https://user-images.githubusercontent.com/106983091/190703636-1092c5ed-f977-4fe4-b8ad-2a981e4eac64.png)


### API Documentation
[API Documentation Link](https://github.com/jakezmat/API-Project/wiki/API-Documentation)

### Feature List
- Feature: Songs CRUD - Required 1st feature with Full CRUD
- Feature: Playlists

### Redux State Shape
```
store = {
  session: {},
  songs: {
    allSongs: {
      [songId]: {
        songData,
      },
      optionalOrderedList: [],
    },
    singleSong: {
      songData,
      Artist: {
        artistData,
      },
      // Not a required feature for first 2 CRUD features
      Album: {},
    },
  },
};
```