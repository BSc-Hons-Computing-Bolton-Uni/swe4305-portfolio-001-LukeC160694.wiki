[Home ](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-LukeC160694/wiki)

UML Tables and Design

| **Use Case**                  | **Actor**  | **Description**                                                         | **Precondition**                        | **Postcondition**                                      |
|-------------------------------|------------|-------------------------------------------------------------------------|-----------------------------------------|--------------------------------------------------------|
| Add Song                      | Admin      | Add a new song with artist and title                                    | None                                    | Song is added to the library                           |
| Remove Song                   | Admin      | Remove a song from the library by title                                 | Song exists in the library              | Song is removed from the library                       |
| Print All Songs               | Admin      | Display all songs in the library                                        | Songs exist in the library              | All songs are displayed                               |
| Print Songs Over X Plays      | Admin      | Display songs that have more than a specified number of plays           | Songs exist in the library              | Songs with more than X plays are displayed            |
| Play a Song                   | User       | Play a song, increasing its play count                                  | Song exists in the library              | Song is played and its play count is updated           |
| Create Playlist               | Admin      | Create a new playlist with a given name                                 | None                                    | New playlist is created                               |
| Add Song to Playlist          | Admin      | Add an existing song to a playlist                                      | Playlist and song exist                 | Song is added to the playlist                          |
| View Playlist                 | User       | View all songs in a specific playlist                                   | Playlist exists                         | Songs in the playlist are displayed                   |
| Play Song from Playlist       | User       | Play a song from a specific playlist                                    | Playlist and song exist                 | Song from playlist is played and its play count is updated |
| Exit                          | User       | Exit the application                                                    | None                                    | Application is closed                                 |

Case Diagram 

![Music Streaming System](https://github.com/user-attachments/assets/52e59ff2-e91d-4588-90bb-ae73201bf33b)


Class Diagram

![XPDFQzj04CNl-XHxgqCQw5cK415ACJXEGBwKqiD8cegbgrcpEpAueT-ziwkkqSI1NeprtloPtnDwY0o1vybL7ymNWiwXwP0PWubybeUVFfY0C41ddULp5NzPEaA0](https://github.com/user-attachments/assets/48e29509-0186-48aa-8934-ee489eefa36d)

Black Box Testing 

### 🎵 Unit Test Cases for Song & Playlist Management

| Test Case                          | Input                                                 | Expected Output                                               | Description                                                                 |
|-----------------------------------|--------------------------------------------------------|----------------------------------------------------------------|-----------------------------------------------------------------------------|
| Test Song Constructor             | Artist = Ed Sheeran, Title = Shape of You             | Song object created with artist Ed Sheeran, title Shape of You | Test the creation of a song object and correct initialisation.              |
| Test Song Play Method             | Call play() on a song                                 | Play count should increase by 1                                | Test that the play count increments when a song is played.                  |
| Test Song toString()              | Song: Artist = Ed Sheeran, Title = Shape of You       | "Artist: Ed Sheeran, Title: Shape of You, Plays: X"            | Test the toString() method to ensure it returns the expected format.        |
| Test Add Song to Playlist         | Song = Shape of You, Playlist = My Playlist           | Song added to My Playlist                                      | Test that a song is added to a specific playlist.                           |
| Test View Playlist                | Playlist: My Playlist with songs                      | List of songs in playlist displayed                            | Test that songs in the playlist are correctly displayed.                    |
| Test Play Song from Playlist      | Playlist = My Playlist, Song = Shape of You           | Song play count increased by 1, song played from playlist      | Test playing a song from a playlist and verify play count increments.       |
| Test Add Song to Song List        | New Song (Artist A, Song A)                           | Song added to the song list                                    | Test adding a song to the main song list.                                   |
| Test Remove Song from Song List   | Song title = Shape of You                             | Song Shape of You removed from song list                       | Test removing a song from the main song list by title.                      |
| Test Create Playlist              | Playlist name = My Playlist                           | New playlist created with name My Playlist                     | Test creating a new playlist.                                               |
| Test Add Song to Playlist (Invalid Song) | Playlist = My Playlist, Song = Nonexistent Song | Song not found in library message                              | Test that adding a non-existent song to a playlist displays an error.       |
| Test Add Song to Playlist (Song Exists) | Playlist = My Playlist, Song = Shape of You      | Song added to playlist message                                 | Test adding an existing song to a playlist.                                 |
| Test Print All Songs (Empty List) | No songs added                                        | No songs in the list message                                   | Test that it correctly handles an empty song list.                          |
| Test Print All Songs (Non-Empty List) | Several songs added                                 | List of all songs printed                                      | Test printing all songs in the list.                                        |
| Test Print Songs Over X Plays     | X = 500, Songs with plays 400, 600, 800               | Songs with plays > 500: Shape of You (600), Bad Guy (800)      | Test filtering and printing songs with more than X plays.                   |
| Test Remove Song (Non-Existent Song) | Song title = Nonexistent Song                       | Song not found message                                         | Test removing a non-existent song from the list.                            |
| Test Play Song (Non-Existent Song) | Song title = Nonexistent Song                        | Song not found message                                         | Test playing a non-existent song and receiving an error message.            |
| Test Play Song (Valid Song)       | Song title = Shape of You                             | Play count of Shape of You increased by 1                      | Test playing an existing song and ensuring its play count increases.        |
| Test Create Playlist (Duplicate Name) | Playlist name = My Playlist (already exists)      | Playlist not found message                                     | Test attempting to create a playlist with a duplicate name.                 |
| Test Add Song to Playlist (Playlist Not Found) | Playlist name = Nonexistent Playlist            | Playlist not found message                                     | Test adding a song to a non-existent playlist.                              |
| Test Play Song from Playlist (Not Found) | Playlist = My Playlist, Song = Nonexistent Song | Song not found in the playlist message                         | Test playing a song that is not in the playlist.                            |
| Test Create Playlist (Valid Name) | Playlist name = My Playlist                           | Playlist created and added to the playlist list                | Test creating a valid playlist.                                             |
