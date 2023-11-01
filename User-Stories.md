## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* While logged out the home page features a log in button and a sign up button with some artists and albums displayed.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form and redirect to the home page.
    * Upon login the home page removes the log in and sign up button and replaces with a user button and also shows a section of my playlists and shows my playlists in the sidebar.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Homepage

* As a logged out user, on the homepage I see a nav bar that is available at the top of every page with the site logo that redirects me to home as well as two buttons to log in or sign up.
* The home page displays the most recent decks created that take me to their detail page upon click.
* Upon logging in I can see the log in and sign up dissapear and be replaced by a user profile button that gives me my user information and the option to log out as well as a button to create a new deck that opens a modal.

## Decks

### Create a deck

* I can create a deck as logged in user by clicking the create a deck button in the navbar. This opens a modal with a form to allow me to input the name of my deck, description for my deck, and the name of my commander. I also see a submit button. Upon submission I am redirected to my deck details page. Here I can see my commander was automatically added as my first card in my deck. 
* If any of my data is invalid I will receive appropiate error messages upon submission including if the commander I put was not a valid commander.

### Get deck details

* I can get the details about a deck by clicking on one from the home page or I will be redirected after creating one.
* At any deck details page I can see the username of the deck creator, name of the deck, description, and the image for the deck which is automatically the commander of the deck. All of this info is displayed in a bar at the top of the page below the navbar.
* Below this there is images of cards that have been added to the deck sorted by type. A section on the left will be an enlarged card to view the details of a card. This will automatically be the commander until you hover over another card in the deck. This element is absolutely positioned as you scroll through your cards to more easily view the details. 
* Another element that is absolutely positioned is the bottom footer bar that gives you additional stats about your deck such as legality of your commander deck and how many cards are in the deck.
* Below all of the cards you can view and create comments for the deck. 
* When viewing a deck that you own you have additional options on the detail page. You will see a new button that gives you the option to edit or delete your deck in the top bar where you see the name of the deck. You will also see a search feature to type in names of cards to add to your deck. You can also see an icon on each card in your deck with an option to remove the card from your deck. 

### Update deck
* You can update the details of your deck as a deck owner by clicking the update deck option in the drop down in the top nav bar. Here you can change your commander, deck name, and description. 
* You can also update your deck by adding and deleting cards from your deck with the search function and trash icon on a card in your deck.

### Delete deck
* You can delete your deck as a deck owner by clicking the delete deck option in the drop down in the top nav bar. This will open a modal asking you to confirm the deletion of your deck. Upon deletion you will be redirected to the home page. 

## Comments

### Get comments for a deck by id
* Comments for a deck can be viewed on a decks id page by scrolling to the bottom under all the cards. Here you can see the amount of comments a deck has as well as each comment. Each comment will show which username of the commenter as well as the message. 

### Create a comment
* You can create a comment for a deck on the id page for the deck at the bottom under all of the comments. Here you will see an option to add a comment which is simply a text input and a submit button. Upon submission of a valid comment (not empty) your comment will appear above the create form and the amount of comments will update. 

### Update a comment
* When viewing a comment on a decks id page that you own you will see a button next to your name that opens a drop down. One of the options will be update comment. Upon clicking you can edit the message of your comment and then confirm the edit. This will all be done in place wherever your comment is on the page.

### Delete a comment
* When viewing a comment on a decks id page that you own you will see a button next to your name that opens a drop down. One of the options will be delete comment. Upon click a modal will open asking you to confirm the deletion. Upon deletion the comment section will live update and you will stay on the decks page. 