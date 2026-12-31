# ♕ Phase 5: Chess Pregame

- [Chess Application Overview](../chess.md)
- 🖥️ [Videos](#videos)
- [TA Tips](../../instruction/chess-tips/chess-tips.md#phase-5---pregame): A collection of common problems for this phase

#### Outcomes of this Deliverable

1. **Frame** the user's task for this phase in a way that considers their current need without consideration of technical details that might impact you.
1. **Explore** existing processes, technologies, and patterns that would enable the task defined during framing by humbling leveraging the work of others.
1. **Design** a solution to the user's task using software engineer principles and practices that support reliability and maintainability, motivated by care for future users, collaborators, and the evolution of the system over time.
1. **Build** an implementation that faithfully translate design intent into readable, testable implementations, showing diligence and integrity in the quality of code produced.
1. **Test** the implementation to validate behavior and uncover failure modes, valuing evidence, honesty, and accountability as foundations of trustworthy software.

---

In this phase of the Chess Project, you will create the initial version of your Chess client. Your client will be a terminal-based (console) program providing a simple interface for interacting with the Chess server.

You will implement all user interactions that occur outside of active gameplay. Gameplay interactions will be implemented in the next phase. This includes functionality for displaying help text, registering, logging in, listing existing games, creating new games, joining a game, observing a game, logging out, and exiting. You will also write the client code responsible for drawing the chessboard.

To implement this, you will create a `ServerFacade` class to handle sending HTTP requests to your server and receiving responses. Your client code will use these `ServerFacade` methods to interact with the server API.

## Getting Started

Complete the [Getting Started](getting-started.md) instructions before working on this phase.

## Required Functionality

In Phase 5, your client transitions between two primary interactive states: **Prelogin** and **Postlogin**. While you will render a **Gameplay UI** (the board), the user technically remains in the Postlogin state for command input.

#### User State Transitions

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'mainBkg': '#ffffff', 'lineColor': '#000000', 'primaryTextColor': '#000000', 'actorBorder': '#000000', 'participantBorder': '#000000', 'noteBorderColor': '#000000' } }}%%
flowchart TD
    Start((Start)) --> Pre[Prelogin UI]
    Pre -- Login / Register --> Post[Postlogin UI]
    Post -- Logout --> Pre
    Post -- Play / Observe --> Board[Draw Board]
    Board --> Post
    Pre -- Quit --> End((Exit))
