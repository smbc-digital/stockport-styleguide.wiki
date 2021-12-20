As of 2021, Stockport Council currently has around 794 different styleguides, so it's useful to to recognise where a particular piece of styling is being pulled in from. 
***
For a quick guide of which is which:
* site-sg.min = iag-webapp
* styles.min.css (**with** v2 in url) = stockport-styleguide (v2 branch)
* styles.min.css (**no** v2 in url) = stockport-styleguide (master branch)
* styleguide-sg-min = stockportstyleguide (gitlab)
* tbc
***
### But how can I figure it out?
The most straightforward way is using developer tools to select the intended element and looking in the _styles_ tab.

### For site-sg.min

[[https://i.ibb.co/2vNDyFQ/sitestyle.jpg]]

Above is an example showing the body within the styles tab. The top right shows where that styling is being pulled in from. In this case it's the site-sg.min. If we look at our handy quick guide, we can figure out the class is handled within iag-webapp itself. Nice and straightforward.

### For styles.min.css

[[https://i.ibb.co/qd3ZNQ4/guidestyle.jpg]]

Now to a more labour intensive bit, it requires you to actually hover over the link in the styles tab. Above is a styles.min.css link for .secondary-item-body. Using the quick start we know styles.min is stockport-styleguide. The difficulty being here there's 2 possible branches of the styleguide it can be.

[[https://i.ibb.co/nQS5Mp3/v2style.jpg]]

To figure out which one, if we hover over the styles.min link the popup url contains a 'v2'. Meaning its on the 'v2' branch of stockport-styleguide. If a styles.min link doesn't contain a 'v2', then it's handled by the 'master' branch.

### For styleguide-sg-min or similar

[[https://i.ibb.co/tQ7KChN/styleguide.jpg]]

You're in trouble. 'styleguide' within the styles tab means it's a stockportstyleguide issue. This styleguide can be found on gitlab, and will require a work proxy connection to push and pull to.




