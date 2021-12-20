### For IAG-webapp (site-sg.min)

Fairly straightforward, you'll need to use one of the gulp tasks to compile the changes to the scss into the site.sg.min file. Once that files been updated it's just a regular push.

### For stockport-styleguide (styles.min.css)

There's no need to compile anything when pushing the styleguide through, the changes are only needed to the scss.

Note: when committing there's sometimes a lint error, this involves the tabbing index being a bit out of whack. To get past this, add a -n to your commit e.g. 'git commit -n -m "message"'

### For stockportstyleguide (styleguide-sg.min)

See gitlab

### I've pushed my changes but they're not showing, no matter how many times I refresh the page!

* Check TeamCity to make sure the changes have been built yet, IAG can take a while it's a beefy boy.
* If it's built but still not showing, try running the cache on TeamCity for the environment you're trying to test the changes in. They're under 'Lambdas'

