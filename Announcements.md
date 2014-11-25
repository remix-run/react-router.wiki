What's the Deal with the New API?
---------------------------------

_Sat, 22 Nov 2014_

Feed the cows grass.

Sometime ago the US food industry figured out it was cheaper to feed
cows grain than grass. Unfortunately, cows aren't designed to eat grain
and it increases the risk of E-coli. Because businesses are industrious
and smart, they've mitigated the risk by building machines that kill the
harmful E-coli by "cleaning" the meat with ammonia.

Turns out, [if you just feed the cows grass, you don't have to build a
new machine](http://www.news.cornell.edu/stories/1998/09/simple-change-cattle-diets-could-cut-e-coli-infection).

As we've all started to use React Router more and more, several issues
started to come up for which we didn't have very good solutions. For
example:

- passing props into the top level component (like app config, etc)
- immutable "cursors" and rendering from the top when they change
- server side rendering
- getting asynchronous data into route handlers
- keeping the previous screen up while data is loading for the next
  screen
- testing

We found that in order to meet some of these use-cases, the answer was
usually "MOAR API", or in other words, "build an ammonia machine". For
example, `Router.renderRoutesToString` for server side rendering and the
`getAsyncProps` branch we worked on and spent months discussing the API.

We know that problem solving is better than scenario solving, but problem
elimination is even better.

One morning while I was pondering the router I had the epiphany that
nearly all of the current issues and proposed API were all because the
router was creating your views, not you. I felt kind of silly because
Andrey Popp had clued me in to this a very long time ago but I wasn't
experienced enough to get it.

Those feelings of embarassment didn't last long though. I started
thinking up a new API that would put the creation of views back in your
hands. I skimmed through the open issues, pull requests, and API
proposals and saw very quickly how this new API would make the tasks
trivial.

The big deal is that we now simply match the route and then hand you a
top-level component to render, and a state object with information about
the matched routes (and params, query, etc.)

For example, we no longer have to come up with something like
`getAsyncProps`, you can implement it yourself in about 6 lines of code
with the help of `when/keys`.

```js
var resolveHash = require('when/keys').all;

var SampleHandler = React.createClass({
  statics: {
    fetchData: function (params) {
      return fetchStuff(params);
    }
  },
  // ...
});

Router.run(routes, Router.HistoryLocation, function (Handler, state) {

  // 6-line async data implementation
  var promises = state.matches.filter(function (match) {
    return match.route.handler.fetchData;
  }).reduce(function (promises, match) {
    promises[match.route.name] = match.route.handler.fetchData(state.params)
    return promises;
  }, {});

  resolveHash(promises).then(function (data) {
    React.render(<Handler data={data}/>, document.body);
  });
});
```

Check out server-side rendering, we no longer need our own
`renderRoutesToString` function because you're in control of your
rendering:

```js
something.serve(function (req, res) {
  Router.run(routes, req.path, function (Handler, state) {
    // could fetch data like in the previous example
    fetchData(state.matches).then(function (data) {
      var html = React.renderToString(<Handler data={data} />);
      res.send(html);
    });
  });
});
```

And finally, testing is pretty great too:

```js
it('renders stuff', function() {
  TestLocation.history = ['/some/route'];
  var div = document.createElement('div');
  Router.run(routes, TestLocation, function(Handler) {
    React.render(<Handler/>, div, function() {
      // make some assertions on `div`
    });
  });
});
```

While we were on this kick of handing the creation of views back to you,
we also quit passing props through your app behind your back. While some
general cases may now require a bit more code, we think its a good balance
between knowing what is going on by looking at the code, and what you have
to type to make things work.

We hope you love the new API as much as we do. If you run into problems
as you try to upgrade, please open issues so we can document them in the
upgrade guide.

Speaking of the upgrade guide, please read it before upgrading :)

https://github.com/rackt/react-router/blob/master/UPGRADE_GUIDE.md#route-addhandlerkey-prop

Thanks for using React Router and enjoy the grass :seedling::cow2:

(https://twitter.com/phaedryx/status/536940999734329344)