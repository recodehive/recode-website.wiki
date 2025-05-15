# 01 Printing HTML code the below output browser

```html title="index.html"
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Definition List Example</title>
</head>
<body>
  <h1>Glossary of Terms</h1>
  <dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
    <dt>JS</dt>
    <dd>JavaScript</dd>
  </dl>
</body>
</html>
```
## code for Browser Screen
```
<BrowserWindow url="http://.../index.html" bodyStyle={{backgroundColor: "#fff", color: "#333"}}>
<>
  <h1>Glossary of Terms</h1>
  <dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
    <dt>JS</dt>
    <dd>JavaScript</dd>
  </dl>
</>
</BrowserWindow>
```
![image](https://github.com/user-attachments/assets/d11ee745-1db8-4fa7-94f2-99845aba6a95)

# output
![image](https://github.com/user-attachments/assets/e12fb56c-52d4-4922-bfa9-ca3bc9548997)


# 02 - Printing CODE and Browser Side to Side
![image](https://github.com/user-attachments/assets/cebb6733-16de-472d-b1e6-26096a642e79)

```
  <div className="flex flex-wrap items-center my-4 gap-4">
  ```html
  <ol type="1">
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
  </ol>
  ```
```
  <BrowserWindow url="http://.../index.html" bodyStyle={{backgroundColor: "#fff", color: "#333"}}>
    <ol type="1">
      <li>Item 1</li>
      <li>Item 2</li>
      <li>Item 3</li>
    </ol>
  </BrowserWindow>

  </div>
```

![image](https://github.com/user-attachments/assets/16fc075f-77f5-40d1-9412-3b921e15b88e)
