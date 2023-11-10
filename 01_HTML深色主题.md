# 1. initial release

初始版本，不包含任何主题

```html
<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <link rel="shortcut icon" href="http://mctea.one/00_logo/homepage.png"> <!-- link要放在head中 -->
  <title>云导航</title>
  <style type="text/css">
    #box1 {
      height: 1000px;
      width: 960px;
      background-color: white;
      padding-top: 50px;
      left: calc(50% - 480px);
      top: 25px;
      position: absolute;
    }

    a {
      text-decoration: none;
      color: #258fb8;
    }
  </style>
</head>

<body>
  <div id="box1">

    <p><strong>
        <a target="_blank" rel="noopener" href="https://eb.meituan.com/">美团酒店</a>—-
        <a target="_blank" rel="noopener" href="https://minsu.dianping.com/">美团民宿</a>—-
        <a target="_blank" rel="noopener" href="https://ebooking.ctrip.com/">携程民宿</a>—-
        <a target="_blank" rel="noopener" href="https://etax.henan.chinatax.gov.cn/web/dzswj/ythclient/mh.html">河南省电子税务局</a>
      </strong></p>


    <footer>
      <p>Copyright © 2023</p>
    </footer>
  </div>
</body>

</html>
```

# 2. single theme

页面仅包含一种主题，不可切换

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <link rel="shortcut icon" href="https://mctea.one/00_logo/homepage.png">
    <title>云导航</title>
    <style type="text/css">
        body {
            background-color: #303030; /* Set page background color to dark gray */
            color: #258fb8; /* Set text color to white */
            font-family: Arial, sans-serif; /* Set font */
        }

        #box1 {
            height: 1000px;
            width: 960px;
            background-color: #303030;
            padding-top: 50px;
            left: 50%;
            transform: translateX(-50%);
            top: 25px;
            position: absolute;
        }

        a {
            text-decoration: none;
            color: #258fb8;                 /*浅灰：#CCCCCC，蓝绿色：#258fb8*/
        }



        footer {
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div id="box1">

        <p><strong>
            <a target="_blank" rel="noopener" href="https://eb.meituan.com/">美团酒店</a>—-
            <a target="_blank" rel="noopener" href="https://minsu.dianping.com/">美团民宿</a>—-
            <a target="_blank" rel="noopener" href="https://ebooking.ctrip.com/">携程民宿</a>—-
            <a target="_blank" rel="noopener" href="https://etax.henan.chinatax.gov.cn/web/dzswj/ythclient/mh.html">河南省电子税务局</a>
        </strong></p>


        <footer>
            <p>Copyright © 2023</p>
        </footer>
    </div>
</body>
</html>
```



# 3. two theme

- 页面有浅灰和蓝绿两种主题，可切换，默认蓝绿主题

- 修改其他HTML页面应用相同深色主题的prompt：结合上述代码中对于深色主题的设置，包括背景色、两种字体颜色以及颜色切换按钮，将上述样式应用于如下html页面。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <link rel="shortcut icon" href="https://mctea.one/00_logo/homepage.png">
    <title>云导航</title>
    <style type="text/css">
        body {
            background-color: #303030;
            color: #258fb8; /* Default color set to 蓝绿 */
            font-family: Arial, sans-serif;
        }

        #box1 {
            height: 1000px;
            width: 960px;
            background-color: #303030;
            padding-top: 50px;
            left: 50%;
            transform: translateX(-50%);
            top: 25px;
            position: absolute;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        .theme-buttons-container {
            position: absolute;
            top: 10px;
            right: 10px;
            display: flex;
            gap: 10px;
        }

        .theme-button {
            width: 25px;
            height: 25px;
            background-color: #303030;
            color: #CCCCCC;
            border: 1px solid #CCCCCC;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .theme-button:nth-child(1) {
            background-color: #CCCCCC;
        }

        .theme-button:nth-child(2) {
            background-color: #258fb8;
        }

        footer {
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div id="box1">
        
        <p><strong>
            <a target="_blank" rel="noopener" href="https://eb.meituan.com/">美团酒店</a>—-
            <a target="_blank" rel="noopener" href="https://minsu.dianping.com/">美团民宿</a>—-
            <a target="_blank" rel="noopener" href="https://ebooking.ctrip.com/">携程民宿</a>—-
            <a target="_blank" rel="noopener" href="https://etax.henan.chinatax.gov.cn/web/dzswj/ythclient/mh.html">河南省电子税务局</a>
        </strong></p>

        <footer>
            <p>Copyright © 2023</p>
        </footer>
    </div>

    <!-- Theme buttons -->
    <div class="theme-buttons-container">
        <div class="theme-button" onclick="changeTheme('light')"></div>
        <div class="theme-button" onclick="changeTheme('blue-green')"></div>
    </div>

    <script>
        function changeTheme(theme) {
            const body = document.body;
            const links = document.querySelectorAll('a');

            if (theme === 'light') {
                body.style.color = '#CCCCCC';
                links.forEach(link => link.style.color = '#CCCCCC');
            } else if (theme === 'blue-green') {
                body.style.color = '#258fb8';
                links.forEach(link => link.style.color = '#258fb8');
            }
        }
    </script>
</body>
</html>
```