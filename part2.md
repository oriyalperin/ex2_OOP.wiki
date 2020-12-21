CL_agent
***

***

This class represents the agent in the game. Each agent has those fields:
In order to create agent use the  constructor** CL_Agent.**
For getting id-use getID, for getting the value of the agent- use **getValue**
If you want to know where is the agent now, use **getPos**.
In order to create an agent from json string use the update function, and to convert agent object to json string usu **toJSON**
If you want to know which node was the last node the agent was on it- use **getSrcNode**
I order to promote the agent in the next move, you need to decide witch node the agent will go next, so use **setNextNode **function. This function will also update the current edge of the agent to be the edge between the current node and the next node you will enter .After it, you can get this next node(the destination of the edge) by using **getNextNode**
During the game, we will use **isPok **and **setPok **in order to know if the agent is already has a pokemon to go to or to update that it's taken. Those functions are valid only in a single move.
You can't change agent speed, but just get it, by using **getSpeed**.
Important function, that will help us to know how much time we need to wait in order to make as less moves as we can, and still eat the pokemon without miss it or wait too long. We can compute this time only when we setNextNode as we said, and the computing is happened in **computesTime **function. This function is also updating the time of the agent( it use the **setTime**) , and we can get it by using getTime function.


__CL_Pokemon__
***

This class represents the each pokemon in the game. Each pokemon has those fields:
_edge= the edge the pokemon is on it
_value= how much the pokemon is worth
_type= will help us to know what's the source and what's the destination of the edge 
_pos = the geographic location of the pokemon
agent= if the pokemon has agent that on its way to catch him.

In order to create pokemon use the  constructor **CL_Pokemon**.
In order to get the current edge the pokemon is on it, use **get_edge**
To know the value of the pokemon use **get_value**
During the game, we will use **isAgent **and **setAgent **in order to know if the pokemon is already has an agent that go to it, or to update that it's taken. Those functions are valid only in a single move. 
In order to know the pokemon geographic location use **getLocation**
To get type that will tell us the src and the dest of the edge, use **getType**. It's relevance before we know the edge of the pokeon and we are determinate if the pokemon is on the edge by its geographic location, so the type is really necessary. We will also use set_edge when we will figure if the pokemon is on a specific edge.

Point 3D
This class represents a point in the space of the game space. Each point has 3 dimensions= _x,_y,_z.
The _z will be zero in this project.
In order to create use the constructor **Point3D**.
If you have a string that represents point like this (5.056, 4.23, 0.0) the constructor that get String will separate each number to (x,y,z) point in coordination .
In order to get the x/y/z use the functions **x,y,z.**
If you want to compute a (mathematical) distance between two points, use **distance **function


_Arena_
***

This class is taking care of convert elements of the game from json to real objects that we can work with 
_gg-the graph of the game
_agents= the list of the agent in the game
_pokemons= the list of the pokemons in the game
_info= the info og the game: level, number of agents, number of pokemons, if the user logged in, 

The function **json2Pokemons **/ **getAgents **will translate a json string which represents the pokemons/agents in a list, to ArrayList of CL_Pokemons/CL_Agent.
In addition, translate the graph json string, to direrected wighted graph
**updateAllEdges **function, will update the edge that each pokemon is on it on _edge field in CL_Pokemon. for each pokemon and each edge the function calls to private function:
**updateE** witch calls to **isOnEdge **functions= those make sure that the pokemon geographic location is on the the range of the edge, and check if the type is compatible with the src of the edge
**Range2Range **is set the frame range of the game


Ex2
***


MoveAgents
רעיון הפונקציה- קביעת מסלול קודקודים לעבר פוקימון יעד לכל סוכן. פוקימון היעד נקבע ע"פ המרחק הכי קצר בין פוקימון לסוכן מבין כל הזוגות הסדורים של (פוקימון, סוכן) שעוד לא שודכו. 

המרחק של המסלול הקצר (לפי גרף מכוון וממושקל) נקבע ע"י הפונקציה sohrtestPathDist. הקביעה של שידוך בין סוכן לפוקימון מסתמך גם על מהירות הסוכן. כלומר אם יש שני סוכנים שיש בינם לבין פוקימון את אותו המרחק, וסוכן אחד מהיר יותר מהשני, ניקח את המהיר יותר ע"י חילוק בין המרחק לבין המהירות (וכך נקבל שלמהיר יותר יש מרחק קצר יותר לעבור)
נתחיל בקריאה לפונקציה Match


Match
הפונקציה מחשבת בין כל סוכן לבין כל פוקימון את המרחק של המסלול הקצר בינם על סמך המהירות. היא תכניס לתור העדיפויות sp את חישובי המרחקים כאשר העדיפות היא למרחק הנמוך ביותר. מבחינה טכנית עבור כל זוג של פוקימון וסוכן ניצור מערך בו נכניס במקום ה0 את המיקום של הפוקימון ברשימת הפוקימונים(מעתה המספר המזהה של הפוקימון), במקום ה1 את המספר המזהה של הסוכן, ובמקום ה2 את המרחק, ואת המערך נכניס לתור.

