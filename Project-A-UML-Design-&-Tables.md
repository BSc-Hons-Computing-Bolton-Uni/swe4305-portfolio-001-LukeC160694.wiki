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


