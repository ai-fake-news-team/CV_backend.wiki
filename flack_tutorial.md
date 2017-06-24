# Flaskのインストール

```console
$ pip install --upgrade Flask
```

# Flaskでハローワールド

```python
# app.py
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "Hello World!"

if __name__ == "__main__":
    app.run()
```

```console
$ python app.py
 * Running on http://localhost:5000/
```

# HTMLの呼び出し
## templatesのディレクトリーを作成

```console
$ mkdir templates
```

## `app.py` を作成

```python
# app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
	# 「templates/index.html」のテンプレートを使う
	# 「message」という変数に"Hello"と代入した状態で、テンプレート内で使う
	return render_template('index.html', message="Hello")

if __name__ == "__main__":
	app.run()
```

## `index.html` を設置します.

```html
<!-- templates/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
</head>
<body>
    <p>{{ message }}</p>
</body>
</html>
```

# 参考
http://www.yoheim.net/blog.php?q=20160505