נחזור לפונקציה MoveAgents ונתחיל לעבור על התור. כל פעם נוציא מהתור את הזוג של הסוכן והפוקימון יחד עם המרחק. בשלב זה אנו יודעים שהזוג שהוצאנו הוא בעל המרחק הקצר ביותר בכל המשחק כרגע. לכן אין לנו בעיה לייעד את הפוקימון לסוכן- נחשב את המסלול בעל המרחק הקצר ביותר ע"י שימוש בפונקציה shortestPath. המסלול הזה הוא בעצם רשימה של קודקודים מהקודקוד הבא עד לקודקוד הsrc של הצלע עליה נמצא הפוקימון. לבסוף נוסיף לרשימה זו את קודקוד הdest של הצלע עליה הפוקימון ע"מ שהסוכן יוכל "לאכול" את הפוקימון. לHM path נכניס לkey את המפר המזהה של הסוכן, ולvalue את הרשימה. 
בנוסף נוסיף לHM ageToPok את הזוג. Key- מספר מזהה של הסוכן, Value- מספר מזהה של הפוקימון.
נעדכן את השדה agent של הפוקימון והשדה pok של הסוכן להיות true. כך נבטיח שאם יש עוד זוגות של פוקימון שנמצאים אחריהם בתור וכוללים את הפוקימון הזה או את הסוכן הזה, לא נבצע בינם שידוך כי כבר מצאנו לאחד מהם שידוך טוב יותר, ורק נוציא אותם מהתור.
על כל שידוך נוסיף למונה 1. 

כך נמשיך לעבור על התור כמובן כל עוד הוא לא ריק, וכל עוד לא ספרנו יותר שידוכים מאשר סוכנים, כיוון שאם לכל סוכן היינו צריכים למצוא שידוך, אז אין טעם לעבור על התור אם כבר מצאנו לכולם פוקימון יעד.
לאחר מכן נרוקן את התור כי כפי שאמרנו אין טעם יותר בשאר הזוגות, ובפעם הבאה שנבצע את הפונקציה כבר יהיו לנו נתונים חדשים לגבי מרחקים בין סוכנים לפוקימונים.
לבסוף נקרא לפונקציה nextNode


nextNode
הפונקציה נועדה לקדם כל סוכן לקודקוד הבא במסלול לעבר פוקימון היעד שלו.

הפונקציה עוברת על כל סוכן, מוודאת שהרשימה של המסלול של הסוכן לא ריקה (משהו שככל הנראה לא יקרה כיוון שבכל MOVE אנחנו מחפשים לסוכן מסלול חדש), ולוקחת את הקודקוד הבא שנמצא ברשימה, ושולחת אותו לפונקציה setNextNode של כל סוכן, שתעדכן את הצלע הנוכחית שעליה הסוכן(מהקודקוד הנוכחי לקודקוד היעד שקיבלנו הרגע). לאחר מכן מגיע החלק החשוב ע"מ להקטין את מספר הmoves :

נעדכן עבור כל סוכן ע"י הפונקציה setTime את הזמן המדוייק שהוא אמור להמתין עד לmove הבא כדי שיעבור בסמיכות לפוקימון ע"מ שיוכל לאכול אותו.
לאחר מכן נבדוק:

הרעיון: לקבל את הזמן האידיאלי שצריך להמתין בין moves . אם אף סוכן לא צריך לאכול בצעד הבא פוקימון, אז נרצה שהזמן שנחכה יהיה הממוצע בין הזמנים של כל סוכן. אחרת ניקח את הזמן של הסוכן בעל הזמן המינימלי כדי שיוכל לאכול את הפוקימון.

טכנית:
במידה והרשימה של המסלול ריקה לאחר ההוצאה האחרונה של קודקוד מהמסלול של הסוכן, כלומר זה הקודקוד האחרון שהוא יעבור אליו כדי להשלים את ה"אכילה" של הפוקימון, נכניס למשתנה min את הtime של הסוכן אם הוא יותר קטן מהmin הנוכחי. וזאת כדי להבטיח את האכילה של הפוקימון. אנו לוקחים דווקא את הזמן הכי קצר מבין כל הסוכנים שרגע לפני אכילת הפוקימון שלהם, כיוון שככל שנקרא יותר move נוכל לתפוס את הסוכן במרחק מינימלי יותר מהפוקימון, כלומר אם היו לנו לדוגמא שני סוכנים שאחד צריך שניה כדי להשלים את האכילה והאחר צריך חצי שניה, אנחנו רוצים ששניהם יוכלו לאכול את הפוקימונים שלהם, לכן ניקח את הזמן ההכרחי כדי שיוכלו לעשות זאת- כלומר הזמן המינימלי מבינם.

לעומת זאת אם הרשימה של המסלול לאחר ההוצאה של הקודקוד עוד לא התרוקנה, בכל זאת נרצה לקבל את הזמן של אותו סוכן, ונכניס אותו לsum ונוסיף 1 לcount.

לבסוף אם יש צורך(כלומר היה סוכן שהצעד הבא שלו אינו אכילת פוקימון) נחשב את הממוצע ונכניס אותו לavg . ניקח את המינימום מבין הmin והavg ונכניס אותו לms- זמן ההמתנה.

![grade ](https://ibb.co/X23T51t)
[gradeTable](https://ibb.co/X23T51t)
__