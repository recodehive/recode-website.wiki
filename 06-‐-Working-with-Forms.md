# Creating a Simple Form
To create a form in HTML, you need to use the <form> element. The <form> element is used to define an HTML form that collects user input. Here's an example of a simple form that collects the user's name and email address:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Form</title>
</head>
<body>
    <h1>Simple Form</h1>
    <form>
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required>
        <br><br>
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>
        <br><br>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```
![image](https://github.com/user-attachments/assets/1dc6e64e-654f-42a9-a994-70647f73eed9)
![image](https://github.com/user-attachments/assets/bbbf62fe-7e9e-44fa-b508-0b4b904b2642)


```
<input type="checkbox" name="interest" value="coding"> Coding
<input type="checkbox" name="interest" value="design"> Design
```

<select> Element
The <select> element is used to create a dropdown list within a form. It allows the user to select one or more options from a list of predefined options.

Here's an example of a <select> element with multiple options:

```
<select name="country">
    <option value="us">United States</option>
    <option value="ca">Canada</option>
    <option value="uk">United Kingdom</option>
</select>
```


