
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Transaction Password Reset</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700;800&display=swap');

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Hind Siliguri', sans-serif;
  background: #fff;
  color: #263348;
}

.header {
  background: linear-gradient(110deg,#1455ed,#1755ed,#5030df);
  padding: 38px 32px 42px;
  color: white;
  position: relative;
  overflow: hidden;
}

.header h1 {
  font-size: 38px;
  font-weight: 800;
}

.header p {
  font-size: 19px;
  margin-top: 4px;
}

.lock {
  position: absolute;
  right: 20px;
  top: 5px;
  font-size: 120px;
  opacity: .13;
}

.container {
  max-width: 1080px;
  margin: auto;
  padding: 55px 20px;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 44px;
}

.section-title {
  font-size: 19px;
  font-weight: 700;
  border-bottom: 1px solid #eee;
  padding-bottom: 15px;
  margin-bottom: 25px;
}

.field {
  margin-bottom: 25px;
}

.field label {
  display: block;
  font-weight: 600;
  margin-bottom: 10px;
}

.required {
  color: #e91e63;
}

.input-box {
  height: 68px;
  border: 1px solid #d3d9df;
  border-radius: 16px;
  display: flex;
  align-items: center;
  padding: 0 17px;
  gap: 13px;
  transition: .2s;
}

.input-box:focus-within {
  border: 1.5px solid #1760f5;
  box-shadow: 0 0 0 3px #1760f522;
}

.input-box .ico {
  font-size: 23px;
  color: #2463ed;
}

.input-box input {
  width: 100%;
  border: none;
  outline: none;
  font-family: inherit;
  font-size: 17px;
  background: transparent;
  color: #263348;
}

.input-box input::placeholder {
  color: #9ba6b6;
}

.eye {
  border: none;
  background: none;
  font-size: 20px;
  cursor: pointer;
  color: #8491a5;
}

.note {
  font-size: 14px;
  color: #2563eb;
  margin-top: 8px;
}

.submit-area {
  border-top: 1px solid #eee;
  margin-top: 15px;
  padding-top: 40px;
}

.submit-btn {
  width: 100%;
  height: 76px;
  border: none;
  border-radius: 21px;
  background: linear-gradient(100deg,#1760f5,#5130ed);
  color: white;
  font-size: 23px;
  font-family: inherit;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 8px 18px #2455f522;
}

.submit-btn:hover {
  opacity: .92;
}

@media(max-width:700px) {
  .header {
    padding: 30px 20px;
  }

  .header h1 {
    font-size: 27px;
  }

  .header p {
    font-size: 15px;
  }

  .container {
    padding: 30px 18px;
  }

  .form-grid {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .submit-btn {
    height: 65px;
    font-size: 20px;
  }
}
</style>
</head>

<body>

<header class="header">
  <div class="lock">🔒</div>
  <h1>Transaction Password Reset</h1>
  <p>টাকা তোলার পাসওয়ার্ড রিসেট করুন এখানেই</p>
</header>

<main class="container">

<form id="resetForm">

<div class="form-grid">

<!-- ACCOUNT DETAILS -->
<section>

<div class="section-title">
👤 ১. অ্যাকাউন্ট তথ্য (Account Details)
</div>

<div class="field">
<label>গেমের নাম লিখুন <span class="required">*</span></label>
<div class="input-box">
<span class="ico">🎮</span>
<input type="text" placeholder="গেমের নাম লিখুন" required>
</div>
</div>

<div class="field">
<label>আপনার জিমেইল লিখুন <span class="required">*</span></label>
<div class="input-box">
<span class="ico">@</span>
<input type="email" id="email" placeholder="example@gmail.com" required>
</div>
<p class="note">
✉ অফিসিয়াল কোম্পানি ডেস্ক থেকে এই জিমেইলে নিশ্চিতকরণ বার্তা পাঠানো হবে ✉
</p>
</div>

<div class="field">
<label>ইউজারনেম / ফোন নম্বর লিখুন <span class="required">*</span></label>
<div class="input-box">
<span class="ico">♙</span>
<input type="text" placeholder="ইউজারনেম অথবা ফোন নম্বর" required>
</div>
</div>

</section>

<!-- PASSWORD DETAILS -->
<section>

<div class="field">
<label>ইমেইল OTP লিখুন <span class="required">*</span></label>
<div class="input-box">
<span class="ico">🔒</span>
<input type="text" placeholder="ইমেইলে পাওয়া OTP লিখুন" required>
</div>
</div>

<div class="field">
<label>নতুন টাকা তোলার পাসওয়ার্ড লিখুন <span class="required">*</span></label>
<div class="input-box">
<span class="ico" style="color:#079b79">▣</span>
<input type="password" id="newPin" placeholder="নতুন উত্তোলন PIN লিখুন" required>
<button type="button" class="eye" onclick="toggle('newPin',this)">◎</button>
</div>
</div>

<div class="field">
<label>নতুন পাসওয়ার্ড আবার লিখুন <span class="required">*</span></label>
<div class="input-box">
<span class="ico" style="color:#079b79">✓</span>
<input type="password" id="confirmPin" placeholder="নতুন পাসওয়ার্ডটি আবার লিখুন" required>
<button type="button" class="eye" onclick="toggle('confirmPin',this)">◎</button>
</div>
</div>

</section>

</div>

<div class="submit-area">
<button class="submit-btn" type="submit">
🛡 সাবমিট করুন &nbsp; →
</button>
</div>

</form>
</main>

<script>
function toggle(id, button) {
  const input = document.getElementById(id);

  if (input.type === "password") {
    input.type = "text";
    button.textContent = "◉";
  } else {
    input.type = "password";
    button.textContent = "◎";
  }
}

document.getElementById("resetForm")
.addEventListener("submit", function(e) {
  e.preventDefault();

  const pin = document.getElementById("newPin").value;
  const confirm = document.getElementById("confirmPin").value;

  if (pin !== confirm) {
    alert("নতুন পাসওয়ার্ড দুটি মিলছে না!");
    return;
  }

  alert("এটি Demo Form। আসল Reset করতে নিরাপদ OTP Verification API সংযুক্ত করতে হবে।");
});
</script>

</body>
</html>
