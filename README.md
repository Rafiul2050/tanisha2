# tanisha2
website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DataTable - Modern Dashboard</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Inter', sans-serif;
    background: #f3f5fb;
    color: #252b42;
    padding: 35px 20px;
}

.container {
    max-width: 1200px;
    margin: auto;
}

/* Header */

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    flex-wrap: wrap;
    gap: 20px;
}

.header h1 {
    font-size: 28px;
    font-weight: 800;
    color: #202744;
}

.header p {
    color: #8b91a8;
    font-size: 14px;
    margin-top: 7px;
}

.add-btn {
    background: linear-gradient(135deg,#6958ef,#8b65f5);
    color: white;
    border: none;
    padding: 13px 22px;
    border-radius: 10px;
    font-weight: 600;
    cursor: pointer;
    box-shadow: 0 5px 15px #6958ef35;
}

.add-btn:hover {
    transform: translateY(-2px);
}

/* Statistics */

.stats {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 20px;
    margin-bottom: 25px;
}

.stat-card {
    background: white;
    padding: 23px;
    border-radius: 15px;
    box-shadow: 0 5px 25px #20274408;
}

.stat-card span {
    color: #969bb0;
    font-size: 13px;
}

.stat-card h2 {
    font-size: 27px;
    margin-top: 10px;
    color: #292e4a;
}

/* Main Table Card */

.table-card {
    background: white;
    border-radius: 18px;
    padding: 25px;
    box-shadow: 0 8px 30px #2027440a;
}

.table-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

.table-header h2 {
    font-size: 19px;
}

.controls {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
}

.search-box, select {
    padding: 11px 14px;
    border: 1px solid #e6e8f0;
    border-radius: 9px;
    outline: none;
    font-size: 13px;
    background: #fafbff;
}

.search-box:focus, select:focus {
    border-color: #7766ef;
}

/* Table */

.table-wrapper {
    width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 750px;
}

thead {
    background: #f7f8fc;
}

th {
    text-align: left;
    padding: 16px;
    font-size: 12px;
    color: #8a90a7;
    text-transform: uppercase;
    letter-spacing: .5px;
    cursor: pointer;
}

td {
    padding: 17px 16px;
    font-size: 13px;
    border-bottom: 1px solid #f0f1f6;
}

tbody tr {
    transition: .2s;
}

tbody tr:hover {
    background: #f8f7ff;
}

.user {
    display: flex;
    align-items: center;
    gap: 12px;
}

.avatar {
    width: 38px;
    height: 38px;
    border-radius: 12px;
    background: #eeeaff;
    color: #705de9;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
}

.user-name {
    font-weight: 600;
    color: #303650;
}

.user-email {
    font-size: 11px;
    color: #9ca1b4;
    margin-top: 4px;
}

/* Status */

.status {
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 11px;
    font-weight: 600;
}

.active {
    background: #e5f9ef;
    color: #19a66a;
}

.pending {
    background: #fff4df;
    color: #dc941d;
}

.inactive {
    background: #ffe9eb;
    color: #e65b6a;
}

/* Action buttons */

.action-btn {
    border: none;
    padding: 7px 10px;
    border-radius: 7px;
    cursor: pointer;
    margin-right: 4px;
}

.edit {
    background: #eeeaff;
    color: #705de9;
}

.delete {
    background: #ffecee;
    color: #e65b6a;
}

/* Footer */

.table-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    padding-top: 22px;
    color: #999eb1;
    font-size: 12px;
}

.pagination {
    display: flex;
    gap: 7px;
}

.page-btn {
    border: 1px solid #e9eaf1;
    background: white;
    padding: 8px 12px;
    border-radius: 7px;
    cursor: pointer;
    color: #737990;
}

.page-btn.selected {
    background: #705de9;
    color: white;
    border-color: #705de9;
}

.empty {
    text-align: center;
    padding: 35px;
    color: #999;
}

/* Modal */

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: #15182d80;
    align-items: center;
    justify-content: center;
    padding: 20px;
    z-index: 10;
}

.modal-content {
    background: white;
    padding: 28px;
    width: 100%;
    max-width: 420px;
    border-radius: 17px;
}

.modal-content h2 {
    margin-bottom: 20px;
}

.modal-content input,
.modal-content select {
    display: block;
    width: 100%;
    margin-bottom: 13px;
    padding: 12px;
}

.modal-actions {
    display: flex;
    gap: 10px;
    margin-top: 15px;
}

