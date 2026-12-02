
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NETAM FILMS AUTO TRACKER</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:white;font-family:Arial,sans-serif;display:flex;justify-content:center;align-items:center;min-height:100vh;padding:20px}
.card{width:100%;max-width:390px;background:#1b1b1b;border:1px solid #c99b35;border-radius:16px;padding:25px;box-shadow:0 0 25px #000}
h1{text-align:center;color:#e5b84b;font-size:25px;margin-bottom:5px}
.sub{text-align:center;color:#aaa;font-size:12px;margin-bottom:25px}
.tabs{display:flex;gap:8px;margin-bottom:20px}
.tabs button{flex:1;padding:12px;background:#333;color:white;border:1px solid #555;border-radius:8px}
.tabs button.active{background:#c99b35;color:#111}
input{width:100%;padding:14px;margin:8px 0 15px;border-radius:8px;border:1px solid #555;background:#292929;color:white;font-size:16px}
label{color:#ddd;font-size:14px}
.login{width:100%;padding:14px;background:#d5a83e;color:#111;font-weight:bold;border:0;border-radius:8px;font-size:16px;margin-top:8px}
#message{text-align:center;margin-top:18px;font-size:14px;line-height:1.5}
</style>
</head>
<body>
<div class="card">
<h1>NETAM FILMS</h1>
<div class="sub">PRODUCTION • AUTO TRACKER</div>

<div class="tabs">
<button id="driverTab" class="active" onclick="showTab('driver')">Driver Login</button>
<button id="adminTab" onclick="showTab('admin')">Admin Login</button>
</div>

<form id="loginForm">
<label id="userLabel">Mobile Number</label>
<input id="username" type="tel" placeholder="10 digit mobile number" required>

<label>Password</label>
<input id="password" type="password" placeholder="Enter password" required>

<button class="login" type="submit">LOGIN</button>
</form>

<div id="message"></div>
</div>

<script>
const SUPABASE_URL = "https://yaredcxamxmcptlgdwpn.supabase.co";
const SUPABASE_KEY = "sb_publishable_9ahpQQeRgKNpL1xmMqObvg_HMhAbYzB";

const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);

let currentMode = "driver";

function showTab(mode){
  currentMode = mode;
  document.getElementById("driverTab").classList.toggle("active",mode==="driver");
  document.getElementById("adminTab").classList.toggle("active",mode==="admin");
  document.getElementById("userLabel").textContent =
    mode==="driver" ? "Mobile Number" : "Admin Email";
  document.getElementById("username").placeholder =
    mode==="driver" ? "10 digit mobile number" : "Admin email";
  document.getElementById("username").type =
    mode==="driver" ? "tel" : "email";
  document.getElementById("message").textContent = "";
}

document.getElementById("loginForm").addEventListener("submit",async function(e){
  e.preventDefault();

  const username = document.getElementById("username").value.trim();
  const password = document.getElementById("password").value;
  const message = document.getElementById("message");

  message.textContent = "Please wait...";

  let email = username;

  if(currentMode==="driver"){
    if(!/^[0-9]{10}$/.test(username)){
      message.textContent = "सही 10 अंकों का मोबाइल नंबर डालें।";
      return;
    }
    email = username + "@drivers.netamfilms.in";
  }

  const {data,error} = await db.auth.signInWithPassword({
    email: email,
    password: password
  });

  if(error){
    message.textContent = "Login नहीं हुआ: " + error.message;
    return;
  }

  message.textContent = currentMode==="driver"
    ? "Driver login सफल हुआ।"
    : "Admin login सफल हुआ।";
});
</script>
</body>
</html>
