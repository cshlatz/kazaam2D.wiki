### Dependencies
* .NET version must be 4.7
* Reference Kazaam DLL and MonoGame 3.7
* Requires a GameState object to be created. See GameState article for more information.
```
namespace MyGame {
    public class Game : XNAGame {
        public static void Main(string[] args) {
            XNAGame Game = new XNAGame();
            Game.GameWindow.Resolution(1024, 768);
            Game.Scene = new Scene(Game);
            PlayState play = new PlayState(Game);
            Game.Scene.States.Push(play);
            Game.Run();
        }
    }
}
```