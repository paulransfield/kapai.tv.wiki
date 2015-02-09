Flask Assets

* http://www.bango29.com/compiled-and-minified-assets-with-flask-assets-webassets/

http://maximebf.com/blog/2012/10/building-websites-in-python-with-flask/

https://github.com/trtg/flask_assets_tutorial/commit/1ffcdc3bae698d63f3f42274a2a68d7fbf725f85


    from flask import Flask, render_template, url_for
    from flask.ext.assets import Environment, Bundle

    app = Flask(__name__)
    assets = Environment(app)
    assets.register('main', 'style1.css', 'style2.css', output='cached.css', filters='cssmin')

    @app.route('/')
    def index():
        return render_template('index.html')
