## General
The client class mostly holds a streamreader/writer, so the server can send string to it, and it can respond according (if string == 'something').
- The different input that the client gives (streamwriter.writeline) is dependant on which string it received from the server.
- Also, it holds a while loop while in the lobby, and a while loop while it's in the game