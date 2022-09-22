Welcome to TuneNimbus(SoundCloud clone) Wiki!

### API Documentation
[API Documentation Link](https://github.com/jakezmat/API-Project/wiki/API-Documentation)


### Database Schema
![Database Schema Image](https://user-images.githubusercontent.com/106983091/190703636-1092c5ed-f977-4fe4-b8ad-2a981e4eac64.png)


### Feature List
Feature: Songs CRUD - Required 1st feature with Full CRUD
- New users can create an account with a username, email address, and password. Upon submission of the signup form with invalid data, users will be informed about the validation(s) they failed to pass.
Feature: Playlists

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
  playlists: {
    allPlaylists: {
      [playlistId] : {
        playlistData
      },
      optionalOrderedList: [],
    },
    singlePlaylist: {
      playlistData,
      Songs : {
        songsData
      }
    }
  },
  // some slice of state to keep track of the song being played
  // and to keep track of playlist/album for continuous play.
  songPlayer: {
    currentSong: { songData }
    currentPlaylist: {
      playlistData,
      Songs : {
        songsData
      }
    }
  },
};
```