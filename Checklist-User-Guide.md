# Checklist User Guide

Welcome to Check List! This a MERN stack web application for managing household, career, and personal responsibilities. In the application, users can add tasks with an associated category, priority, and due date. Once the user adds a task, they may view it in the list, tick it off to mark as complete, view additional details about it, or delete it permanently from the collection.


## Page Overviews & Instructions

### Welcome
The "Welcome" page will be the first interface presented. It greets the users and permits the following actions:
- Select the "View List" button to be navigated to the "To-Do List" page.
- Select the "Add Task" button to be taken to the "Add Task" page.
- Navigate to either of the previously mentioned pages through the navigation bar.

<br>


<img width="500"  alt="welcomepage" src="https://github.com/user-attachments/assets/974dfc8d-3edf-4645-8af8-79cad8f02012" />

<br>

<br>

<br>


### To Do List
If you decide to navigate to "To Do List", it will initially show all incomplete tasks in a compact list displaying the title and due date. However, you may perform the following actions on these listed tasks if you wish.
- Select the **To Do** and **Completed Tasks** tabs to switch between lists.
- Click the circle on a listed task to mark it as complete (it will be moved to the **Completed Tasks** area once you do).
- Click a task to open and view its additional details (navigate to the "Task Details" page).

<br>

<img width="400"  alt="ToDoListIncomplete" src="https://github.com/user-attachments/assets/86a9c4df-1426-4442-9d12-43985c148014" />
<img width="410"  alt="ToDoListComplete" src="https://github.com/user-attachments/assets/1e6f3b34-c006-44b0-ba3a-4cd7368a4e90" />

<br>

<br>

<br>


### Task Details
If you select a listed task from the "To Do List", it will open up the "Task Details" page. This area provides some additional details and functionalities for the chosen task.
- Shows the selected task title, category icon, category, due date, priority, and status.
- Click "Delete Task" to remove the task permanently. Afterward, you're taken back to the updated "To Do List".

<br>

<img width="470"  alt="TaskDetails" src="https://github.com/user-attachments/assets/77897f3b-317f-47b9-829f-445fa88e80c1" />

<br>

<br>

<br>




### Add Task
The "Add Task" page allows you to input your task details and post them to the "To Do List". To save a task, perform the following steps:
1. Enter a title.
2. Choose a category (education, career, finances, health, home maintenance).
3. Pick a due date.
4. Choose a priority (low, medium or high).
5. Click **Submit**. You are taken back to the "To Do List" where your new task should now be displayed.

<br>

<img width="405"  alt="AddTaskFilled" src="https://github.com/user-attachments/assets/6e469b6f-590d-4268-8599-0fddfb033832" />
<img width="400"  alt="ToDoListAddedCirlced" src="https://github.com/user-attachments/assets/1e828848-84e2-42b3-bb20-77a7792758f5" />

<br>

<br>

<br>


## Page Overviews & Instructions

### Run the Application
1. Clone this repository and run "npm install"
2. Split terminals so two can run at the same time
2. Start the server by running "node Backend/server.cjs" in the first terminal
3. In the second terminal, run "npm run dev"
4. Open the application by typing in the link to the app (http://localhost:5173) in your browser.


### Conclusion
Thank you for using Checklist!
