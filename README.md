# include<stdio.h>
int main (){
< !DOCTYPE html>
<html>
<head>
    <title>My Search Page</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            font-family: Arial;
        }
        input {
            width: 400px;
            padding: 10px;
            border-radius: 20px;
            border: 1px solid #ccc;
        }
        button {
            padding: 10px 20px;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <form action="https://www.google.com/search">
        <input type="text" name="q" placeholder="Search Google">
        <br><br>
        <button type="submit">Google Search</button>
    </form>
</body>
</html>
