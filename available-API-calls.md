```js
tvdb.episodes.details({id: ''})

tvdb.languages.all()

tvdb.languages.details({id: ''})

tvdb.search.series({name: '', imdbId: '', zap2itId: ''}) // optional: name, imdbId, zap2itId

tvdb.search.get_series_params()

tvdb.series.details({id: ''})

tvdb.series.actors({id: ''})

tvdb.series.episodes.all({id: ''})

tvdb.series.episodes.query({id: '', absoluteNumber: '', airedSeason: '', airedEpisode: '', dvdSeason: '', dvdEpisode: '', imdbId: ''}) // optional: absoluteNumber, airedSeason, airedEpisode, dvdSeason, dvdEpisode, imdbId

tvdb.series.episodes.get_query_params({id: ''})

tvdb.series.episodes.summary({id: ''})

tvdb.series.episodes.filter({id: '', keys: ''})

tvdb.series.episodes.get_filter_params({id: ''})

tvdb.series.images.all({id: ''})

tvdb.series.images.query({id: '', keyType: '', resolution: '', subKey: ''}) // optional: keyType, resolution, subKey

tvdb.series.images.get_query_params({id: ''})

tvdb.updated.query({fromTime: '', toTime: ''}) // optional: toTime

tvdb.updated.get_query_params()

tvdb.user.details()

tvdb.user.favorites.all()

tvdb.user.favorites.remove({id: ''})

tvdb.user.favorites.add({id: ''})

tvdb.user.ratings.all()

tvdb.user.ratings.query({itemType: ''}) // optional: itemType

tvdb.user.ratings.get_query_params()

tvdb.user.rate({itemType: '', itemId: '', itemRating: ''})

tvdb.user.unrate({itemType: '', itemId: ''})
```

This help was generated using:
```js
var BASEPATH = "D:"; // <- here goes the base path were to write "logs.js"
var _ = require('underscore'), fs = require('fs'), path = require('path');
var methods = require('./methods.json')
_.each(methods, function(content, name) {
    var args_in_url = [], optionals = [];
    var find_args_in_url = function() {
        var match = methods[name].url.match(/\:\w+[\/?]/g)
        if (match !== null) {
            for (var i = 0; i < match.length; i++) {
                args_in_url.push(match[i].replace(/\:|\/|\?|\~/g, ''));
            }
        }
        var match = (methods[name].url + '~').match(/\:\w+[\~]/g);
        if (match !== null) {
            for (var i = 0; i < match.length; i++) {
                var arg = match[i].split(':').pop().replace('~', '');
                if (arg.indexOf('/') !== -1) return;
                args_in_url.push(arg);
            }
        }
        _.each(methods[name].body, function (c, n) {
            args_in_url.push(n);
        });
    };
    var find_fields = function () {
        var match = methods[name].url.match(/(\?|\&)\w+\=/g);
        if (match !== null) {
            for (var i = 0; i < match.length; i++) {
                args_in_url.push(match[i].replace(/\?|\&|=/g, ''));
            }
        }
    };
    var find_optionals = function () {
        if (methods[name].optional && methods[name].optional.length > 0) {
            optionals = methods[name].optional;
        }
    };
    find_args_in_url();
    find_fields();
    find_optionals();
    var args = args_in_url.length > 0 ? args_in_url.join(': \'\', ') + ': \'\'' : '';
    var line = 'tvdb' + name.replace(/\//g, '.') + '({' + args + '})';
    if (optionals.length > 0) line += ' // optional: ' + optionals.join(', ');
    line = line.replace('{}', '');
    fs.appendFileSync(path.join(BASEPATH, 'logs.js'), '\n\n' + line);
});
```