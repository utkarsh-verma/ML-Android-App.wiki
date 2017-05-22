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

## Use Cases 
<table>
    <tr>
        <td><b>Use Case</b></td>
        <td><b>Read and Understand the ML Algorithm </b></td>
    </tr>
    <tr><td></td><td></td></tr>
    <tr>
        <td><b>Actor</b></td>
        <td>User -Any ML Enthusiast </td>
    </tr>
    <tr>
        <td><b>Use case Overview</b></td>
        <td>User opens the app. User wants to read an algorithm specified in the list. User reads the algorithm. Bookmark it for later viewing. Users views the implementation details of the algorithm. User interacts with the algorithm, and plays with data.</td>
    </tr>
    <tr>
        <td><b>Use-case</b></td>
        <td>User wants to understand ML algorithm from start to end.</td>
    </tr>
    <tr>
        <td><b>Subject Area </b></td>
        <td>Education</td>
    </tr>
    <tr>
        <td><b>Trigger </b></td>
        <td><ol>
                <li>Doubts for an algorithm</li>
                <li>To have a quick look at the implementation details of an algorithm</li>
        </ol></td>
    </tr>
    <tr>
        <td><b>Pre-Condition-1</b></td>
        <td>Device is connected to the Internet (through mobile data / WIFI )</td>
    </tr>
    <tr>
        <td><b>Pre-Condition-2</b></td>
        <td>Different Algorithms are listed in the App</td>
    </tr> 
    <tr>
        <td><b>BASIC FLOW:</b></td>
        <td></td>
    </tr>
    <tr>
        <td><b>Description </b></td>
        <td>This scenario describes the situation where users<ol>
            <li>Reads</li>
            <li>Understands</li>
            <li>Quick Look at the implementation details</li>
            <li>Bookmarks the Algorithm</li>
        </ol>
        This is the main success scenario.
        </td>
    </tr>
        <tr>
        <td></td>
        <td><ol>
            <li>User opens the app</li>
            <li>User selects an algorithm.</li>
            <li>User starts reading the algorithm</li>
            <li>User understands the mathematical formula associated with the algorithm </li>
            <li>User learns about the different datasets provided in the app </li>
            <li>User selects the desired data set provided in the app</li>
            <li>User uses that data set, and interacts with the algorithmic implementations by changing/tweaking the values of parameters.</li>
            <li>User goes to “Only the implementation details” section to have a quick look at all the formulas, and parameter.</li>
            <li>User now, bookmarks the algorithm for future visits.</li>
            <li>User switches the screen while reading from mobile app to desktop screen.</li>
            <li>User goes back to the main screen to find another algorithm to learn.</li>
        </ol></td>
    </tr>
    <tr>
        <td><b>Termination Outcome</b></td>
        <td><ol>
            <li>User understood the desired algorithm.</li>
            <li>Users got, hands on implementation details of the desired algorithm.</li>
        </ol></td>
    </tr> 
    <tr><td></td><td></td></tr>
    <tr>
        <td><b>ALTERNATIVE FLOW - 2</b></td>
        <td>User selects an algorithm.</td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>This scenario describes the situation where users uses “search function” of the app.To search for specific algorithm, or scroll through list provided.</td>
    </tr>
    <tr>
        <td><b></b></td>        
        <td><ol type="A">
            <li>The user opens the app</li>
            <li>User is shown the home screen with a search bar at top</li>
            <li>The user enters the search term and clicks enter</li>
            <li>The system searches the term and lists the most relevant result</li>
            <li>The user clicks on the desired result</li>
            <li>The clicked result is presented to the user</li>
        </ol></td>  
    </tr> 
    <tr>
        <td><b>Failure Condition</b></td>
        <td>Algorithm not found in the app.</td>
    </tr>    
    <tr>
        <td><b>Termination Outcome</b></td>
        <td>User found specific algorithm through search functionality.</td>
    </tr>
    <tr><td></td><td></td></tr>
    <tr>
        <td><b>	ALTERNATIVE FLOW 3 and 7</b></td>
        <td>User starts reading & interacting/playing with the desired algorithm</td>
    </tr> 
    <tr>
        <td><b>Description</b></td>
        <td>This scenario describes the situation where user reads the algorithm which includes
            <ol>
                <li>What</li>
                <li>How</li>
                <li>Why of the algorithm</li>
                <li>Mathematical Formulas</li>
                <li>Graph </li>
                <li>Editable Parameters </li>
            </ol>
