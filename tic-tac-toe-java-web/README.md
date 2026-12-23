# Tic-Tac-Toe — Java Web Project

A two-player Tic-Tac-Toe project with a Java 17 + Spring Boot REST API backend and a GitHub Pages-compatible browser version.

## Public website (GitHub Pages)

The repository-root `index.html` is a standalone HTML/CSS/JavaScript edition. It runs entirely in the browser, so GitHub Pages can host it without a Java server, Render, or `localhost`.

After enabling GitHub Pages, the expected URL for this repository is:

`https://gowreddyshankarreddy08-a11y.github.io/tic-tac-toe-java/`

### Enable GitHub Pages

1. Push this project to the public GitHub repository `tic-tac-toe-java`.
2. Open the repository on GitHub and select **Settings**.
3. Select **Pages** in the left sidebar.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for the Pages deployment to finish. Open the URL shown in Settings → Pages.

The Pages edition is a browser-only two-player game. It includes move validation, alternating turns, win/draw detection, new-game functionality, and a score counter. Its score is kept in the current page session and is not stored in a database.

## Java Spring Boot backend

The original Java backend source remains in `src/main/java`. It exposes these REST endpoints:

- `GET /api/game` — retrieve the current game state.
- `POST /api/game/move/{position}` — submit a move (positions 0–8).
- `POST /api/game/reset` — reset the game.

The Spring Boot version can be run separately on a computer with Java 17+ and Maven 3.6+:

```bash
mvn spring-boot:run
```

Then open `http://localhost:8080`. This local Spring Boot run is separate from the public GitHub Pages website.

## Technologies

- Java 17
- Spring Boot
- REST API
- HTML5, CSS3, JavaScript
- Maven
- Git and GitHub
- GitHub Pages (static website hosting)
- Dockerfile included for optional container-based hosting

## Project structure

```text
tic-tac-toe-java-web/
├── index.html                 # Public GitHub Pages game
├── .nojekyll                  # GitHub Pages configuration helper
├── pom.xml                    # Maven project configuration
├── Dockerfile                 # Optional container deployment
├── src/main/java/com/example/tictactoe/
│   ├── TicTacToeApplication.java
│   └── GameController.java
└── src/main/resources/
    ├── application.properties
    └── static/index.html      # Spring Boot frontend
```
