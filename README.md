<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NETAM FILMS AUTO TRACKER</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;padding:20px;
 display:flex;align-items:center;justify-content:center;
 background:#080808;color:#fff;font-family:Arial,sans-serif;
}
.panel{
 width:100%;max-width:420px;padding:28px;
 background:#151515;border:1px solid #c49a43;
 border-radius:18px;box-shadow:0 12px 35px #000;
}
.brand{text-align:center;color:#e5b84b;font-size:25px;font-weight:bold}
.sub{text-align:center;color:#aaa;font-size:12px;margin:8px 0 28px}
h2{text-align:center}
.tabs{display:flex;gap:10px;margin:22px 0}
.tabs button{
 flex:1;padding:13px;border:1px solid #c49a43;
 border-radius:9px;background:#222;color:white;
}
.tabs button.active{background:#d2a441;color:#111;font-weight:bold}
label{display:block;margin:16px 0 8px}
input{
 width:100%;padding:14px;background:#090909;
 border:1px solid #444;border-radius:9px;color:white;font-size:16px;
}
.submit{
 width:100%;margin-top:24px;padding:15px;
 background:#d2a441;color:#111;border:0;
 border-radius:9px;font-size:16px;font-weight:bold;
}
.note{text-align:center;color:#999;font-size:12px;margin-top:20px}
#notice{text-align:center;color:#e5b84b;margin-top:12px}
</style>
</head>
<body>
<main class="panel">
<div class="brand">NETAM FILMS</div>
<div class="sub">PRODUCTION • AUTO TRACKER</div>
<h2 id="heading">Driver Login</h2>

<div class="tabs">
<button id="driver" class="active" type="button">Driver Login</button>
<button id="admin" type="button">Admin Login</button>
</div>

<form id="loginForm">
<label>Mobile Number / Login ID</label>
<input id="mobile" type="text" placeholder="Enter Login ID" required>

<label>Password</label>
<input id="password" type="password" placeholder="Enter Password" required>

<button class="submit" type="submit">LOGIN</button>
</form>

<div class="note">Secure Access • NETAM FILMS</div>
<div id="notice"></div>
</main>

<script>
let role="driver";
const driver=document.getElementById("driver");
const admin=document.getElementById("admin");
const heading=document.getElementById("heading");

driver.onclick=()=>{
role="driver";
driver.classList.add("active");
admin.classList.remove("active");
heading.innerText="Driver Login";
};
admin.onclick=()=>{
role="admin";
admin.classList.add("active");
driver.classList.remove("active");
heading.innerText="Admin Login";
};
document.getElementById("loginForm").onsubmit=(e)=>{
e.preventDefault();
document.getElementById("notice").innerText=
"Login system abhi Supabase se connect nahi hua hai.";
};
</script>
</body>
</html>