</td>
    </tr>    <tr>
        <td><b></b></td>
        <td>
            <ol type="A">
                <li>The user opens the app and accesses a particular algorithm</li>
                <li>With the algorithm details on the screen, the user scrolls down and is shown a graph with the default dataset</li>
                <li>A particular set of parameters in the algorithm are also presented with an option to tweak those parameters</li>
                <li>The user changes the dataset and parameters.</li>
                <li>When the user tweaks the parameters of the algorithm which are then reflected on the graph and other details such as cost function, thetas, etc.</li>
            </ol>
    </td>
    </tr>
    <tr>
        <td><b>
Failure Condition</b></td>
        <td>The algorithm implementation details do not load.</td>
    </tr> 
    <tr>
        <td><b>Termination Outcome</b></td>
        <td>The user is able to tweak all the parameters of the algorithm and the graphs updates in real time.</td>
    </tr>   
    <tr><td></td><td></td></tr> 
    <tr>
        <td><b>ALTERNATIVE FLOW 7 - part 2 </b></td>
        <td>
Displaying the implementations in a particular algorithm with a chosen dataset</td>
    </tr>
    <tr>
        <td><b>Description</b></td>
        <td>This scenario describes the situation where user changes the parameters by choosing a different dataset.</td>
    </tr> 
    <tr>
        <td><b></b></td>
        <td> <ol type="A">
                <li>The user opens a particular algorithm in the app.</li>
                <li>The implementation details are presented with the default dataset.</li>
                <li>The user is shown an option of three datasets to choose.</li>
                <li>The user chooses the dataset.</li>
                <li>Automatically all the details of the algorithm is updated with the chosen dataset</li>
                <li>The graphs also update in real-time with the chosen dataset.</li>
            </ol></td>
    </tr>
    <tr>
        <td><b>Failure Condition </b></td>
        <td>The user is unable to change the parameters of the algorithm, the user clicks on alternative dataset</td>
    </tr> 
    <tr>
        <td><b>Termination Outcome</b></td>
        <td>User selected desired dataset from the app and the implementation details automatically changed when the alternate dataset was chosen.
	</td>
    </tr>
    <tr><td></td><td></td></tr>
    <tr>
        <td><b>ALTERNATIVE FLOW 8</b></td>
        <td>User wants to see only the implementation details of the desired algorithm</td>
    </tr> 
    <tr>
        <td><b>Description</b></td>
        <td>This scenario describes the situation where user goes to “Only Implementation Section” in the app.This section will include  [Implementation Details]
<ol type="1">
                <li>Cost Function</li>
                <li>Thetas</li>
                <li>Optimizations etc. …</li>
[Quick look in to algorithms formulas and implemented methods]</td>
    </tr>
    <tr>
        <td><b></b></td>
        <td> <ol type="A">
                <li>User access the desired algorithm</li>
                <li>User goes to the [summary-only implementation section] of the app</li>
                <li>User reads the formulas.</li>
                <li>User have a quick look at the details of the algorithm, without reading the whole algorithm[other detailed section].</li>
            </ol></td>
    </tr> 
    <tr>
        <td><b>Failure condition</b></td>
        <td>The user unable to load the details of the app.[Refresh the app or check connectivity]</td>
    </tr><tr>
        <td><b>Termination Outcome</b></td>
        <td>User got a quick look at the implementation details of the algorithm</td>
    </tr>
    <tr><td></td><td></td></tr>
    <tr>
        <td><b>ALTERNATIVE FLOW - 9</b></td>
        <td>User wants to bookmark an algorithm.</td>
    </tr><tr>
        <td><b>Description</b></td>
        <td>This scenario describes the situation where user bookmarks the algorithm and revisits it using the bookmarks section in the app.</td>
    </tr> 
    <tr>
        <td><b></b></td>
        <td> <ol type="A">
                <li>The user opens the app and navigates to the algorithm to be bookmarked</li>
                <li>The user touches the bookmark button in the algorithm screen</li>
                <li>The system adds the bookmark to the bookmark list</li>
                <li>User visits the bookmark section in the app</li>
                <li>User selects the desired bookmark from the list</li>
                <li>User is redirected to the bookmarked algorithm</li>
            </ol></td>
    </tr><tr>
        <td><b>Failure condition</b></td>
        <td>Bookmark could not be created</td>
    </tr> 
    <tr>
        <td><b>Termination Outcome</b></td>
        <td>Bookmark created for the algorithm and added to the bookmarks list</td>
    </tr>
</table>