.modal-actions button {
    flex: 1;
    padding: 12px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

.save {
    background: #705de9;
    color: white;
}

.cancel {
    background: #f0f1f6;
    color: #555;
}

@media(max-width:700px) {
    body {
        padding: 20px 12px;
    }

    .stats {
        grid-template-columns: 1fr;
    }

    .table-card {
        padding: 17px;
    }

    .header h1 {
        font-size: 23px;
    }

    .table-header {
        align-items: flex-start;
    }
}
</style>
</head>

<body>

<div class="container">

    <div class="header">
        <div>
            <h1>Dashboard Overview</h1>
            <p>Manage and monitor your records in one place.</p>
        </div>
        <button class="add-btn" onclick="openModal()">+ Add New Record</button>
    </div>

    <div class="stats">
        <div class="stat-card">
            <span>Total Records</span>
            <h2 id="totalCount">6</h2>
        </div>
        <div class="stat-card">
            <span>Active Users</span>
            <h2 id="activeCount">3</h2>
        </div>
        <div class="stat-card">
            <span>Pending Users</span>
            <h2 id="pendingCount">2</h2>
        </div>
    </div>

    <div class="table-card">

        <div class="table-header">
            <h2>All Records</h2>

            <div class="controls">
                <input
                    type="text"
                    id="search"
                    class="search-box"
                    placeholder="🔍 Search records..."
                    oninput="currentPage=1; renderTable()"
                >

                <select id="filter" onchange="currentPage=1; renderTable()">
                    <option value="All">All Status</option>
                    <option value="Active">Active</option>
                    <option value="Pending">Pending</option>
                    <option value="Inactive">Inactive</option>
                </select>
            </div>
        </div>

        <div class="table-wrapper">
            <table>
                <thead>
                    <tr>
                        <th onclick="sortTable('id')">ID ↕</th>
                        <th onclick="sortTable('name')">Name ↕</th>
                        <th>Email</th>
                        <th>Department</th>
                        <th onclick="sortTable('salary')">Salary ↕</th>
                        <th>Status</th>
                        <th>Action</th>
                    </tr>
                </thead>

                <tbody id="tableBody"></tbody>
            </table>
        </div>

        <div class="table-footer">
            <span id="resultInfo">Showing records</span>
            <div class="pagination" id="pagination"></div>
        </div>

    </div>
</div>

<!-- Add/Edit Modal -->

<div class="modal" id="modal">
    <div class="modal-content">

        <h2 id="modalTitle">Add New Record</h2>

        <input id="name" placeholder="Full Name">
        <input id="email" type="email" placeholder="Email Address">
        <input id="department" placeholder="Department">
        <input id="salary" type="number" placeholder="Salary">

        <select id="status">
            <option>Active</option>
            <option>Pending</option>
            <option>Inactive</option>
        </select>

        <div class="modal-actions">
            <button class="save" onclick="saveRecord()">Save Record</button>
            <button class="cancel" onclick="closeModal()">Cancel</button>
        </div>

    </div>
</div>

<script>

let records = [
    {id:101,name:"John Smith",email:"john@gmail.com",department:"Marketing",salary:45000,status:"Active"},
    {id:102,name:"Sarah Johnson",email:"sarah@gmail.com",department:"Finance",salary:52000,status:"Active"},
    {id:103,name:"Michael Brown",email:"michael@gmail.com",department:"IT",salary:65000,status:"Pending"},
    {id:104,name:"Emily Davis",email:"emily@gmail.com",department:"HR",salary:48000,status:"Active"},
    {id:105,name:"David Wilson",email:"david@gmail.com",department:"Design",salary:42000,status:"Inactive"},
    {id:106,name:"Sophia Miller",email:"sophia@gmail.com",department:"IT",salary:70000,status:"Pending"}
];

let currentPage = 1;
let perPage = 5;
let editingId = null;
let sortDirection = 1;

function updateStats() {
    document.getElementById("totalCount").textContent = records.length;

    document.getElementById("activeCount").textContent =
        records.filter(r => r.status === "Active").length;

    document.getElementById("pendingCount").textContent =
        records.filter(r => r.status === "Pending").length;
}

function renderTable() {

    let search = document.getElementById("search").value.toLowerCase();
    let filter = document.getElementById("filter").value;

    let filtered = records.filter(r => {

        let matchSearch =
            r.name.toLowerCase().includes(search) ||
            r.email.toLowerCase().includes(search) ||
            r.department.toLowerCase().includes(search);

        let matchStatus =
            filter === "All" || r.status === filter;

        return matchSearch && matchStatus;
    });

    let totalPages = Math.ceil(filtered.length / perPage);
    if (currentPage > totalPages && totalPages > 0) {
        currentPage = totalPages;
    }

    let start = (currentPage - 1) * perPage;
    let visible = filtered.slice(start, start + perPage);

    let tbody = document.getElementById("tableBody");

    if (visible.length === 0) {
        tbody.innerHTML =
            `<tr><td colspan="7" class="empty">No records found.</td></tr>`;
    } else {

        tbody.innerHTML = visible.map(r => `
            <tr>
                <td>#${r.id}</td>

                <td>
                    <div class="user">
                        <div class="avatar">
                            ${r.name.charAt(0).toUpperCase()}
                        </div>
                        <div>
                            <div class="user-name">${escapeHTML(r.name)}</div>
                            <div class="user-email">Employee</div>
                        </div>
                    </div>
                </td>

                <td>${escapeHTML(r.email)}</td>
                <td>${escapeHTML(r.department)}</td>
                <td>$${Number(r.salary).toLocaleString()}</td>

                <td>
                    <span class="status ${r.status.toLowerCase()}">
                        ${r.status}
                    </span>
                </td>

                <td>
                    <button class="action-btn edit"
                        onclick="editRecord(${r.id})">✎</button>

                    <button class="action-btn delete"
                        onclick="deleteRecord(${r.id})">✕</button>
                </td>
            </tr>
        `).join("");
    }

    document.getElementById("resultInfo").textContent =
        `Showing ${filtered.length ? start + 1 : 0}–${Math.min(start + perPage, filtered.length)} of ${filtered.length} records`;

    let pagination = document.getElementById("pagination");

    pagination.innerHTML = "";

    if (totalPages > 1) {
        for (let i = 1; i <= totalPages; i++) {
            pagination.innerHTML += `
                <button class="page-btn ${i === currentPage ? 'selected' : ''}"
                onclick="currentPage=${i};renderTable()">${i}</button>
            `;
        }
    }

    updateStats();
}

function escapeHTML(value) {
    return String(value).replace(/[&<>"']/g, char => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;"
    })[char]);
}

