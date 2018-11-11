# Welcome to the demoNightGame wiki!
This is where we could document our code for others to use.
## Classes available in Controller.js file:
``` javascript 
class Game{
createPlayer(inName,inClass,isPlayerOne);
init(callback);//See note1
normalAttack(aPlayer,aPlayer,callback);//See note1
}
```
note1: 
* This callback will always be a function that YOU define that will accept a stringified version of an array with two player objects inside.
* Treat the callback like you are getting data from localStorage.
* So you will need to JSON.parse it before you can use it.
