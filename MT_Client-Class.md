## General
The client class mostly holds a streamreader/writer, so the server can send string to it, and it can respond accordingly (if string == 'something').
- The different input that the client gives (streamwriter.writeline) is dependent on which string it received from the server.
- Also, it holds a while loop while in the lobby, and a while loop while it's in the game
- While player is in the game, client is sending required input to the server (choose a target, change your number which other players need to guess, guess other players number) and server analyzes this data.