<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>ROYAL ELECTRONIC</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>ROYAL ELECTRONIC - ระบบคำนวณงาน</h1>

    <p>กรอกข้อมูลหักแท่ง / หักเม็ด แล้วกดคำนวณ</p>

    <table id="dataTable">
        <thead>
            <tr>
                <th>NO.</th>
                <th>LOT</th>
                <th>จำนวนตัว INPUT</th>
                <th>น้ำหนัก INPUT (G)</th>
                <th>NG (G)</th>
                <th>OK (PCS)</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td><input type="text" id="lot1"></td>
                <td><input type="number" id="input1"></td>
                <td><input type="number" id="weight1"></td>
                <td id="ng1">0</td>
                <td id="ok1">0</td>
            </tr>
        </tbody>
    </table>

    <button onclick="calculateNG()">คำนวณ</button>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    text-align: center;
    padding: 30px;
    background-color: #f5f5f5;
}

h1 {
    color: #004080;
    margin-bottom: 20px;
}

table {
    margin: 0 auto;
    border-collapse: collapse;
    width: 80%;
    max-width: 800px;
}

th, td {
    border: 1px solid #000;
    padding: 8px;
}

th {
    background-color: #d9d9d9;
}

input {
    width: 80px;
    text-align: center;
}

button {
    margin-top: 20px;
    padding: 10px 20px;
    font-size: 16px;
}
function calculateNG() {
    // อ่านค่า input
    let input = parseFloat(document.getElementById("input1").value) || 0;
    let weight = parseFloat(document.getElementById("weight1").value) || 0;

    // สมมุติสูตร NG = 5% ของน้ำหนักรวม
    let ng = weight * 0.05;
    let ok = input - ng;

    // แสดงผล
    document.getElementById("ng1").innerText = ng.toFixed(2);
    document.getElementById("ok1").innerText = ok.toFixed(2);
}

