# practical-6
code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Registration form</h1>
    <form action="#">
        <label >First NAme</label><br>
        <input type="text" placeholder="First Name"><br>
        <label>Last Name</label><br>
        <input type="text" placeholder="Last Name"><br>
        <label>City</label>
        <select name="city"><br>
            <caption value="Delhi">Delhi</caption>
            <caption value="Mumbai">Mumbai</caption>
            <caption value="Nagpur">Nagpur</caption>
        </select><br>
        <label>E-Mail</label><br>
        <input type="email" placeholder="email"><br>
        <label>Password</label><br>
        <input type="password" placeholder="password"><br>
        <label>Address</label><br>
        <textarea name="address" rows="4" cols="30"></textarea><br>
        <label>GENDER</label><br>
        <input type="radio" name="gender"value="Male">Male
        <input type="radio"name="gender"value="Female">Female<br>
        <label>SUBJECT</label><br>
        <input type="checkbox" name="subject" value="Maths">maths<br>
        <input type="checkbox" name="subject" value="physics">physics<br>
        <input type="checkbox" name="subject" value="chemistry">chemistry<br>
        <label>Submit</label>
        <input type="submit" placeholder="submit">
    
    </form>
