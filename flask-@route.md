# Catch all URL
A simple way to create a Catch-All function which serves every URL including / is to chain two route filters. One for the root path '/' and one including a path placeholder for the rest.
 
We can't just use one route filter including a path placeholder because each placeholder must at least catch one character.

    from flask import Flask
    app = Flask(__name__)
    @app.route('/', defaults={'path': ''})
    @app.route('/<path:path>')
    def catch_all(path):
        return 'You want path: %s' % path
    if __name__ == '__main__':
        app.run()
