### Dependencies
* .NET version must be 4.7
* Reference Kazaam DLL and MonoGame 3.7
```
using Kazaam;

public class Game : XNAGame {
    public static void Main(string[] args) {
        XNAGame Game = new XNAGame();
        Game.GameWindow.Resolution(1024, 768);
        Game.Scene = new Scene(Game);
        Game.Scene.Initialize();
        Game.Run();
    }
}
```