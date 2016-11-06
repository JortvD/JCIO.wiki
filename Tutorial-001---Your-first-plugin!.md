Creating a plugin is very easy! Well, you have to know some Java syntax though. As I've got a lot of inspiration from Bukkit, people who know how to use Bukkit may find this a lot easier. The tutorial is devided into multiple steps with every step explaining what to do and what it does. 

WARNING: For all the tutorials I use Eclipse, link: https://eclipse.org/downloads/. It is easy to use but has a LOT of features. It is also neatly designed, and is fully customizable.
You'll also need to have some knowledge of the Java syntax.


**Step 1:**
Right click the "Package Explorer" > Hover over: "New" > Click "Java Project". Now, a window will pop up. Write your plugins name in "Project Name" and than click "Finish". It now created a new project, with two files: "src" and "JRE System Library".

**Step 2:**
Right click the project folder > Hover over: "Build Path" > Click: "Add External Archives..." > Now search for the JCIO.jar file and select it. Than click on: "Open". It will now start importing the Archive and a new folder will pop up under the project folder, within the JCIO.jar file.

**Step 3:**
Than, Right click the "src" folder > Hover over: "New" > Click: "Class". A window wil popup, and you only have to write the name of your plugin or anything you want in "Name" and than click "Finish". It will create a package with a file.

**Step 4:**
Now, you're class has to extend "Plugin". Than import "Plugin" from "nl.jortenmilo.plugin". Like this:

`public class NAME extends Plugin {}`
