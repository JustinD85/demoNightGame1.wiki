# How to use Game Class:
## Define it
``` javascript 
const game = new Game();
``` 

## Create *Two* Players:
``` javascript 
game.createPlayer('duy','mage',true);
game.createPlayer('gabe','warrior');
```
 *Names, classes and if they are player1 should come from the DOM!*

## Start the Game!
``` javascript
game.init(updateDOM);//updateDOM is the callback function here!

//The callback!
updateDOM(playersInJsonFormat){
const playerArray = JSON.parse(playersInJsonFormat);
//Do awesome stuff with playerArray
}
```
* I will give you updated stats in the callback function for you to update the DOM with and any other logic you need! 
* Currently, all callbacks will return a stringified array of two player objects that have been updated based on what method you called.
* Treat the callback like you are getting data from localStorage. 
* You will need to JSON.parse it before you can use it.
## _FIGHT!_
``` javascript
normalAttack(attacker, attackee, callback);
```
***
# WTF is a callback?!?
#### A callback is a function you define that must take in a certain kind of parameter. In the case of these callbacks, they all return a stringified version of this: ``` [{ class Player1},{class Player2}]```
See the ```class Player``` wiki for its exposed methods.
***
# How do I use the callback though?
Think of the forEach array prototype method: 
``` javascript
    someArray.forEach(function(eachElement, index){
        console.log(eachElement, index);
    });
```
That function above is the callback. So if I were to provide you with a definition of forEach it would look like this:
``` javascript
    someArray.forEach(callback);

function callback(eachElement, index){
    //Do awesome stuff with eachElement and index
}
```
