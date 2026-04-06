<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Employee Time Punch System - Admin Pro</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #3498db;
            --success: #2ecc71;
            --danger: #e74c3c;
            --dark: #2c3e50;
            --light: #ecf0f1;
            --dark-bg: #1a2530;
            --card-bg: rgba(44, 62, 80, 0.9);
            --admin-gold: #f1c40f;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, var(--dark-bg), #1a2a6c);
            color: var(--light);
            min-height: 100vh;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        .container {
            width: 100%;
            max-width: 1100px;
            background-color: var(--card-bg);
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
            overflow: hidden;
        }
        
        header {
            background-color: var(--dark);
            padding: 20px;
            text-align: center;
            border-bottom: 3px solid var(--primary);
            position: relative;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            color: var(--light);
        }
        
        .subtitle {
            font-size: 1.2rem;
            opacity: 0.8;
        }
        
        .status-bar {
            display: flex;
            justify-content: space-between;
            background-color: rgba(0, 0, 0, 0.3);
            padding: 15px;
            margin: 20px;
            border-radius: 10px;
        }
        
        .status-item {
            text-align: center;
            flex: 1;
            padding: 10px;
        }
        
        .status-value {
            font-size: 1.8rem;
            font-weight: bold;
            margin-top: 5px;
        }
        
        .met { color: var(--success); }
        .not-met { color: var(--danger); }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 30px;
            padding: 20px;
        }
        
        .btn {
            padding: 20px 40px;
            font-size: 1.5rem;
            font-weight: bold;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            min-width: 220px;
        }
        
        .btn i { font-size: 2.5rem; margin-bottom: 10px; }
        .btn-in { background-color: var(--success); color: white; }
        .btn-out { background-color: var(--danger); color: white; }
        .btn:hover { transform: translateY(-5px); box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4); }
        .btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }
        
        .history, .admin-master-section { padding: 20px; }
        .history-title {
            text-align: center;
            margin-bottom: 20px;
            font-size: 1.5rem;
            border-bottom: 2px solid var(--primary);
            padding-bottom: 10px;
        }

        .admin-title { color: var(--admin-gold) !important; border-bottom-color: var(--admin-gold) !important; }
        
        table {
            width: 100%;
            border-collapse: collapse;
            background-color: rgba(0, 0, 0, 0.2);
            border-radius: 10px;
            overflow: hidden;
            margin-bottom: 20px;
        }
        
        th, td { padding: 12px 15px; text-align: center; }
        th { background-color: var(--primary); font-weight: bold; }
        tr:nth-child(even) { background-color: rgba(255, 255, 255, 0.05); }
        
        .instructions {
            padding: 20px;
            background-color: rgba(0, 0, 0, 0.3);
            border-radius: 10px;
            margin: 20px;
            font-size: 1rem;
            line-height: 1.6;
        }
        
        .admin-section {
            padding: 20px;
            background-color: rgba(0, 0, 0, 0.2);
            border-radius: 10px;
            margin: 20px;
        }
        
        .admin-controls {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }
        
        .admin-btn {
            padding: 10px 20px;
            background-color: var(--dark);
            color: white;
            border: 1px solid var(--primary);
            border-radius: 5px;
            cursor: pointer;
        }

        .admin-btn:hover { background-color: var(--primary); }
        
        /* Login Styles */
        .login-form { padding: 30px; max-width: 500px; margin: 0 auto; }
        .form-group { margin-bottom: 20px; }
        .form-group label { display: block; margin-bottom: 8px; font-weight: bold; }
        .form-control {
            width: 100%; padding: 14px; border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            background-color: rgba(0, 0, 0, 0.2); color: white;
        }
        .btn-login {
            width: 100%; padding: 15px; background-color: var(--primary);
            color: white; border: none; border-radius: 8px; font-size: 1.2rem; cursor: pointer;
        }
        
        .user-info { position: absolute; top: 20px; right: 20px; text-align: right; }
        .logout-btn { background: none; border: none; color: var(--danger); cursor: pointer; text-decoration: underline; }

        @media (max-width: 768px) {
            .controls { flex-direction: column; }
            .status-bar { flex-direction: column; }
            .user-info { position: static; margin-top: 15px; text-align: center; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Employee Time Punch System</h1>
            <div class="subtitle">Track your working hours automatically</div>
            <div class="user-info" id="user-info"></div>
        </header>
        
        <div id="login-section">
            <div class="login-form">
                <div class="form-group">
                    <label for="employee-id">Employee ID</label>
                    <input type="text" id="employee-id" class="form-control" placeholder="EMP001, EMP002, etc.">
                </div>
                <div class="form-group">
                    <label for="employee-name">Employee Name</label>
                    <input type="text" id="employee-name" class="form-control" placeholder="Enter your name">
                </div>
                <button id="login-btn" class="btn-login">Login to Time System</button>
                <div class="instructions">
                    <p style="text-align: center; color: var(--admin-gold);"><strong>Admin Note:</strong> <b>You must meet your login time; otherwise, please extend your working time without fail, as it will reflect in your daily attendance.</p>
                </div>
            </div>
        </div>
        
        <div id="main-section" style="display: none;">
            <div class="status-bar">
                <div class="status-item">
                    <div>Today's Total</div>
                    <div class="status-value" id="total-time">0 hrs</div>
                </div>
                <div class="status-item">
                    <div>9-Hour Status</div>
                    <div class="status-value" id="status-display">NOT MET</div>
                </div>
                <div class="status-item">
                    <div>Current Status</div>
                    <div class="status-value" id="current-status">OUT</div>
                </div>
            </div>
            
            <div class="controls">
                <button id="punchInBtn" class="btn btn-in">
                    <i class="fas fa-fingerprint"></i> PUNCH IN
                </button>
                <button id="punchOutBtn" class="btn btn-out" disabled>
                    <i class="fas fa-sign-out-alt"></i> PUNCH OUT
                </button>
            </div>
            
            <div class="history">
                <h2 class="history-title">Your Activity Today</h2>
                <table>
                    <thead>
                        <tr>
                            <th>Date</th>
                            <th>Punch In</th>
                            <th>Punch Out</th>
                            <th>Total Time</th>
                            <th>Status</th>
                        </tr>
                    </thead>
                    <tbody id="history-body"></tbody>
                </table>
            </div>

            <div id="admin-master-view" class="admin-master-section" style="display: none; border-top: 4px solid var(--admin-gold);">
                <h2 class="history-title admin-title"><i class="fas fa-user-shield"></i> Master Records (All Employees)</h2>
                <div class="admin-controls">
                    <button id="refresh-master" class="admin-btn">Refresh Master List</button>
                    <button id="export-all-csv" class="admin-btn">Export All to CSV</button>
                </div>
                <table>
                    <thead>
                        <tr>
                            <th>Date</th>
                            <th>Emp ID</th>
                            <th>Name</th>
                            <th>In</th>
                            <th>Out</th>
                            <th>Total</th>
                            <th>Status</th>
                        </tr>
                    </thead>
                    <tbody id="master-history-body"></tbody>
                </table>
            </div>
            
            <div class="admin-section">
                <h3 style="text-align: center; margin-bottom: 15px;">Settings & Integration</h3>
                <div style="display: flex; gap: 10px; margin-bottom: 20px;">
                    <input type="text" id="sheetId" class="form-control" placeholder="Google Sheet ID">
                    <button id="saveSheetId" class="admin-btn">Save ID</button>
                </div>
                <div class="admin-controls">
                    <button id="download-csv" class="admin-btn">Download My CSV</button>
                    <button id="reset-day" class="admin-btn" style="color: var(--danger);">Reset Today's Data</button>
                </div>
            </div>
            
            <footer>
                <p>© 2026 Employee Time Punch System | Admin Dashboard Enabled</p>
            </footer>
        </div>
    </div>

    <script>
        const employees = [
            { id: "DC1844", name: "Karthiga G", role: "Team Leader" },
            { id: "EMP002", name: "Sarah Johnson", role: "Developer" },
            { id: "EMP003", name: "Michael Brown", role: "Designer" },
            { id: "EMP004", name: "Emily Davis", role: "Marketing" },
            { id: "EMP005", name: "Robert Wilson", role: "Support" }
        ];
        
        let punchInTime = null;
        let isClockedIn = false;
        let currentEmployee = null;
        let todayRecords = [];
        
        const loginSection = document.getElementById('login-section');
        const mainSection = document.getElementById('main-section');
        const employeeIdInput = document.getElementById('employee-id');
        const employeeNameInput = document.getElementById('employee-name');
        const loginBtn = document.getElementById('login-btn');
        const punchInBtn = document.getElementById('punchInBtn');
        const punchOutBtn = document.getElementById('punchOutBtn');
        const totalTimeDisplay = document.getElementById('total-time');
        const statusDisplay = document.getElementById('status-display');
        const currentStatusDisplay = document.getElementById('current-status');
        const historyBody = document.getElementById('history-body');
        const adminPanel = document.getElementById('admin-master-view');
        const masterHistoryBody = document.getElementById('master-history-body');

        // LOGIN LOGIC
        loginBtn.addEventListener('click', () => {
            const id = employeeIdInput.value.trim();
            const name = employeeNameInput.value.trim();
            const employee = employees.find(emp => emp.id === id && emp.name.toLowerCase() === name.toLowerCase());
            
            if (employee) {
                currentEmployee = employee;
                showMainInterface();
            } else {
                alert("Invalid Credentials");
            }
        });

        function showMainInterface() {
            loginSection.style.display = 'none';
            mainSection.style.display = 'block';
            
            document.getElementById('user-info').innerHTML = `
                <div>${currentEmployee.name} (${currentEmployee.id})</div>
                <div style="font-size:0.8rem; color:var(--primary)">${currentEmployee.role}</div>
                <button class="logout-btn" onclick="location.reload()">Logout</button>
            `;

            // ADMIN CHECK
            if (currentEmployee.role === "Team Leader" || currentEmployee.id === "EMP001") {
                adminPanel.style.display = 'block';
                loadMasterData();
            }

            loadTodayRecords();
            updateUI();
        }

        // MASTER DATA LOGIC (ADMIN ONLY)
        function loadMasterData() {
            masterHistoryBody.innerHTML = '';
            let allRecords = [];

            // Fetch all records from browser storage
            for (let i = 0; i < localStorage.length; i++) {
                const key = localStorage.key(i);
                if (key.startsWith('records_')) {
                    const data = JSON.parse(localStorage.getItem(key));
                    allRecords = allRecords.concat(data);
                }
            }

            allRecords.sort((a, b) => new Date(b.date) - new Date(a.date));

            if (allRecords.length === 0) {
                masterHistoryBody.innerHTML = '<tr><td colspan="7">No records found in database</td></tr>';
                return;
            }

            allRecords.forEach(rec => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${rec.date}</td>
                    <td>${rec.employeeId}</td>
                    <td>${rec.employeeName}</td>
                    <td>${rec.punchIn}</td>
                    <td>${rec.punchOut || '--'}</td>
                    <td>${rec.totalTime || '--'}</td>
                    <td class="${rec.status === 'MET' ? 'met' : 'not-met'}">${rec.status || 'IN PROGRESS'}</td>
                `;
                masterHistoryBody.appendChild(row);
            });
        }

        document.getElementById('refresh-master').addEventListener('click', loadMasterData);

        // PUNCH ACTIONS
        punchInBtn.addEventListener('click', () => {
            punchInTime = new Date();
            isClockedIn = true;
            const record = {
                id: Date.now(),
                date: new Date().toISOString().split('T')[0],
                employeeId: currentEmployee.id,
                employeeName: currentEmployee.name,
                punchIn: punchInTime.toTimeString().split(' ')[0],
                punchOut: "", totalTime: "", status: ""
            };
            todayRecords.push(record);
            saveData();
            updateUI();
            renderTodayTable();
            if(adminPanel.style.display === 'block') loadMasterData();
        });

        punchOutBtn.addEventListener('click', () => {
            const outTime = new Date();
            const record = todayRecords[todayRecords.length - 1];
            
            const diff = (outTime - punchInTime) / (1000 * 60 * 60);
            record.punchOut = outTime.toTimeString().split(' ')[0];
            record.totalTime = diff.toFixed(2) + " hrs";
            record.status = diff >= 9 ? "MET" : "NOT MET";
            
            isClockedIn = false;
            saveData();
            updateUI();
            renderTodayTable();
            if(adminPanel.style.display === 'block') loadMasterData();
        });

        // REUSABLE UI HELPERS
        function updateUI() {
            punchInBtn.disabled = isClockedIn;
            punchOutBtn.disabled = !isClockedIn;
            currentStatusDisplay.textContent = isClockedIn ? 'IN' : 'OUT';
            currentStatusDisplay.className = 'status-value ' + (isClockedIn ? 'met' : 'not-met');
            
            if (todayRecords.length > 0) {
                const last = todayRecords[todayRecords.length - 1];
                totalTimeDisplay.textContent = last.totalTime || '0 hrs';
                statusDisplay.textContent = last.status || 'NOT MET';
                statusDisplay.className = 'status-value ' + (last.status === 'MET' ? 'met' : 'not-met');
            }
        }

        function renderTodayTable() {
            historyBody.innerHTML = todayRecords.length ? '' : '<tr><td colspan="5">No records</td></tr>';
            todayRecords.forEach(rec => {
                const row = document.createElement('tr');
                row.innerHTML = `<td>${rec.date}</td><td>${rec.punchIn}</td><td>${rec.punchOut || '--'}</td><td>${rec.totalTime || '--'}</td><td class="${rec.status === 'MET' ? 'met' : 'not-met'}">${rec.status || '--'}</td>`;
                historyBody.appendChild(row);
            });
        }

        function saveData() {
            const today = new Date().toISOString().split('T')[0];
            localStorage.setItem(`records_${today}`, JSON.stringify(todayRecords));
        }

        function loadTodayRecords() {
            const today = new Date().toISOString().split('T')[0];
            const stored = localStorage.getItem(`records_${today}`);
            if (stored) {
                todayRecords = JSON.parse(stored).filter(r => r.employeeId === currentEmployee.id);
                const last = todayRecords[todayRecords.length - 1];
                if (last && !last.punchOut) {
                    isClockedIn = true;
                    punchInTime = new Date(`${last.date}T${last.punchIn}`);
                }
                renderTodayTable();
            }
        }

        // CSV EXPORT ALL
        document.getElementById('export-all-csv').addEventListener('click', () => {
            let csv = "Date,ID,Name,In,Out,Total,Status\n";
            for (let i = 0; i < localStorage.length; i++) {
                const key = localStorage.key(i);
                if (key.startsWith('records_')) {
                    JSON.parse(localStorage.getItem(key)).forEach(r => {
                        csv += `${r.date},${r.employeeId},${r.employeeName},${r.punchIn},${r.punchOut},${r.totalTime},${r.status}\n`;
                    });
                }
            }
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.setAttribute('href', url);
            a.setAttribute('download', 'master_attendance_report.csv');
            a.click();
        });
    </script>
</body>
</html>
