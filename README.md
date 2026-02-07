# SCT_WD_4
TO-DP WEB APP
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>To-Do App</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #1e293b;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      color: white;
    }

    .todo-container {
      background: #334155;
      width: 420px;
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 10px 20px rgba(0,0,0,0.4);
    }

    h2 {
      text-align: center;
      margin-bottom: 20px;
    }

    input, button {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      border-radius: 5px;
      border: none;
    }

    button {
      background: #38bdf8;
      cursor: pointer;
      font-size: 16px;
    }

    button:hover {
      background: #0ea5e9;
    }

    ul {
      list-style: none;
      padding: 0;
      margin-top: 20px;
    }

    li {
      background: #475569;
      padding: 10px;
      border-radius: 5px;
      margin-bottom: 10px;
    }

    .completed {
      text-decoration: line-through;
      opacity: 0.6;
    }

    .task-buttons button {
      width: auto;
      padding: 5px 8px;
      margin-right: 5px;
      font-size: 12px;
    }

    .date {
      font-size: 12px;
      color: #cbd5f5;
    }
  </style>
</head>

<body>

<div class="todo-container">
  <h2>📝 To-Do App</h2>

  <input type="text" id="taskInput" placeholder="Enter task">
  <input type="datetime-local" id="dateInput">
  <button onclick="addTask()">Add Task</button>

  <ul id="taskList"></ul>
</div>

<script>
  const taskInput = document.getElementById("taskInput");
  const dateInput = document.getElementById("dateInput");
  const taskList = document.getElementBy
