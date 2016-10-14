# AutoPlay Scenario
In AutoPlay, the chess engine plays against itself. AutoPlay is an excellent and
easy way to test that the downloaded and built software works.
If the rqt_chess ROS node is running,
then the user can visually monitor the progress of the game.

### Key
* Green edges are TCP/IP connections for ROS messages, services, and actions.
* Blue edges are logical connections for ASCII messages sent between the
chess_server and the GNU chess engine. The logical connections are multiplexed
over a bidirectional pipe. 
* The ce0 or ce1 vertices are the logical interfaces for
white/black and black/white players.
* Black edges are other actions.
* SAN is Standard Algebraic Notion, a method to specify chess moves.

## Connection Graph
[![Scenario][scenario]][scenario]

When AutoPlay is initiated, the chess_server node drives the chess engine to
alternate making moves between white and black.

## Event Sequence
[![PingPong][pingpong]][pingpong]

The event diagram above shows the sequnce of events to make one chess move
(2 plies). The seqence repeats until <em>n</em> moves are made or until
the end of the game.

1. Start AutoPlay by sending the AutoPlay request.
2. Send "go" to the chess engine to generate white's move.
3. Delay for <em>delay</em> seconds. This parameter is defined in the 
AutoPlay message.
4. Receive the "<em>SAN</em>" move for white.
5. Publish the ChessMove message for all subscribers.
6. Send "go" to the chess engine to generate black's move.
7. See 3.
8. Receive the "<em>SAN</em>" move for black.
8. See 5.


<!-- references -->
[scenario]: https://github.com/roadnarrows-robotics/chess_engine/wiki/images/ScenarioCeCe.png
[pingpong]: https://github.com/roadnarrows-robotics/chess_engine/wiki/images/PingPongCeCeDiagram.png

