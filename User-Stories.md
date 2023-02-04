# User Authentication

## Sign Up

* As an unregistered/unauthorized user, I want to be able to sign up for a ThesaRush account via a sign-up form.
  * When I've clicked on the 'Sign Up' component:
    * I would like to be able to enter a username, email, and password.
    * I would like the application to log me in once the form is successfully submitted.
      * So that I can seamlessly transition from being unregistered to using my account.
  * When I enter invalid data on the sign-up form:
    * I would like the application to notify me of my failed validations.
    * I would like the form fields to repopulate with my valid entries (except for the password fields)
      * So that I can resubmit without having to fill in every field again.

## Log in

* As a user, I want to be able to log in to the application via a log-in form.
When I've clicked on the 'Log In' component, I would like to enter my email and password as my credentials and upon submission, be authenticated and logged in if my credentials are valid.
* Upon entering invalid data I would like to be notified of which credentials were invalid and receive an error message saying which input field was invalid.

## Log Out

* As a logged in user, I want to log out via a log out button on the navigation bar from the home screen.

# Leagues

* As a user, I want to be directed to the highest ranked league upon clicking on the 'League' tab, in order to see the top ranked players.
   * I would like to see all of the players within each league that exists, along with all of their associated score data, badges, and trophies from their 'score cards' upon clicking on them.
* As a logged in user, I want to be directed to the league that I belong to upon clicking on the 'League' tab.
   * I want to be able to see all of my associated score data, badges, and trophies from my 'score card' upon clicking on it.
   * I would like to see all of the other players within my league/other leagues that exist, along with all of their associated score data, badges, and trophies from their 'score cards' upon clicking on them.
   * I would like to be able to send a challenge to another player within any league, regardless of whether or not I belong to that league.

# Challenges

* As a logged in user, I want to be able to view all of my sent/received challenges, along with challenges that are both pending and completed, from my 'Challenges' container.
   * If I have challenges pending, I would like to be notified of such through a notification bubble from both the home screen, along with my user profile.
   * I would like to intuitively know the status of a challenge, along with the time limit and score of each player. 
   * If I am the winner of a challenge, I would like to be able to claim my points and see an animated pop-up that confirms they were awarded.

# Trophies

* As a logged in user, I want to be able to view all of my trophies from within the 'User Profile' component; I would also like to see the amount of points that were awarded, along with the description, upon clicking on a trophy.
   * If I earn a trophy upon completing a game, I would like to see an animated pop-up that confirms a trophy was awarded, along with its name, from the 'Game Over' screen.
     *  Upon clicking the pop-up, I would like to be taken to my profile, so that I may view my new trophy.

# Game-Play


* As a user that is not logged in, I want to be able to play any of the game-modes available, and access all of the mechanics within the game, excluding 'Lives'.
  * I would like it to be obvious that any score data earned will not be persisted unless I create an account.
  * I would like to be able to use my keyboard to submit my input, clear my input, and undo letters that I have selected.
  * I wish to be awarded with all of the 'special tiles' and game-play enhancing mechanics for playing skillfully and submitting longer words/earning points within the game.
  * My current score should be displayed at the top of the board, so that I know how close I am to earning a 'Void Tile'.
  * The ability to navigate back to the menu by clicking on the 'ThesaRush' header should be available to me. 
* As a logged in user, I want to be able to play any of the game-modes available, and access all of the mechanics within the game, including 'Lives'.
   * I would like it to be obvious, based on the game-mode that I choose to play, what score data will be persisted on my account, and how much I can expect my points to be multiplied.
   * I wish to be awarded with all of the 'special tiles' and game-play enhancing mechanics for playing skillfully and submitting longer words/earning points within the game.
   * My current score should be displayed at the top of the board, so that I know how close I am to earning a 'Void Tile'.
   * The ability to navigate back to the menu by clicking on the 'ThesaRush' header should be available to me. 
   * Upon incurring a 'Game Over', I expect to be offered the chance to use or buy a 'Life', if I have sufficient points or lives available, and I have not already used a life during that match.