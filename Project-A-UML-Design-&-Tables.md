[Home ](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-LukeC160694/wiki)

UML Tables and Design

| Use Case ID | Use Case Name             | Description                                           | Actors | Preconditions                         | Postconditions                                          |
|-------------|---------------------------|-------------------------------------------------------|--------|----------------------------------------|----------------------------------------------------------|
| UC1         | Add Song                  | Allows the user to add a new song to the list.        | User   | None                                   | A new song is added to the list.                         |
| UC2         | Remove Song               | Allows the user to remove a song by title.            | User   | The song must exist in the list.       | The song is removed from the list if found.              |
| UC3         | Print All Songs           | Displays all songs in the list.                       | User   | None                                   | A list of songs is displayed.                            |
| UC4         | Print Songs Over X Plays  | Displays songs that have more than X plays.           | User   | At least one song should be in the list. | Displays a filtered list of songs with play counts exceeding X. |
| UC5         | Play a Song               | Simulates playing a song, increasing play count.      | User   | The song must exist in the list.       | The play count of the song increases by one.             |
| UC6         | Exit                      | Exits the application.                                | User   | None                                   | The application closes.                                  |

Case Diagram 

<img width="528" alt="Screenshot 2025-03-10 at 11 42 41" src="https://github.com/user-attachments/assets/b6018207-80f6-4d9b-a42b-bcd5b603095c" />

Class Diagram

<img width="195" alt="- Artist String" src="https://github.com/user-attachments/assets/d94cf9d5-bc27-4d94-8301-8dbd28a5a5fa" />
