<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Task Management Application</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    min-height:100vh;
    background:
    linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.5)),
    url('https://images.unsplash.com/photo-1497366811353-6870744d04b2?auto=format&fit=crop&w=1600&q=80');
    background-size:cover;
    background-position:center;
    color:white;
}

.container{
    width:95%;
    max-width:1200px;
    margin:auto;
    padding:20px;
}

.glass{
    background:rgba(255,255,255,0.1);
    backdrop-filter:blur(10px);
    border-radius:15px;
    padding:20px;
    box-shadow:0 8px 20px rgba(0,0,0,.3);
}

.hidden{
    display:none;
}

h1,h2{
    text-align:center;
    margin-bottom:15px;
}

input,select,button{
    width:100%;
    padding:12px;
    margin:8px 0;
    border:none;
    border-radius:8px;
}

button{
    background:#00b894;
    color:white;
    font-weight:bold;
    cursor:pointer;
}

button:hover{
    opacity:.9;
}

.stats{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
    gap:15px;
    margin:20px 0;
}

.card{
    background:rgba(255,255,255,.15);
    padding:15px;
    border-radius:10px;
    text-align:center;
}

.task-list{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:15px;
}

.task{
    background:rgba(255,255,255,.15);
    padding:15px;
    border-radius:10px;
}

.task h3{
    margin-bottom:10px;
}

.priority-high{
    color:#ff7675;
}

.priority-medium{
    color:#fdcb6e;
}

.priority-low{
    color:#55efc4;
}

.actions{
    display:flex;
    gap:10px;
    margin-top:10px;
}

.delete{
    background:#d63031;
}

.edit{
    background:#0984e3;
}

.complete{
    background:#00b894;
}

.logout{
    background:#6c5ce7;
    margin-bottom:15px;
}

@media(max-width:768px){
    .actions{
        flex-direction:column;
    }
}
</style>
</head>
<body>

<div class="container">

<!-- LOGIN -->
<div id="loginSection" class="glass">
    <h1>Task Management System</h1>

    <input type="text" id="username" placeholder="Username">
    <input type="password" id="password" placeholder="Password">

    <button onclick="login()">Login</button>

    <p style="text-align:center;margin-top:10px;">
        Demo Login: admin / 1234
    </p>
</div>

<!-- DASHBOARD -->
<div id="dashboard" class="hidden">

    <div class="glass">

        <h2>Task Dashboard</h2>

        <button class="logout" onclick="logout()">Logout</button>

        <div class="stats">
            <div class="card">
                <h3 id="totalTasks">0</h3>
                <p>Total Tasks</p>
            </div>

            <div class="card">
                <h3 id="completedTasks">0</h3>
                <p>Completed</p>
            </div>

            <div class="card">
                <h3 id="pendingTasks">0</h3>
                <p>Pending</p>
            </div>
        </div>

        <input type="text" id="search" placeholder="Search Task..." onkeyup="renderTasks()">

        <h2>Add Task</h2>

        <input type="text" id="title" placeholder="Task Title">

        <input type="text" id="description" placeholder="Task Description">

        <input type="date" id="dueDate">

        <select id="priority">
            <option value="High">High Priority</option>
            <option value="Medium">Medium Priority</option>
            <option value="Low">Low Priority</option>
        </select>

        <button onclick="addTask()">Create Task</button>

    </div>

    <br>

    <div id="taskContainer" class="task-list"></div>

</div>

</div>

<script>

const loginSection=document.getElementById("loginSection");
const dashboard=document.getElementById("dashboard");

let tasks=JSON.parse(localStorage.getItem("tasks")) || [];

function login(){

    const user=document.getElementById("username").value;
    const pass=document.getElementById("password").value;

    if(user==="admin" && pass==="1234"){
        loginSection.classList.add("hidden");
        dashboard.classList.remove("hidden");
        renderTasks();
    }else{
        alert("Invalid Login");
    }
}

function logout(){
    dashboard.classList.add("hidden");
    loginSection.classList.remove("hidden");
}

function addTask(){

    let title=document.getElementById("title").value;
    let description=document.getElementById("description").value;
    let dueDate=document.getElementById("dueDate").value;
    let priority=document.getElementById("priority").value;

    if(title===""){
        alert("Enter Task Title");
        return;
    }

    tasks.push({
        title,
        description,
        dueDate,
        priority,
        status:"Pending"
    });

    saveData();
    renderTasks();

    document.getElementById("title").value="";
    document.getElementById("description").value="";
}

function renderTasks(){

    let container=document.getElementById("taskContainer");

    let search=document.getElementById("search").value.toLowerCase();

    container.innerHTML="";

    tasks.forEach((task,index)=>{

        if(!task.title.toLowerCase().includes(search))
        return;

        container.innerHTML+=`
        <div class="task">

            <h3>${task.title}</h3>

            <p>${task.description}</p>

            <p><b>Due:</b> ${task.dueDate}</p>

            <p class="priority-${task.priority.toLowerCase()}">
            <b>Priority:</b> ${task.priority}
            </p>

            <p><b>Status:</b> ${task.status}</p>

            <div class="actions">

                <button class="complete"
                onclick="completeTask(${index})">
                Complete
                </button>

                <button class="edit"
                onclick="editTask(${index})">
                Edit
                </button>

                <button class="delete"
                onclick="deleteTask(${index})">
                Delete
                </button>

            </div>

        </div>`;
    });

    updateStats();
}

function completeTask(index){
    tasks[index].status="Completed";
    saveData();
    renderTasks();
}

function editTask(index){

    let newTitle=prompt(
        "Edit Task Title",
        tasks[index].title
    );

    if(newTitle){
        tasks[index].title=newTitle;
        saveData();
        renderTasks();
    }
}

function deleteTask(index){

    if(confirm("Delete this task?")){
        tasks.splice(index,1);
        saveData();
        renderTasks();
    }
}

function updateStats(){

    document.getElementById("totalTasks").innerText=
    tasks.length;

    document.getElementById("completedTasks").innerText=
    tasks.filter(t=>t.status==="Completed").length;

    document.getElementById("pendingTasks").innerText=
    tasks.filter(t=>t.status==="Pending").length;
}

function saveData(){
    localStorage.setItem(
        "tasks",
        JSON.stringify(tasks)
    );
}
</script>

</body>
</html>
