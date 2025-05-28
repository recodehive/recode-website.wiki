## Creating an HTML Table
To create an HTML table, you use the following tags:

<table>: Defines the table element.
<tr>: Defines a table row.
<th>: Defines a table header cell.
<td>: Defines a table data cell.
<caption>: Defines a table caption (optional).
<thead>: Defines the header section of a table.
<tbody>: Defines the body section of a table.
<tfoot>: Defines the footer section of a table.
<colgroup>: Defines a group of columns in a table.
<col>: Defines the properties of a column in a table.

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML Table Example</title>
</head>

<body>
  <h1>Employee Information</h1>
  <table>
    <caption>Employee Data</caption>
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Department</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>001</td>
        <td>John Doe</td>
        <td>Marketing</td>
      </tr>
      <tr>
        <td>002</td>
        <td>Jane Smith</td>
        <td>Finance</td>
      </tr>
      <tr>
        <td>003</td>
        <td>Michael Johnson</td>
        <td>Engineering</td>
      </tr>
    </tbody>
  </table>
</body>
</html>

```
![image](https://github.com/user-attachments/assets/387e5e5c-eedc-4498-8a4d-3c4022350c10)


## Column Group (<colgroup>) and Column (<col>)
The <colgroup> and <col> elements are used to define groups of columns in a table. The <colgroup> element contains one or more <col> elements, which define the properties of individual columns, such as width, alignment, and styling. Column groups can be used to apply styles to multiple columns at once.

```
<table>
  <colgroup>
    <col style="background-color: lightblue;">
    <col style="background-color: lightgreen;">
    <col style="background-color: lightcoral;">
  </colgroup>
  <tr>
    <th>Column 1</th>
    <th>Column 2</th>
    <th>Column 3</th>
  </tr>
  <tr>
    <td>Data 1</td>
    <td>Data 2</td>
    <td>Data 3</td>
  </tr>
</table>
```
![image](https://github.com/user-attachments/assets/caf9366f-c210-4390-9c66-7b10151f60f5)

![image](https://github.com/user-attachments/assets/f3df0284-4e86-468b-82d3-23e09a0e60e0)

```
<table>
  <colgroup>
    <col style="background-color: lightblue;">
    <col style="background-color: lightgreen;">
  </colgroup>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
  </tr>
  <tr>
    <td>Data 1</td>
    <td>Data 2</td>
  </tr>
</table>
```
![image](https://github.com/user-attachments/assets/2ec67121-4e1c-4723-8ff7-342073678cec)

