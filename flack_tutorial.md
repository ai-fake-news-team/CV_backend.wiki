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

# HTMLを返却する

# 参考
http://www.yoheim.net/blog.php?q=20160505