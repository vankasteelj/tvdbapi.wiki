```js

tvdb.artwork.get({id: ''})

tvdb.artwork.extended({id: ''})

tvdb.artwork.statuses()

tvdb.artwork.types()

tvdb.awards.all()

tvdb.awards.get({id: ''})

tvdb.awards.extended({id: ''})

tvdb.awards.categories.get({id: ''})

tvdb.awards.categories.extended({id: ''})

tvdb.characters.get({id: ''})

tvdb.companies.all()

tvdb.companies.types()

tvdb.companies.get({id: ''})

tvdb.content.ratings()

tvdb.countries()

tvdb.entities.types()

tvdb.episodes.get({id: ''})

tvdb.episodes.extended({id: '', meta: ''}) // optional: meta

tvdb.episodes.translations({id: '', language: ''})

tvdb.genders()

tvdb.genres.all()

tvdb.genres.get({id: ''})

tvdb.inspiration.types()

tvdb.languages()

tvdb.lists.all()

tvdb.lists.get({id: ''})

tvdb.lists.extended({id: ''})

tvdb.lists.translations({id: '', language: ''})

tvdb.movies.all()

tvdb.movies.get({id: ''})

tvdb.movies.extended({id: '', meta: ''}) // optional: meta

tvdb.movies.translations({id: '', language: ''})

tvdb.movies.statuses()

tvdb.people.get({id: ''})

tvdb.people.extended({id: '', meta: ''}) // optional: meta

tvdb.people.translations({id: '', language: ''})

tvdb.people.types()

tvdb.search({q: '', query: '', type: '', remote_id: '', year: '', offset: '', limit: ''}) // optional: q, query, type, remote_id, year, offset, limit

tvdb.seasons.all()

tvdb.seasons.get({id: ''})

tvdb.seasons.extended({id: ''})

tvdb.seasons.types()

tvdb.seasons.translations({id: '', language: ''})

tvdb.series.all()

tvdb.series.get({id: ''})

tvdb.series.extended({id: '', meta: ''}) // optional: meta

tvdb.series.episodes.season-type({id: '', season: '', episodeNumber: ''}) // optional: season, episodeNumber

tvdb.series.episodes.lang({id: '', lang: ''})

tvdb.series.translations({id: '', language: ''})

tvdb.series.statuses()

tvdb.sources.types()

tvdb.updates({since: '', type: '', action: ''}) // optional: type, action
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