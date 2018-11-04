## Commit history

Not much of a commit history here-- I only submitted it once, to a separate (now-deleted) branch. I ended up just knocking this one out in a single session, without following my usual pattern of committing after each major code section. Time crunch with the second project due, and all that.

## Some struggles

### Efficiency

I was having trouble getting the dict search to run efficiently. It kept coming in slower than Binary search, and sometimes even slower than linear search.

I discovered my problem-- I was adding too much overhead. So, to apply the list/array of five names to search for, I was initially doing this:

    #Will run 1,000 times and take the average time:
    start = time.clock()
    for i in range(1000):
        for term in searchTerms:
            for k, v in doctOfNames:
                    if term in dictOfNames.key():
                        print(term)
    stop =time.clock()
    dictTime = (stop - start)/1000

Bit to unpack there. 1) There's no need to specifically look for the key. 2) I can just apply the "for term in searchTerms" loop directly to the dict , right? 3) No need to print every result (especially 1K times!)

So, this worked much more efficiently:

    #Will run 1,000 times and take the average time:
    start = time.clock()
    for i in range(1000):
        for term in searchTerms:
                if term in dictOfNames:
                    (term)
    stop =time.clock()
    dictTime = (stop - start)/1000

Still not sure if that's the *best* way of doing things, but it got me consistent runtimes, quicker than simple or binary search.

Also, as a general note, I found that printing results led to a wide variety in in runtimes. I'm not sure why, but once I removed the 'print()' statement from my times searches, everything was much more consistent.

## Good-to-know code

### Verifying Uniqueness
I like this implementation of checking that your randomly generated arrays/etc don't contain duplicates:

    #Making sure there are no duplicates
    def contains_duplicates(X):
        return len(np.unique(X)) != len(X) #Tells me if the length of the unique array != namesArray

    contains_duplicates(namesArray) #Will return 'FALSE' if no duplicates exist

### matplotlib styles!

Great discovery. Essentially, ggthemes() [for those familiar with them in R] for matplotlib. Great find.

To implement:

    plt.style.use('seaborn-colorblind')

[Here's](https://matplotlib.org/gallery/style_sheets/style_sheets_reference.html) a link to a reference sheet for all available styles, from ggplot to fivethirtyeight, with examples of each.

## Summary

Good assignment. More practice with matplotlib, which I need. Some unique challenges that build on previous work.