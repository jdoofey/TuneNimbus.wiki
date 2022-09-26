Welcome to TuneNimbus(SoundCloud clone) Wiki!

### API Documentation
[API Documentation Link](https://github.com/jakezmat/API-Project/wiki/API-Documentation)


### Database Schema
![Database Schema Image](https://user-images.githubusercontent.com/106983091/190703636-1092c5ed-f977-4fe4-b8ad-2a981e4eac64.png)


### Feature List
#### User Authentication
- New users can create an account with a username, email address, and password. Upon submission of the signup form with invalid data, users will be informed about the validation(s) they failed to pass.
- New users without an account can log in as demo users.
- Existing users can log in to their accounts and check their uploaded songs.
- Only logged-in users can access certain features, such as uploading songs and creating playlists.
#### Audioplayer
- Persisting audio is key on any music-playing platform. Any user can listen to songs that continue playing as the user explores the website.
#### Songs
- Songs are one of the most important aspects of a music-sharing platform. 
- Logged-in users are able to upload, edit, and delete songs.
- On the All Music page, users can view all the songs that exist throughout the site and listen to the songs on the audio-player.
- On the Current Songs page, logged-in users can view all the songs that they have uploaded.
- Logged-in users can click on song cards to view each song's details.
#### Playlists
- Users are able to create playlists to store an organization of songs.
- Users are able to add songs to these playlists.
- Users can delete playlists
### Redux State Shape
```
store = {
  session: {},
  songs: {
    allSongs: {
      [songId]: {
        songData,
      },
    },
    singleSong: {
      songData,
      Artist: {
        artistData,
      },
    },
  },
  playlists: {},
 
```