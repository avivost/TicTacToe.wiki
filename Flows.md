
#  Game Start

our `SampleScene`
contains a GameObject called `EntryPoint` that contains a script called `GameStateManager`.
![image](https://github.com/user-attachments/assets/4381776a-b655-4c0b-be75-203abb8eda92)


## GameStateManager singleton logic 

`GameStateManager` is a Singleton that's responsible to initializing the Views attachted in the editor, and controlling the general flow of the project.
```csharp
 private void Awake()
   {
      // if there is no instance, we initialize it
      if (Instance == null)
      {
         Initialize();
      }
      // if this instance is not the original, we destroy it
      else if (Instance != this)
      {
         Destroy(gameObject);
      }
   }
```

The code above turns this `MonoBehaviour` class into a Singleton, ensuring only one instance of the class exists at any time.

### Background: Singleton with `MonoBehaviour`

Unlike standard C# classes, `MonoBehaviour` does not allow us to control the creation and initialization flow via constructors. Instead, the flow for a `MonoBehaviour` class attached to a GameObject in a scene is as follows:

1. The scene loads.
2. The GameObject is created.
3. The attached `MonoBehaviour` script instance is created.
4. `Awake` is called.
5. `Start` is called.

### Ensuring a Single Instance

To guarantee only one active instance of the `EntryPoint` script exists, we use the Singleton pattern in `Awake`. Here’s how the code works:

- If `Instance` has not been initialized, this `Awake` call will set it up and initialize the manager.
- If `Instance` is already set but not the current instance, it means an extra instance was created somehow. In this case, we destroy the duplicate to maintain a single active instance.

This code provides robust control over the `MonoBehaviour` lifecycle, ensuring only one instance of `GameStateManager` can operate at a time in the game.



# Placing a Marker On the board
The way we place a marker on the board depends a bit on the view, but as most of the logic is in the controller, it should be relatively the same,
In this flow I will focus on the `TextBoardView` flow.
this is the besic mvc flow we follow (lecture number 9, slide 12) :
![image](https://github.com/user-attachments/assets/f8c225c0-8960-4e3d-a0b2-e05091ec612c)

and this is the flow in our code
![image](https://github.com/user-attachments/assets/bd5f93b0-ce02-4d3d-bf1e-1c166c2fa4d9)


- The flow begins in the view layer, which uses the base abstract view class (`BaseBoardView`) to manage the request process.
- The coordinates are obtained through `TextBoardView.TryGetPlayerInputInternal` and then returned to `BaseBoardView.GetPlayerInput`.
- `BaseBoardView.GetPlayerInput` then calls the Controller, which manipulates the model and triggers a view re-draw.
- Importantly, the implementation details are entirely abstracted from the view layer. This design allows us to refactor the controller logic or modify the model without affecting the view logic.
- Additionally, since all layers rely on abstractions rather than concrete implementations (following the *Dependency Inversion* principle from *SOLID*), we can replace any part of the game, such as the controller or view, without breaking other components.






