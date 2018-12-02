In addition to the general white-box techniques that where used for all the classes (i.e 
evosuite: genetic algorithm search based technique, branch coverage and condition coverage) we also used black box testing tecniques. 

## Black Box techniques 
### Exploratory testing
Another testing technique that was used in out project is black box testing. Our black box unit testing approach focused on the functionality of the AI class to ensure that it  behaved properly and satisfied a defined specification or use case.  In the case of our project we used exploratory testing as the requirements and specifications of the project were incomplete and we also wanted to verify if some conditions would be covered in the game. We believed it was a suitable approach as our tester was knowledgeable about the product and the implementation of the game. Using exploratory testing enhanced the overall coverage  and predictability of our unit testing effort.


##### Use case :  Update game score 
##### Actors: User 
##### Precondition: Game has started and it is user's turn 
##### Main Scenario:
1.User plays  a move 
2.System validate move and requests user for approval
3.User approves move
4. System displays move  on game board as well as updated score

##### Alternatives 
3.a User cancels move
4.a System displays Unchanged score 
     
##### Post conditions: (main) : Game score is updated
##### Post conditions: (alternatives) : Game score is not update 

### Scenarios implemented 
![Test](https://github.com/bmbodj/DummyProject1/blob/master/SystemAndAcceptance.png)

#### System Test
By using robotium we were able to test the  following functionalities
 -Proper setting up of the UI
-Updating the game score

##### Test Results
All of our tests have successfully passed

![Test](https://github.com/bmbodj/DummyProject1/blob/master/SystemTest.png)
#### Acceptance tests
By using Espresso automated recorder we tested the following scenarios
 
#### Scenario 1:Update Game score 
The first scenario is the main scenario that was mentioned  in the use case.
 
#### Scenario 2:Update Game score
The second scenario is an alternative scenario  were multiple moves are done and the update score is properly works.
 It also captures  an aspect of the game rules ->"My score is : addition of the squares of the pieces I placed".
 #### Scenario 3:Update Game score 
The third scenario is an alternative scenario that aims to capture 
#### Example using espresso for acceptance test
![Test](https://github.com/bmbodj/DummyProject1/blob/master/AcceptanceTest.png)
