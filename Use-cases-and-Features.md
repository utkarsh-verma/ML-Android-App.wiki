## Features      
- describe each algorithm and ML concept in a simple language following the framework of what, why, how and when along with a brief history of that concept.     
- supply atleast 3 different datasets on which the algorithm can be applied, also supply atleast 5 examples of datasets, usecases and applications of a particular algo.      
- using 2D and 3D graphs, visualize the algorithm on a particular dataset, allow the dataset to be choosen by the user from the 3 supplied data sets.     
- allow the user to play with the graph by tweaking the settings of a particular algo.
all the content including the dataset, algo defintion, texts, images, graphs and other application resources to be stored online.     
- if the data is stored online due to design decisions, allow the content to be made offline by the user on click of a button, subsequently allow deletion of the offline content from the user’s app on click of a button
allow the user to create bookmarks for a particular section of the app like algo or introduction section. 
make a bookmarks section which can be accessed by the user in minimal click(s) which lists all the bookmarked content by the user.       
- allow navigation from one section to other by a navigation pane or directly navigate to the home using a single click
make a about section of the app     
- make a contribute section in the app where the user can sign up if he wants to contribute in the content, development or marketing of the app.      
- If a keyword related to ML is used in section and we have that keyword in our app, hyperlink that keyword so that the user can click on the keyword and reach the section where it is explained.       

## Use cases         

### 1. Accessing an algorithm's implementations      
Goal - to access an algorithm's implementations      
Scope - User interacting with the system      
Level - User level      
Preconditions - Network connection is active      
Success condition - all the implementations details including the tweaks, graphs load on screen      
Failure condition - the algorithm implementation details do not load     
Trigger - The user clicks on the algorithm's name on the list       
Notes - The algorithm will be slow to load if the network connection is not active     

Steps -      
- The user opens the app    
- He is shown the home screen with a search bar at top     
- The user enters the search term and clicks enter     
- The system searches the term and lists the most relevant result    
- The user clicks on the desired result     
- The clicked result is presented to the user     

Exception -      
- There is no network connection     
- The user will be displayed a message saying 'please check your network connection'      
- Also, in the centre of the screen there will be a refresh button which the user can click to reload the content after the network connection is active        

### 2. Playing with the algorithm      
Goal - To tweak the algorithm's parameters and play with it       
Scope - User interacting with the main application       
Level - User level     
Preconditions - Network connection is active      
Success Condition - The user is able to tweak all the parameters of the algorithm and the graphs updates in real time   
Failure condition - the user is unable to change the parameters of the algo, the user clicks on alternative dataset      
Triggers - the user chooses to change the parameters of the algo, the user clicks on the alternative dataset      

Steps -       
- The user opens the app and accesses a particular algorithm      
- With the algorithm details on the screen, the user scrolls down and is shown a graph with the default dataset      
- The user is also shown options on the top of the screen to choose a dataset out of the 3 datasets       
- A particular set of parameters in the algo are also presented with an option to tweak those parameters     
- The user can change the dataset and the graph and other details change upon doing so.       
- The user also tweaks the parameters of the algorithm which are then reflected on the graph and other details such as cost function, thetas, etc.      

Exceptions - 
The user changes the parameters and graphs do not update - display a message that 'we are unable to update the graph right now, please try in sometime'      

### 3. Bookmarking an algorithm      
Goal - to bookmark an algorithm     
Scope - System and user      
Level - User level       
Preconditions - None      
Success Condition - Bookmark created for the algorithm and added to the bookmarks list   
Failure Condition - bookmark could not be created       

Steps -       
- The user opens the app and navigates to the algorithm to be bookmarked      
- The user touches the bookmark button in the algorithm screen      
- The system adds the bookmark to the bookmark list       

### 4. Displaying the implementations in a particular algorithm with a chosen dataset      
Goal - change the parameters by choosing a different dataset      
Scope - System      
Level - System     
Preconditions - the network connection is active      
Success Condition - the implementation details change when the alternate dataset is chosen    
Failure Condition - the dataset fails to load or the network connection is not active and the updation does not happen    

Steps -       
- The user opens a particular algorithm in the app     
- The implementation details are presented with the default dataset      
- The user is shown an option of three datasets to choose      
- The user chooses the dataset, the dataset is queried and loaded from the database      
- Automatically all the details of the algorithm is updated with the chosen dataset      
- The graphs also update in realtime with the chosen dataset      

Exceptions - if the updation does not happen then display a message 'please try again in sometime'    