```

### Prelogin UI

When the user first opens the Chess client, they can execute any of the Prelogin commands.

| Command      | Description                                                                                                                                                          |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Help**     | Displays text informing the user of available actions.                                                                                                               |
| **Quit**     | Exits the program.                                                                                                                                                   |
| **Login**    | Prompts the user for login credentials and calls the server login API. Upon success, the client transitions to the Postlogin UI.                                     |
| **Register** | Prompts the user for registration information and calls the server register API. Upon success, the user is logged in and the client transitions to the Postlogin UI. |

#### Example Prelogin UI

![prelogin](prelogin.png)

### Postlogin UI

After a user has registered or logged in, they can execute any of the Postlogin commands.

| Command          | Description                                                                                                                                                                                                                                                                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Help**         | Displays text informing the user of available actions.                                                                                                                                                                                                                                                                                                         |
| **Logout**       | Logs out the user via the server API and transitions the client back to the Prelogin UI.                                                                                                                                                                                                                                                                       |
| **Create Game**  | Prompts the user for a game name and calls the server create API. This creates the game on the server but does not automatically join the user to it.                                                                                                                                                                                                          |
| **List Games**   | Lists all existing games on the server. Calls the server list API and displays the games in a numbered list, including the game name and current players (excluding observers). The list numbering must start at 1 and be independent of the internal game IDs.                                                                                                |
| **Play Game**    | Allows the user to join a game by specifying the list number and their desired color. The client must map this list number back to the correct internal game ID. The board is rendered from the requested color's perspective. No requests for playing the game are made to the server. That will happen in Phase 6. The user remains in the Post Login state. |
| **Observe Game** | Allows the user to specify a game to observe using the list number. The client must map this list number back to the correct internal game ID. The board is rendered from WHITE's perspective. No requests for playing the game are made to the server. That will happen in Phase 6. The user remains in the Post Login state.                                 |

#### Example Postlogin UI

![postlogin](postlogin.png)

### Gameplay UI

While full gameplay will be implemented later, the client must currently be able to draw the initial state of a Chess board when a user joins or observes a game.

- **White Perspective:** If a user joins as the white player or as an observer, the board must be drawn from the white player's perspective. The "a1" square must be in the **bottom left** corner.

![White board](whiteBoard.png)

- **Black Perspective:** If a user joins as the black player, the board must be drawn from the black player's perspective. The "a1" square must be in the **upper right** corner.

![Black board](blackBoard.png)

#### Board Aesthetics

You may customize the look of your board as long as the information is **easily readable** and it **looks like a chessboard**.

- Use different colors for alternating squares (e.g., light/dark, white/brown).
- Per official rules, the bottom-right square (h1) and top-left square (a8) must be the "light" color. This ensures each queen begins "on her color" (white queen on a light square, black queen on a dark square).
- The border must display correct row numbers (1-8) and column letters (a-h).
- Note: In the example images above, blue letters represent black pieces and red letters represent white pieces.

### UI Requirements

Focus on user experience (UX). Present information in a way that is meaningful to a user and avoid displaying technical jargon or debugging data. Specifically, avoid:

- **JSON:** Parse JSON responses and print only the relevant information.
- **AuthTokens and Game IDs:** Keep track of these internally, but do not display them to the user. Use the numbered list for selecting games.
- **HTTP Status Codes:** Users should not see internal details like "404" or "200".
- **Stack Traces:** Never display stack traces to the user. Provide a simple, user-friendly error message explaining what went wrong without exposing internal code structures.

#### Robustness

Your client must not freeze or crash. Use try-catch blocks to handle exceptions. The program should gracefully handle bad input, including:

- Incorrect number of arguments.
- Invalid argument types (e.g., a string where a number is expected).
- Server-side errors (e.g., registering an existing username or logging in with the wrong password).

Test these scenarios thoroughly. If the program crashes or provides unhelpful output during pass-off, you may be asked to fix it and return later. Additionally, ensure that every menu state has a clear exit path so the user never gets stuck.

### Relevant Instruction Topics

- [Console UI](../../instruction/console-ui/console-ui.md): Reading keyboard input and formatting terminal output.
- [Web API](../../instruction/web-api/web-api.md#web-client): Making HTTP client requests.
- [Single Responsibility Principle](../../instruction/design-principles/design-principles.md#single-responsibility-principle): Organizing client logic into manageable units.
- [Pet Shop](../../instruction/petshop/petshop.md): An example REPL implementation.

### Tips for Using Unicode Chess Characters

If you use Unicode Chess characters, they may not render by default in some Windows consoles (especially when running from a `.jar`).

- **Windows Fix:** Go to Settings > Time & Language > Language & Region > Administrative Language Settings. On the Administrative tab, click "Change System Locale" and check the box for "Beta: Use Unicode UTF-8 for worldwide language support." This requires a reboot.
- **Alignment:** Unicode chess characters are often wider than standard characters. To align them, you can use an "em-space" (`\u2003`). The provided `EMPTY` escape sequence uses an em-space; if you use standard characters instead of Unicode pieces, you may need to replace the em-space with a regular space to maintain vertical alignment.

## ☑ Deliverable

> [!IMPORTANT]
> You are required to commit to GitHub at every minor milestone (e.g., after passing a specific test). Your commit history must clearly document your progress throughout the phase. Submissions with insufficient Git history may be rejected.

### Pass Off Tests

There are no new automated pass-off test cases for this phase.

### Unit Tests

You must write tests that assert the correctness of your `ServerFacade` class, reach at least 80% line coverage on your `ServerFacade` class, and give you confidence that the code is working correctly.

If you are unsure where to start, consider writing a positive and a negative test case for each public method.

Your tests must be located in `client/src/test/java/client/ServerFacadeTests.java`.

> [!TIP]
> The starter code in `ServerFacadeTests.java` includes logic to start and stop your server on a random port for testing. You will still need to run `ServerMain.main` manually when testing your client UI.

```java
public class ServerFacadeTests {

