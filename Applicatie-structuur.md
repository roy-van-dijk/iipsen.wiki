# Applicatie structuur
## Inleiding
Om de structuur van de Splendor MVC RMI applicatie beter te begrijpen, volgt hier een beknopte beschrijving van de gebruikte technieken en de gewenste splitsing van verantwoordelijkheden die ten grondslag liggen aan de applicatie.


## MVC
De Splendor applicatie gebruikt, zoals verplicht,  om de verantwoordelijkheden te scheiden. Als basis wordt grotendeels de MVC variant aangehouden [zoals beschreven door John Munsch (Feb 17, 2009) op StackOverflow.](https://stackoverflow.com/questions/555283/how-can-you-organize-the-code-for-a-game-to-fit-the-mvc-pattern)
De volledige beschrijving door John Munsch is hieronder te vinden.

De MVC hoofdpunten van onze applicatie zijn:
* Het spel zelf moet UI agnostisch zijn. Dus de views/controller __zouden vervangen kunnen worden__ zonder dat de regels van het spel overtreden worden. Dit maakt het ook makkelijker te testen.
* Alle spelregels en spellogica behoren dus tot de models.
* De models updaten de views via het _observer pattern_.
* De views zijn vooral dom en renderen de gegevens van het model indien het model veranderd is.
* De controllers zijn dun en roepen methodes aan op de models als gevolg van een UI actie. 

John Munsch's beschrijving van MVC:
> It might help you to think of the Model as a kind of game API. What would your game be reduced to if there were no UI at all for the game ordained from the beginning? You mention that what you have in mind is an RPG, so in this case you can imagine having the player character, his/her inventory, spells, abilities, NPCs, and even things like the map and combat rules all being part of the model. It is like the rules and pieces of Monopoly without the specifics of how the final game displays that or how the user is going to interact with it. It is like Quake as an abstract set of 3D objects moving through a level with things like intersection and collision calculated but no rendering, shadows, or sound effects.

>By putting all of those into the model the game itself is now UI agnostic. It could be hooked to an ASCII text interface like Rogue games have, or a command line UI akin to Zork, or a web based, or 3D UI. Some of those UIs might be a terrible fit depending upon the game mechanics, but they would all be possible.

>The View layer is the UI dependent layer. It reflects the specific choice of UI you went with and will be very much dedicated to that technology. It might be responsible for reading the state of the model and drawing it in 3D, ASCII, or images and HTML for a web page. It is also responsible for displaying any control mechanisms the player needs to use to interact with the game.

>The Controller layer is the glue between the two. It should never have any of the actual game logic in it, nor should it be responsible for driving the View layer. Instead it should translate actions taken in the View layer (clicking on buttons, clicking on areas of the screen, joystick actions, whatever) into actions taken on the model. For example, dropping an item, attacking an NPC, whatever. It is also responsible for gathering up data and doing any conversion or processing to make it easier for the View layer to display it.

>Now, the way I've described it above is as though there is a very distinct event sequence driving the game that is probably only really appropriate for a web game. That's because that's what I've spent my time on lately. In a game which is not driven by a user's request and a server's response like the web (e.g. a game running on the user's machine) you would probably want to make sure that the Model layer implemented the Observer pattern well. For example, if actions take place in the Model because time is passing then you might not want to have the View layer constantly polling the Model for updates. Instead by using the Observer pattern the Model could notify any observers of changes to Model objects as they happen. That could in turn be used to prompt immediate update to the View to reflect the change.

>Then if 60 seconds passing resulted in some repairs happening for the player's base, the base could effect the repairs and immediately notify any Observers attached to it that the base has updated. The View could be attached as an Observer and note that it needs to re-display the base because its state has changed. The notification itself might have included enough information to update the View or it might have to turn around and consult the model in order to update, but the result will be the same.

***

### Klassen Hiërarchie
De Splendor applicatie is opgebouwd uit verschillende lagen. _Models, views, controllers, services en utilities_. Er zijn relatief weinig controllers, services en utilities, Er bestaan echter wel veel verschillende models en views.
Deze models en views zijn hiërarchisch opgebouwd. 
Een voorbeeld vanuit de models: _(Voor leesbaarheid worden hier de interface namen ipv implementatie klassen namen gebruikt)_

    Lobby heeft een Game en spelers. Game heeft een PlayingField en spelers. PlayingField heeft CardRows, nobelen en tokens. Een CardRow heeft een CardDeck en Cards.

Voor de views:

    LobbyView schakelt om naar GameView. GameView heeft een PlayingFieldView. PlayingFieldView heeft CardRowViews. Een CardRowView heeft een CardDeckView en FrontCardViews


Elke view registreert zich als observer bij zijn respectievelijk model en update wanneer de model veranderd is.

Wanneer een view zich registreert als observer, zal de model via het observer pattern gelijk bij alle observers, __inclusief de net-geregistreerde observer__, de _modelChanged()_ method aanroepen.

Dus wanneer een view wordt opgebouwd, __moet deze nog geen informatie van het model renderen. Dit gebeurt pas bij het updaten van de view na de eerste _modelChanged()___.

***

## RMI
De Splendor applicatie gebruikt Java Remote Method Invocation (RMI) voor netwerktoegang, zoals verplicht. Hier volgt een gedetailleerde beschrijving van RMI en daarna een paar aandachtspunten van RMI gebruik binnen onze applicatie.

### Aanmaken van een lobby
RMI wordt voor het eerst toegepast zodra (1) een gebruiker een lobby IP heeft ingevuld en op Join heeft gedrukt of (2) een gebruiker op Host game heeft gedrukt. 
In het laatste geval zal de gebruiker eerst een GameImpl object aanmaken of laden vanuit de savegame. Dit bevat het speelveld met alle kaarten, nobelen, enzov.
Daarna zal hij een LobbyImpl object aanmaken wat gebruikt zal worden om andere spelers te laten verbinden en hun plaatsen te selecteren.

Vervolgens zal een RMI registry(server) gecreëerd worden op port 1099 en wordt LobbyImpl daaraan toegevoegd. Omdat LobbyImpl overerft van __UnicastRemoteObject__ (en het Lobby interface implementeert), zal deze zichzelf automatisch exporteren als een 'skeleton' zodra hij verbonden wordt aan een RMI registry.
Zodra de LobbyImpl skeleton gelinked is aan de registry met als unieke string "Lobby", kan deze door clients opgevraagd worden via een lookup met dezelfde string "Lobby".

### Joinen van een lobby
Om te verbinden met een lobby moet een gebruiker een naam en een host IP invullen. Het IP wordt dan gebruikt om de host te benaderen, waarna er wordt gevraagd om zijn RMI registry, dit alles via _LocateRegistry.getRegistry(hostIP)_.
Indien er een RMI registry draaiend is op de host, zal deze toegankelijk worden voor de gebruiker (vanaf nu client genoemd).

De client vraagt via _registry.lookup("Lobby")_ aan de server RMI registry om de skeleton van LobbyImpl. Dit geeft echter een __Lobby__ proxy terug aan de client. Een proxy representeert een object maar op een andere wijze. In dit geval representeert de Lobby proxy de LobbyImpl op de server. __Elke functie die wordt aangeroepen op de Lobby proxy zal worden doorgestuurd naar de LobbyImpl op de server (als apart network request).__

Nadat de client een Lobby proxy heeft ontvangen van de host, zal hij deze gebruiken om lokaal een LobbyController en een LobbyView aan te maken. Daarna zal hij zijn ingevulde naam en de gemaakte LobbyView_(LobbyObserver)_ meegeven aan lobbyController.connectPlayer. Deze roept een createPlayer() methode op de server's LobbyImpl aan die de naam en LobbyObserver aan elkaar koppelt en opslaat.

Hierna update de LobbyImpl zijn LobbyObserver's, dit houdt in dat de _modelChanged()_ functie wordt aangeroepen voor elke verbonden LobbyObserver (dit zijn LobbyViews in dit geval). 
_modelChanged()_ zorgt er dus voor dat een LobbyView UI geupdate wordt, waarin de LobbyView nieuwe gegevens vraagt aan de Lobby proxy. 
Een voorbeeld van nieuwe gegevens die tijdens _updateUI()_ door de LobbyView opgevraagd worden is bijvoorbeeld een lijst van verbonden spelers. De LobbyView gebruikt deze lijst om de lijst van spelers te renderen. 
Zo kunnen alle clients elkaar zien in de lobby.

### Aandachtspunten

* Elk object dat gedeeld wordt (over het netwerk naar een client toe verstuurd wordt) moet van __UnicastRemoteObject__ overerven __EN__ een interface hebben wat van __Remote__ overeft.
* Elke functie die op afstand kan uitgevoerd worden __MOET__ een __RemoteException__ throwen.
* Alle RemoteExceptions worden indien mogelijk uiteindelijk gecatched in een view m.u.v. _notifyObservers()_ functies.
* Er is slechts 1 handmatige (lookup) binding in de registry (namelijk "Lobby").
* Om een RMI server te sluiten (op de server zelf!) gebruik je _UnicastRemoteObject.unexportObject(this.registry, true);_ waarbij registry een verwijzing is naar dezelfde registry die 
de huidige RMI registry heeft gemaakt (Let op: dus niet weer _LocateRegistry.getRegistry()_ uitvoeren, dit geeft een 'stub' terug die je niet kan unexporten. [Zie StackOverflow](https://stackoverflow.com/questions/34934902/stopping-rmi-server-java)).
* De notifyObservers en add/removeObserver functies van elk observable model moeten __synchronized__ zijn, anders wordt er een __ConcurrentModificationException__ geworpen.
* Om bijvoorbeeld vanaf de server een client te kicken, wordt er eerst bericht aan de client gegeven om zich te disconnecten, waarna de reference naar de client verwijderd wordt. Via het observer pattern zou de client-observer uit de server's observers-lijst gehaald kunnen worden.