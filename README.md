<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Daily Expense Tracker</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f8;
            display: flex;
            justify-content: center;
            padding: 40px;
        }

        .container {
            background: #fff;
            padding: 20px;
            width: 400px;
            border-radius: 8px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        h2 {
            text-align: center;
            margin-bottom: 20px;
        }

        input, select, button {
            width: 100%;
            padding: 8px;
            margin-bottom: 10px;
            font-size: 14px;
        }

        button {
            background: #007bff;
            color: #fff;
            border: none;
            cursor: pointer;
        }

        button:hover {
            background: #0056b3;
        }

        ul {
            list-style: none;
            padding: 0;
            margin-top: 15px;
        }

        li {
            display: flex;
            justify-content: space-between;
            background: #f1f1f1;
            padding: 8px;
            margin-bottom: 6px;
            border-radius: 4px;
            font-size: 14px;
        }

        .delete {
            color: red;
            cursor: pointer;
            font-weight: bold;
        }

        .total {
            margin-top: 15px;
            font-weight: bold;
            text-align: right;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Daily Expense Tracker</h2>

    <input type="text" id="expenseName" placeholder="Expense name">
    <input type="number" id="expenseAmount" placeholder="Amount">
    
    <select id="expenseCategory">
        <option value="">Select category</option>
        <option>Food</option>
        <option>Travel</option>
        <option>Shopping</option>
        <option>Bills</option>
        <option>Other</option>
    </select>

    <button onclick="addExpense()">Add Expense</button>

    <ul id="expenseList"></ul>

    <div class="total">
        Total: ₹<span id="totalAmount">0</span>
    </div>
</div>

<script>
    let total = 0;

    function addExpense() {
        const name = document.getElementById("expenseName").value.trim();
        const amount = Number(document.getElementById("expenseAmount").value);
        const category = document.getElementById("expenseCategory").value;

        // basic validation (don’t skip this)
        if (!name || !amount || !category) {
            alert("Fill all fields correctly");
            return;
        }

        const li = document.createElement("li");

        li.innerHTML = `
            <span>${name} (${category}) - ₹${amount}</span>
            <span class="delete" onclick="deleteExpense(this, ${amount})">✖</span>
        `;

        document.getElementById("expenseList").appendChild(li);

        total += amount;
        updateTotal();

        // reset inputs
        document.getElementById("expenseName").value = "";
        document.getElementById("expenseAmount").value = "";
        document.getElementById("expenseCategory").value = "";
    }

    function deleteExpense(element, amount) {
        element.parentElement.remove();
        total -= amount;
        updateTotal();
    }

    function updateTotal() {
        document.getElementById("totalAmount").innerText = total;
    }
</script>

</body>
</html>
