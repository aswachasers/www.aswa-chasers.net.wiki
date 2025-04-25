<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />
<title>HOME</title>
<style type="text/css">
<!--
.style1 {
	font-size: 36px;
	font-weight: bold;
}
-->
</style>
</head><div align="center"><span class="style1"><h1 style=font-size:300%><h1 style="background-color:#000000;"><font color=#7CFC00><p style="background-image: url('awsa.jpg');background-size: 100% 100%;">American Severe Weather Advisors</header></font></h1></span></div>

 <div class="topnav">
  <a class="active" href="#HOME"><h1 style=font-size:250%><font color=#7CFC00><P align="center">Home</font></a>
  <a href="#NEWS"><font color=#7CFC00>News</font></a>
  <a href="#RADARS"><font color=#7CFC00>Radars</font></a>
  <a href="#FORUMS"><font color=#7CFC00>Fourms</font></a>
  <a href="#CONTACT"><font color=#7CFC00>Contact</font></a>
  <a href="#ABOUT"><font color=#7CFC00>About</a><br />
  <a href="#CURRENT WARNINGS"><font color=#7CFC00>****CURRENT WARNINGS****</p></h1></font></a>
<body>
<body style=background-color:#000000>



<h1 style=font-size:200%><font color=#7CFC00><P align="center"><time id="current-time"></time></p></font></h1>










 <form action="action_page.php" method="post">
  <div class="imgcontainer">

  <div class="container"><body style=background-color:#000000><P align="right"><font color=#7CFC00>
    <label for="uname"><b>Username</b></label>
    <input type="text" placeholder="Enter Username" name="uname" required>

    <label for="psw"><b>Password</b></label>
    <input type="password" placeholder="Enter Password" name="psw" required>

    <button type="submit">Login</button>
    <label>
      <input type="checkbox" checked="checked" name="remember"> Remember me
    </label>
  </font></p></body>

  <div class="container" style="background-color:#000000"><P align="right"><font color=#7CFC00>
    <span class="psw">Forgot <a href="#7cfc00">password?</a></span>
  </font></P></div>
</form> 

 <form action="action_page.php" style="border:1px solid #ccc">
  <div class="container">
    <h1>Sign Up</h1>
    <p>Please fill in this form to create an account.</p>
    <hr>

    <label for="email"><b>Email</b></label>
    <input type="text" placeholder="Enter Email" name="email" required>

    <label for="psw"><b>Password</b></label>
    <input type="password" placeholder="Enter Password" name="psw" required>

    <label for="psw-repeat"><b>Repeat Password</b></label>
    <input type="password" placeholder="Repeat Password" name="psw-repeat" required>

    <label>
      <input type="checkbox" checked="checked" name="remember" style="margin-bottom:15px"> Remember me
    </label>

    <p>By creating an account you agree to our <a href="TERMS" style="color:dodgerblue">Terms & Conditions</a>.</p>

    <div class="clearfix">
      <button type="button" class="cancelbtn">Cancel</button>
      <button type="submit" class="signupbtn">Sign Up</button>
    </div>
  </div>
</form> 
<script>





function updateTime() {
            const now = new Date();
            const timeElement = document.getElementById('current-time');
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            timeElement.dateTime = now.toISOString();
            timeElement.innerHTML = `Today is: ${now.toLocaleDateString(undefined, options)}, 
                                     Time: ${now.toLocaleTimeString()}`;
        }

        setInterval(updateTime, 1000);
        updateTime();





</script>
</body>
</html>