function sortTable(key) {

    sortDirection *= -1;

    records.sort((a,b) => {
        if (typeof a[key] === "number") {
            return (a[key] - b[key]) * sortDirection;
        }

        return String(a[key]).localeCompare(String(b[key])) * sortDirection;
    });

    renderTable();
}

function openModal() {

    editingId = null;

    document.getElementById("modalTitle").textContent = "Add New Record";

    document.getElementById("name").value = "";
    document.getElementById("email").value = "";
    document.getElementById("department").value = "";
    document.getElementById("salary").value = "";
    document.getElementById("status").value = "Active";

    document.getElementById("modal").style.display = "flex";
}

function closeModal() {
    document.getElementById("modal").style.display = "none";
}

function saveRecord() {

    let name = document.getElementById("name").value.trim();
    let email = document.getElementById("email").value.trim();
    let department = document.getElementById("department").value.trim();
    let salary = Number(document.getElementById("salary").value);
    let status = document.getElementById("status").value;

    if (!name || !email || !department || !salary || salary < 0) {
        alert("Please fill in all fields correctly.");
        return;
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        alert("Please enter a valid email address.");
        return;
    }

    let duplicate = records.some(r =>
        r.email.toLowerCase() === email.toLowerCase() &&
        r.id !== editingId
    );

    if (duplicate) {
        alert("This email already exists.");
        return;
    }

    if (editingId !== null) {

        let record = records.find(r => r.id === editingId);

        Object.assign(record, {
            name,email,department,salary,status
        });

    } else {

        records.push({
            id: Math.max(100, ...records.map(r => r.id)) + 1,
            name,email,department,salary,status
        });

    }

    closeModal();
    currentPage = 1;
    renderTable();
}

function editRecord(id) {

    let r = records.find(x => x.id === id);

    if (!r) return;

    editingId = id;

    document.getElementById("modalTitle").textContent = "Edit Record";

    document.getElementById("name").value = r.name;
    document.getElementById("email").value = r.email;
    document.getElementById("department").value = r.department;
    document.getElementById("salary").value = r.salary;
    document.getElementById("status").value = r.status;

    document.getElementById("modal").style.display = "flex";
}

function deleteRecord(id) {

    if (confirm("Are you sure you want to delete this record?")) {

        records = records.filter(r => r.id !== id);

        renderTable();
    }
}

// Initial render
renderTable();

</script>

</body>
</html>