    private static Server server;
    static ServerFacade facade;

    @BeforeAll
    public static void init() {
        server = new Server();
        var port = server.run(0);
        System.out.println("Started test HTTP server on " + port);
        facade = new ServerFacade(port);
    }

    @AfterAll
    static void stopServer() {
        server.stop();
    }

    @Test
    public void sampleTest() {
        Assertions.assertTrue(true);
    }
}
```

#### Testing Requirements:

1. **Port Initialization:** Ensure your `ServerFacade` constructor accepts the port so it can connect to the dynamic port used by the test server.
2. **Database Cleanup:** Use a `@BeforeEach` method to clear the database before every test to ensure a clean state.
3. **Assertions**: Each test must actually assert the correctness of all the code being tested.
4. **Coverage:** Write tests that achieve at least 80% line coverage on your `ServerFacade` class, and include both successful and failure scenarios where appropriate.

Example test:

```java
@Test
void register() throws Exception {
    var authData = facade.register("player1", "password", "p1@email.com");
    assertTrue(authData.authToken().length() > 10);
    assertTrue(authData.username.equals("player1");
}
```

### Code Quality

The autograder and TAs will evaluate the quality of your source code based on this [Rubric](../../instruction/code-quality-rubric/code-quality-rubric.md).

### Pass Off, Submission, and Grading

All project tests must pass to complete this phase.

1.  Submit your code to the [auto-grading tool](https://cs240.click/).
2.  Once you pass the autograder, schedule a meeting with a TA to demonstrate your client and server functionality for final grading. See [this checklist](../../instruction/chess-tips/chess-tips.md#passoff-example-walkthrough) to get a good idea of what the TAs will be expecting to see.

#### Common Problems

Review the [Phase 5 Passoff Common Problems](../../instruction/chess-tips/chess-tips.md#passoff-frequently-encountered-problems) before your meeting to ensure your code meets all expectations.

```masteryls
{"id":"e21028f3-f5e5-413c-be2f-ee53b77d3f6b","title":"Submission Precheck","type":"multiple-choice"}
- [x] All the required functionality is complete, all of the test cases I wrote are passing, I have verified my code quality, and my GitHub commit history complies with the course requirements. I am setting aside time to meet with a TA for manual inspection of my interface.

  **Great progress on Phase 5!** A working client, passing tests, and clean code show that your user interface and server are communicating correctly. Don't forget to meet with a TA for inspection of your interface.

- [ ] I need to go back and do some more work before submitting.
  Taking time to finish well is a good choice. Phase 5 touches the client, the server facade, and your server.

  Walk through every required command in the client, including error cases such as bad input or a server that's down. Make sure your `ServerFacade` tests pass and reach 80% line coverage. Then review your code against the Code Quality Rubric and confirm your commit history.
```

### Grading Rubric

> [!NOTE]
> You can receive 4 points of extra credit by achieving 100% on the autograder and completing your in-person pass-off before the final due date.

| Category       | Criteria                                                                                                                                                                                                                   |       Points |
| :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -----------: |
| GitHub History | At least 12 GitHub commits spread evenly over the assignment period demonstrating proof of work.                                                                                                                           | Prerequisite |
| Functionality  | Program supports all required UI and server interaction functionality.                                                                                                                                                     |          100 |
| Code Quality   | Adherence to the [Code Quality Rubric](../../instruction/code-quality-rubric/code-quality-rubric.md).                                                                                                                      |           30 |
| Unit Tests     | All test cases pass<br/>Line coverage on `ServerFacade` class is at least 80%<br/>Every test case includes assertions the properly validation the code being tested.<br/>1.25 points of extra credit for 90% line coverage |           25 |
|                | **Total**                                                                                                                                                                                                                  |      **155** |

## Outcome Reflections

After you have completed this deliverable checkpoint come back and reflect upon the course outcomes and your ability to master them.

```masteryls
{"id":"939db0e5-dded-44d3-90a6-cd8e8ca21490","title":"Frame","type":"essay","gradingCriteria":"- This phase implements a CLI chess client that allows registration and game play setup as either a player or observer. The learner should identify this as the primary need framing."}
How did you frame as the user's need that you are trying to solve in this phase?
```

```masteryls
{"id":"f9237c61-b9e6-49f4-bb60-d27952c2d113","title":"Explore","type":"essay","gradingCriteria":"- Framing identified the need as providing a CLI chess client allows registration and game play setup as either a player or observer. Exploration should include how CLI programs are typically implemented and how to render a chess board using a terminal."}
What previous work and solutions did you explore in order to address the problem that you identified during framing?

```

```masteryls
{"id":"4e1a8585-e1a7-4bcc-9d73-d8f46fccf4a8","title":"Design","type":"essay","gradingCriteria":"- The design should focus on representing how the chess CLI will separate the REPL loop, client logic representing move validation and available commands, and network communication layers. Abstraction and encapsulation should be included in the design."}
What object-oriented and design principles did you consider as you converted your framing registration and game setup into a design solution? What did you do to decompose the architecture of the client into layers that honor the single responsibility principle?
```

```masteryls
{"id":"368fa787-fc08-4b5d-b1ea-3f707fe87f40","title":"Build","type":"essay"}
What went well and what did you find challenging as you implemented your CLI chess client? How well did the software engineering principles you identified during design map to the actual implementation?
```

```masteryls
{"id":"19f7601e-39e4-4014-9888-14861455ba58","title":"Test","type":"essay","gradingCriteria":"- The learner should have provided their own tests using a server facade to make requests to server using end to end testing. Manual testing should have been used to validate the proper rendering of a chess game."}
How did you test the validity of your implementation? How did this impact your confidence in your ability to satisfy the user's need.
```

## Videos

- 🎥 [Phase 5 Introduction (8:11)](https://byu.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6e2c9d2f-5a74-4b60-989e-b19a0150a134) - [[transcript]](https://github.com/user-attachments/files/17805362/CS_240_Phase_5_Chess_UI_Demo_Transcript.pdf)
- 🎥 [Read-Eval-Print-Loop (REPL) (8:11)](https://byu.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=29364420-9c98-4778-ba7a-b19a015380c7) - [[transcript]](https://github.com/user-attachments/files/17805365/CS_240_Read_Eval_Print_Loop_.REPL._Transcript.pdf)

_Note: The "Drawing the Board" video is partially outdated. You should only print the board perspective relevant to the player's color (or White for observers), not both._

- 🎥 [Drawing the Board (1:26)](https://byu.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6a77c895-f2b8-49d9-8b11-b19a0156aef8) - [[transcript]](https://github.com/user-attachments/files/17805392/CS_240_Drawing_the_Board_Transcript.pdf)
- 🎥 [Server Facade (8:49)](https://byu.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=48c546dc-bdd6-491f-88c1-b2c80118cb9f)- [transcript]
- 🎥 [Phase 5 Requirements (2:20)](https://byu.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=da07b0b6-d523-4d34-a765-b4580161b6be) - [transcript]
- 🎥 [Client HTTP (12:11)](https://byu.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=781ae49b-6284-4e1a-836b-b1930162c54b) - [[transcript]](https://github.com/user-attachments/files/17805399/CS_240_Client_HTTP_Transcript.pdf)
